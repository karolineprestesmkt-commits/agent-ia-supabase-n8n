# Agente de IA com Supabase no n8n

Exercício da aula 16 (Agents with Supabase). Montei um agente no n8n que conversa pelo chat e faz o CRUD da tabela `produtos` no Supabase, agora com controle de estoque.

**Testar o chat:** https://karolmartech.app.n8n.cloud/webhook/6489e10e-772c-4853-a49d-20f8fd8ede94/chat

(abre no celular também, não precisa de login)

## O que eu mudei em relação ao fluxo da aula

**1. Produtos com o mesmo nome**
Antes de atualizar, o agente busca pelo nome. Se aparecer mais de um produto, ele mostra a lista com id, preço, EAN e estoque e pergunta qual eu quero alterar. Só depois que eu informo o id ele faz a alteração.

**2. Confirmação antes de excluir**
Coloquei no System Message que ele sempre mostra o produto e pede um "SIM" antes de apagar. Se a resposta for qualquer outra coisa, ele cancela.

**3. Coluna estoque**
Criei a coluna `estoque` (int4) e o cadastro e a atualização passaram a usar ela. Se eu digo "entraram 10 unidades", ele soma no que já tem. O banco não aceita estoque negativo.

**4. Atualizar sem apagar o resto**
No fluxo original, o Update mandava nome, preço e EAN juntos. Se eu pedisse só pra mudar o preço, a IA tinha que reenviar os outros campos e podia mandar errado ou vazio. Separei em uma ferramenta por campo (preço, estoque, nome, EAN), assim cada pedido mexe só no que foi pedido.

## Outras coisas que fui ajustando nos testes

- **Cadastro duplicado:** testei cadastrar o mesmo EAN duas vezes e ele aceitava. Coloquei o EAN como único no banco e o agente passou a conferir o EAN antes de cadastrar.
- **EAN inválido:** o banco confere se o código tem 8, 12, 13 ou 14 dígitos e se o dígito verificador está certo. Isso pega erro de digitação, mas não garante que o produto existe (pra isso teria que consultar a GS1 ou outra base).
- **Busca pelo nome:** "coca cola" não achava "Coca-Cola" por causa do hífen, e "coca cola lata" não achava "Coca-Cola Original lata 350 ml". Criei uma coluna `produto_busca`, sem acento, espaço e pontuação, e a busca agora procura cada palavra separada, em qualquer ordem. Na prática fica assim:

```sql
SELECT * FROM produtos
WHERE produto_busca ILIKE '%coca%'
  AND produto_busca ILIKE '%cola%'
  AND produto_busca ILIKE '%lata%';
```

## Como o fluxo ficou

```
[Chat público] → [Agente IA]
                   ├── Modelo: Gemini (models/gemini-3.1-flash-lite)
                   ├── Memória Simples (últimas 10 mensagens)
                   └── Ferramentas Supabase (tabela produtos):
                        criar_produto
                        buscar_produtos_por_nome
                        buscar_produto_por_id
                        buscar_produto_por_ean
                        atualizar_preco
                        atualizar_estoque
                        atualizar_nome
                        atualizar_ean
                        excluir_produto
```

## Tabela produtos

| Coluna | Tipo | Observação |
|---|---|---|
| id | bigint | chave primária, automático |
| created_at | timestamptz | automático |
| produto | text | obrigatório |
| preco | float8 | obrigatório, não pode ser negativo |
| ean | text | único e validado (texto pra não perder zero à esquerda) |
| estoque | int4 | começa em 0, não pode ser negativo |
| produto_busca | text | gerada sozinha a partir do nome, usada na busca |

## Para rodar no seu ambiente

1. **Supabase:** abra o SQL Editor e rode o arquivo `supabase/001_create_produtos.sql` inteiro. Ele cria a tabela com todas as regras.
2. **n8n:** em Workflows, use *Import from File* e escolha `agent_ia_supabase.json`.
3. **Credencial do Supabase:** crie uma credencial *Supabase API* com o Host (Project URL, ex: `https://xxxx.supabase.co`) e a Secret Key (Project Settings > API Keys). Depois selecione essa credencial nas 9 ferramentas do Supabase.
4. **Credencial do Gemini:** selecione a sua credencial do Google Gemini no nó do modelo.
5. Ative o workflow. O link do chat aparece no nó "Quando uma mensagem for recebida".

Obs: o Host precisa ser preenchido de verdade. O texto cinza que aparece no campo é só exemplo, e se ficar vazio dá erro de conexão.

## Roteiro de teste

1. "Cadastre Coca-Cola Original lata 350 ml, preço 6.99, EAN 7894900010015, estoque 18"
2. Repita o mesmo EAN: ele avisa que já existe e não cadastra
3. "Cadastre Teclado, EAN 7891234567891": recusa porque o EAN é inválido
4. Cadastre outro produto com "coca cola" no nome e peça "muda o preço da coca cola para 7.50": ele lista os dois e pergunta qual
5. "Entraram 10 unidades da coca cola lata": soma no estoque sem mexer no preço
6. "Exclui o id X": mostra o produto e pede SIM antes de apagar

## Cuidado

O chat está público e sem senha, e as ferramentas usam a chave service_role. Quem tiver o link consegue alterar e apagar produtos. Pra uso real, o certo é ativar autenticação no gatilho do chat.
