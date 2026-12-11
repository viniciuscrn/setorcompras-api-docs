# Empresas (fornecedores)

> Formatos comuns (paginação `?per_page=`/`?q=`, `{ data, message }`, números, erros): [padroes.md](padroes.md).

Base URL: `/api/{ente}/empresas` — permissão `catalogo` ([permissoes.md](permissoes.md)).

> Todas as rotas ficam sob o slug da instituição (`/api/{ente}/...`) e exigem `Authorization: Bearer {token}`.

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/empresas?q=` | Lista paginada (ordem alfabética); `q` busca em razão social, CPF/CNPJ e cidade |
| GET | `/empresas/{id}` | Detalhe |
| POST | `/empresas` | Cria (`201`) |
| PUT/PATCH | `/empresas/{id}` | Atualiza |
| DELETE | `/empresas/{id}` | Remove; `409` se tiver contratos ou solicitações ativos. Os já excluídos não impedem: são apagados de vez junto |

## Body (POST / PUT)

| Campo | Tipo | Obrigatório | Regra |
|-------|------|-------------|-------|
| `cpfcnpj` | string | Sim | CPF ou CNPJ **válido** (dígitos verificadores), com ou sem máscara; único na instituição |
| `razaosocial` | string | Sim | máx. 191 |
| `endereco`, `bairro`, `cidade` | string | Sim | máx. 191 |
| `uf` | string | Sim | sigla do estado (`RN`) |
| `tel` | string | Sim | máx. 20 |
| `email` | string | Não | e-mail válido |

CPF/CNPJ e telefone são **gravados e devolvidos só com dígitos** — a máscara fica por conta do front.

```json
{
  "message": "Empresa criada com sucesso.",
  "data": {
    "id": 1, "cpfcnpj": "11222333000181", "tipo_pessoa": "juridica", "razaosocial": "Fornecedora Ltda",
    "endereco": "Rua A, 10", "bairro": "Centro", "cidade": "Natal", "uf": "RN",
    "tel": "84999990000", "email": "contato@fornecedora.com",
    "created_at": "...", "updated_at": "..."
  }
}
```

**Erros `422`:** `"O CPF/CNPJ informado é inválido."`, `"Já existe uma empresa com este CPF/CNPJ."`.

> O limite de compra direta **não é mais por empresa**: ele fica na natureza de despesa ([naturezas.md](naturezas.md)).

---

## Produtos não licitados

Base URL: `/api/{ente}/empresas/{empresa}/produtos-nao-licitados` — permissão **`solicitacoes`** (ver: todos os perfis;
cadastrar/remover: admin, gerente e compras).

Produtos que a empresa fornece fora de licitação. São **os únicos** que podem ser escolhidos na compra direta (solicitação
não licitada) dessa empresa. A lista guarda só o produto: preço e marca são informados em cada solicitação.

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/empresas/{id}/produtos-nao-licitados?q=&per_page=` | Lista paginada em ordem alfabética; `q` busca na descrição |
| POST | `/empresas/{id}/produtos-nao-licitados` | Cadastra (`201`) |
| DELETE | `/empresas/{id}/produtos-nao-licitados/{produto_id}` | Tira da lista (`404` se não estiver). Compras já feitas não mudam; o produto continua no catálogo |

**POST** — informe `produto_id` (do catálogo) **ou** `descricao` (até 5.000 caracteres) + `unidade`. Por descrição, o produto do catálogo com a
mesma descrição e unidade (ignorando maiúsculas e espaços) é reaproveitado; se não existir, é criado.
Produto já cadastrado na empresa → `422` em `produto_id`: "Este produto já está cadastrado para a empresa.".

```json
{ "descricao": "Copo de vidro 300 ml", "unidade": "UN" }
```

**Resposta** (cada item da lista e o `data` do POST):

```json
{
  "id": 3, "descricao": "Copo de vidro 300 ml", "unidade": "UN",
  "ultima_compra": { "data": "2026-04-10", "preco_unitario": 5.9, "marca": "Nadir", "solicitacao_id": 12, "guia": "1JX26" }
}
```

`id` é o do produto (use como `produto_id` no item da solicitação). `ultima_compra` é a compra direta mais recente desse
produto **nessa empresa** (solicitações excluídas não contam) ou `null`.

Excluir a empresa ou o produto do catálogo apaga junto a ligação.
