# agent_ia_supabase

Agente de IA no n8n que faz o CRUD e o controle de estoque da tabela `produtos` no Supabase, conversando em linguagem natural por um chat público.

Exercício da Aula 16 (Agents com Supabase), com cinco melhorias sobre o fluxo base:

1. **Homônimos no Update:** o agente busca pelo nome antes de alterar e, se houver mais de um produto com o mesmo nome, lista todos e pede o id.
2. **Confirmação antes do Delete:** o System Message obriga o agente a mostrar o registro e pedir um "SIM" explícito antes de excluir.
3. **Coluna `estoque` (int4):** cadastro e atualização passam a gerenciar a quantidade.
4. **Sem cadastro duplicado:** EAN repetido é barrado no banco (`unique`) e o agente confere o EAN e o nome antes de cadastrar.
5. **Update por campo:** cada campo tem sua própria ferramenta de atualização, então o agente nunca sobrescreve um campo que o usuário não pediu para mudar.

## Arquitetura

```
[Chat Trigger público] ──► [Agente IA]
                              ├── Modelo:  Google Gemini (models/gemini-3.1-flash-lite)
                              ├── Memória: Memória Simples (janela de 10 mensagens)
                              └── Ferramentas (Supabase Tool, tabela produtos):
                                   criar_produto
                                   buscar_produtos_por_nome   (Get Many, todas as palavras em produto_busca)
                                   buscar_produto_por_id      (Get)
                                   buscar_produto_por_ean     (Get Many, ean = valor)
                                   atualizar_preco            (Update por id, só preco)
                                   atualizar_estoque          (Update por id, só estoque)
                                   atualizar_nome             (Update por id, só produto)
                                   atualizar_ean              (Update por id, só ean)
                                   excluir_produto            (Delete por id)
```

## Tabela `produtos`

| Coluna | Tipo | Regra |
|---|---|---|
| id | bigint identity | chave primária |
| created_at | timestamptz | default now() |
| produto | text | obrigatório |
| preco | float8 | obrigatório, >= 0 |
| ean | text | opcional, único, validado (8, 12, 13 ou 14 dígitos com dígito verificador correto) |
| estoque | int4 | default 0, >= 0 |
| produto_busca | text (gerada) | nome normalizado para busca, preenchido automaticamente |

RLS ativado e sem políticas: só a chave `service_role` (usada pelo n8n) acessa a tabela. SQL em [`supabase/001_create_produtos.sql`](supabase/001_create_produtos.sql).

## Decisões de design

**Por que busca por nome com `ilike`?** O usuário fala o nome, não o id. A ferramenta `buscar_produtos_por_nome` devolve todos os registros que contêm o texto, com id, produto, preco, ean e estoque. Com isso o agente enxerga os homônimos e pergunta qual alterar.

**Por que uma ferramenta de Update por campo?** No Supabase Tool, todo campo listado em "Fields to Send" é enviado no update. Se uma única ferramenta tivesse produto, preco, ean e estoque, o modelo precisaria reenviar os quatro, e qualquer valor vazio ou errado apagaria o dado original. Separando por campo, um pedido de "mude o preço" só toca em `preco`.

**Estoque sempre como total.** `atualizar_estoque` grava o total final. Para entradas e saídas, o agente lê o estoque atual, calcula e grava. A constraint `check (estoque >= 0)` no banco barra valores negativos mesmo se o modelo errar.

**Duplicidade: EAN bloqueia, nome pergunta.** O EAN é o código de barras, então EAN repetido é o mesmo produto e o banco recusa. Nome repetido pode ser outro produto (é a premissa do exercício de homônimos), então o agente só avisa e pede confirmação.

**Busca tolerante.** O nome é normalizado dos dois lados (banco e pergunta): minúsculo, sem acento, sem espaço, hífen ou pontuação. Assim "coca cola" encontra "Coca-Cola" e "acucar" encontra "Açúcar". A busca é por palavras: o produto precisa conter todas, em qualquer ordem, e palavras como de/com/para são ignoradas. Equivale a:

```sql
SELECT * FROM produtos
WHERE produto_busca ILIKE '%coca%'
  AND produto_busca ILIKE '%cola%'
  AND produto_busca ILIKE '%lata%';
```

**Validação de EAN.** A função `gtin_valido` confere formato e dígito verificador, o que barra erro de digitação. Ela não prova que o produto existe; para isso seria preciso consultar uma base externa (GS1 Brasil, SEFAZ ou um catálogo como o Cosmos).

**Delete com dupla trava.** O System Message exige confirmação explícita na mensagem seguinte e a descrição da própria ferramenta repete a regra, porque o modelo lê as duas.

## Como importar

1. Rode o SQL de `supabase/` no seu projeto Supabase.
2. No n8n: Workflows > Import from file > `agent_ia_supabase.json`.
3. Crie a credencial **Supabase API** (Host = Project URL, Secret Key = chave secreta ou service_role) e selecione nas 9 ferramentas.
4. Selecione sua credencial do Google Gemini no nó do modelo.
5. Ative o workflow. A URL pública do chat fica em `https://<sua-instancia>/webhook/<webhookId>/chat`.

## Roteiro de teste

1. "Cadastre Mouse Gamer por 120 reais, EAN 7891234567890, 15 unidades"
2. "Cadastre outro Mouse Gamer por 99.90, 5 unidades" (cria um homônimo)
3. "Mude o preço do Mouse Gamer para 145.50" → o agente deve listar os dois e pedir o id
4. "Entraram 10 unidades no id X" → estoque soma, preço e nome continuam iguais
5. "Cadastre Teclado, EAN 7891234567891" → recusado, dígito verificador errado
6. "Exclua o Mouse Gamer id X" → o agente pede confirmação; responda "não" e confira que nada foi apagado

## Segurança

O chat é público e sem autenticação, e as ferramentas usam `service_role`. Qualquer pessoa com a URL pode alterar ou apagar produtos. Para uso fora de aula, ative Basic Auth no Chat Trigger.
