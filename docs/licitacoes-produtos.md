# Itens do contrato

> Formatos comuns (paginação `?per_page=`/`?q=`, `{ data, message }`, números, erros): [padroes.md](padroes.md).

Base URL: `/api/{ente}/empresas-licitacoes/{contrato}/produtos` — permissão `licitacoes`.

Cada item é um produto do catálogo com **quantidade, preço unitário, marca e nº do item** registrados no contrato.
O mesmo produto não se repete no mesmo contrato.

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/produtos?q=&per_page=&page=` | Itens com saldo, **paginados**, + resumo do contrato |
| POST | `/produtos` | Inclui um item (`201`) |
| PUT/PATCH | `/produtos/{item}` | Altera quantidade, preço, marca, nº |
| DELETE | `/produtos/{item}` | Remove; `409` se tiver solicitações ativas ou aditivos. Solicitações já excluídas são apagadas de vez junto |
| GET | `/produtos/modelo` | Baixa a planilha modelo (`.xlsx`) |
| POST | `/produtos/preview` | Lê a planilha dos itens vencidos e confere cada linha, sem gravar |
| POST | `/produtos/importar` | Grava os itens conferidos (tudo ou nada) |

Item de outro contrato na URL → `404`.

## GET — itens com saldo (paginado)

Paginação padrão (`?per_page=` 1–100, padrão 15; `?page=`), em ordem de `numero_item` (itens sem número no fim).
`q` busca na descrição do produto, na marca e no nº do item. `saldo` é sempre o resumo do **contrato inteiro**, não da página.

```json
{
  "data": [
    {
      "id": 1, "empresa_licitacao_id": 1, "produto_id": 3,
      "produto": { "id": 3, "descricao": "Papel A4", "unidade": "CX" },
      "numero_item": 1, "marca": "Chamex",
      "quant_original": 10, "preco_original": 25,
      "quant_acrescida": 2, "quant_suprimida": 0, "quant_contratada": 12,
      "preco_atual": 27,
      "quant_utilizada": 3, "quant_disponivel": 9, "valor_disponivel": 243
    }
  ],
  "links": { ... },
  "meta": { "current_page": 1, "last_page": 1, "per_page": 15, "total": 1, ... },
  "saldo": { "valor_contrato": 5000, "valor_itens": 450, "valor_utilizado": 91, "valor_disponivel": 4909 }
}
```

- `quant_contratada` = original + acréscimos − supressões (aditivos).
- `preco_atual` = preço do último aditivo de preço, ou o original.
- `quant_utilizada` = soma das quantidades nas solicitações **não excluídas** que apontam para este item.

## POST — incluir item

| Campo | Tipo | Obrigatório | Regra |
|-------|------|-------------|-------|
| `produto_id` | integer | Sim, sem `descricao` | produto do catálogo |
| `descricao` + `unidade` | string | Sim, sem `produto_id` | reaproveita o produto igual do catálogo ou cria um novo; descrição até 5.000 caracteres |
| `quant` | number | Sim | > 0 |
| `preco` | number | Sim | ≥ 0 (até 4 casas) |
| `marca` | string | Não | |
| `numero_item` | integer | Não | ≥ 1 |

Produto já no contrato → `422` em `produto_id`. A resposta traz o item no formato do GET.

## PUT — alterar item

Body: `quant`, `preco` (obrigatórios), `marca`, `numero_item`. O produto não muda (remova e inclua outro).
A quantidade não pode deixar o item abaixo do que já foi utilizado (`422`).

## Importação da planilha dos itens vencidos

Fluxo da tela do contrato: **baixar modelo (opcional) → enviar planilha (preview) → revisar → importar**.
Nunca chame `/importar` sem mostrar o resultado do preview ao usuário.

### GET /produtos/modelo

Baixa `itens-contrato-{id}.xlsx` com o cabeçalho e uma linha de exemplo:

| Item | Descrição | Unidade | Quantidade | Preço unitário | Marca | Valor total |
|------|-----------|---------|------------|----------------|-------|-------------|
| 1 | Papel A4 75g, resma com 500 folhas | RESMA | 100 | 27,90 | Chamex | =D2*E2 |

Não é obrigatório usar o modelo: a planilha exportada pelo sistema de licitação costuma funcionar como está.

### POST /produtos/preview

`multipart/form-data` com `arquivo`: **`.xlsx`, `.xls` (Excel 97-2003), `.ods` ou `.csv`**, até 5 MB. Lê só a **primeira aba**.

**Cabeçalho:** procurado nas 20 primeiras linhas (pode haver título, número do pregão etc. acima da tabela).
Precisa ter pelo menos descrição e quantidade. Os nomes são comparados sem acento, maiúsculas, pontuação e texto entre parênteses:

| Campo | Nomes aceitos na planilha | Obrigatório |
|-------|---------------------------|-------------|
| `numero_item` | Item, Nº, Nº do item, Número do item, Seq | Não |
| `descricao` | Descrição, Descrição do item/produto, Produto, Especificação, Discriminação, Objeto, Material, Serviço | Sim |
| `unidade` | Unidade, Und, Un, Unid, Unidade de medida, U.M., Medida | Sim |
| `quant` | Quantidade, Quant, Qtd, Qtde, Qt | Sim |
| `preco` | Preço unitário, Valor unitário, Vl. unit., Unitário, P. unit. | Sim |
| `marca` | Marca, Fabricante, Marca/Modelo, Modelo | Não |
| `valor_total` | Valor total, Preço total, Vl. total, Total, Subtotal | Não — só para conferência |

Colunas com outros nomes são ignoradas (listadas em `colunas_ignoradas`). Linhas vazias e a linha de total no fim
("Total geral", sem quantidade nem preço) são puladas.

**Valores:** células numéricas do Excel são lidas como número; texto aceita `1.234,56`, `R$ 10,50` e `1234.56`.
Fórmulas valem pelo resultado. CSV: separador `;` ou `,` (detectado) e acentos em UTF-8 ou Latin-1 (Excel brasileiro).

**`200`:**

```json
{
  "data": [
    {
      "linha": 5, "numero_item": 1, "descricao": "Papel A4 75g resma", "unidade": "RESMA",
      "quant": 20, "preco": 27.5, "marca": "Chamex", "valor_total": 550,
      "erros": [], "avisos": []
    },
    {
      "linha": 6, "numero_item": 1, "descricao": "Caneta azul", "unidade": "UN",
      "quant": 100, "preco": 1.5, "marca": "Bic", "valor_total": 150,
      "erros": ["Número do item repetido na planilha (linha 5)."],
      "avisos": ["Quantidade × preço (R$ 150,00) diferente do valor total da planilha (R$ 160,00)."]
    }
  ],
  "total": 2,
  "tem_erro": true,
  "resumo": {
    "valor_contrato": 1000,
    "valor_itens": 550,
    "diferenca": 450,
    "aviso": "A soma dos itens (R$ 550,00) é menor que o valor do contrato (R$ 1.000,00): faltam R$ 450,00."
  },
  "colunas": { "numero_item": "Nº", "descricao": "Especificação", "unidade": "Und.", "quant": "Qtde",
               "preco": "Valor Unitário (R$)", "marca": "Marca/Modelo", "valor_total": "Valor Total (R$)" },
  "colunas_ignoradas": ["Observação"]
}
```

- `linha`: número da linha **na planilha** (como o usuário vê no Excel).
- `valor_total` do item: quantidade × preço calculado pela API.
- **`erros`** (a linha não pode ser importada): campo inválido ou vazio, `"Produto repetido na planilha (linha N)."`,
  `"Produto já está neste contrato."`, `"Número do item repetido na planilha (linha N)."`, `"O item nº N já existe neste contrato."`.
- **`avisos`** (não impedem): quantidade × preço diferente da coluna de valor total da planilha.
- **`resumo`**: itens já gravados + linhas sem erro, contra o valor do contrato. `aviso` é `null` quando a soma bate
  (tolerância de R$ 0,01); senão diz quanto falta ou quanto passa. **Não bloqueia** a importação.
- `colunas`: qual coluna da planilha virou cada campo — mostre ao usuário para ele conferir.

**`422`** em `arquivo`: formato não aceito ("Envie uma planilha .xlsx, .xls, .ods ou .csv."), arquivo ilegível
("Não foi possível ler a planilha…"), cabeçalho não encontrado ("Não encontrei o cabeçalho da planilha…"),
nenhum item abaixo do cabeçalho.

Sugestão de tela: tabela com as linhas, erros em vermelho e avisos em amarelo; o resumo de valor no topo; botão
"Importar N itens" habilitado só para as linhas sem erro (ou peça para corrigir a planilha e reenviar).

### POST /produtos/importar

JSON com as linhas aprovadas (pode mandar as linhas do preview como vieram — campos extras são ignorados):

```json
{ "produtos": [ { "descricao": "Papel A4", "unidade": "CX", "quant": 10, "preco": 25, "marca": "Chamex", "numero_item": 1 } ] }
```

Até 1000 itens. Cada produto é reaproveitado do catálogo (ou criado). Tudo ou nada: se algum já estiver no contrato,
nada é gravado (`422` em `produtos.{i}.descricao`).

**`201`:** `{ data: [itens com saldo], message: "N item(ns) importado(s) para o contrato com sucesso.", resumo: { ... } }` —
o `resumo` já considera os itens gravados.
