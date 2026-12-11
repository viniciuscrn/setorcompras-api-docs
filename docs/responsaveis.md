# Responsáveis

> Formatos comuns (paginação `?per_page=`/`?q=`, `{ data, message }`, números, erros): [padroes.md](padroes.md).

Base URL: `/api/{ente}/responsaveis`

> Todas as rotas desta página ficam sob o slug da instituição: `/api/{ente}/...` (ex.: `/api/agua-branca/...`). Veja [admin.md](admin.md).

**Autenticação:** Todas as rotas requerem `Bearer {token}` no header `Authorization`.

---

## GET /responsaveis

Lista paginada (ordem alfabética) com o órgão. `?q=` busca em nome e cargo. O detalhe traz órgão e secretaria.

**Resposta de sucesso `200`:**

```json
{
  "data": [
    {
      "id": 1,
      "nome": "João Silva",
      "cargo": "Diretor",
    "tel": "84999990000",
      "tel": "84999990000",
      "orgao_id": 1,
      "created_at": "2026-01-01T00:00:00.000000Z",
      "updated_at": "2026-01-01T00:00:00.000000Z",
      "orgao": {
        "id": 1,
        "nome": "UBS Central",
        "endereco": "Rua Exemplo, 100",
        "secretaria_id": 1
      }
    }
  ]
}
```

---

## GET /responsaveis/{id}

Retorna um responsável com o órgão e a secretaria do órgão. `404` se não existir.

**Resposta de sucesso `200`:**

```json
{
  "data": {
    "id": 1,
    "nome": "João Silva",
    "cargo": "Diretor",
    "tel": "84999990000",
    "orgao_id": 1,
    "orgao": {
      "id": 1,
      "nome": "UBS Central",
      "endereco": "Rua Exemplo, 100",
      "secretaria_id": 1,
      "secretaria": { "id": 1, "nome": "Secretaria Municipal de Saúde", ... }
    }
  }
}
```

> Na criação e na alteração, `orgao` vem sem `secretaria`.

---

## POST /responsaveis

Cria um novo responsável.

**Body (JSON):**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `nome` | string | Sim | Nome do responsável |
| `cargo` | string | Sim | Cargo |
| `tel` | string | Não | Telefone (até 20; gravado só com dígitos — a máscara é do front). Ausente na alteração: mantém; `null`: apaga |
| `orgao_id` | integer | Sim | ID do órgão (deve existir) |

**Resposta de sucesso `201`:**

```json
{
  "message": "Responsável criado com sucesso.",
  "data": {
    "id": 1,
    "nome": "João Silva",
    "cargo": "Diretor",
    "tel": "84999990000",
    "orgao_id": 1,
    "orgao": { ... },
    "created_at": "2026-01-01T00:00:00.000000Z",
    "updated_at": "2026-01-01T00:00:00.000000Z"
  }
}
```

---

## PUT/PATCH /responsaveis/{id}

Atualiza um responsável existente. Envie todos os campos, também no `PATCH` (sem eles, `422`).

**Body (JSON):**

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `nome` | string | Sim | Nome do responsável |
| `cargo` | string | Sim | Cargo |
| `tel` | string | Não | Telefone (até 20; gravado só com dígitos — a máscara é do front). Ausente na alteração: mantém; `null`: apaga |
| `orgao_id` | integer | Sim | ID do órgão |

**Resposta de sucesso `200`:**

```json
{
  "message": "Responsável atualizado com sucesso.",
  "data": { ... }
}
```

---

## DELETE /responsaveis/{id}

Remove um responsável.

> Com solicitação **ativa** a API responde `409` com `message`. Solicitações já excluídas não impedem: são apagadas de vez junto.

**Resposta de sucesso `200`:**

```json
{
  "message": "Responsável removido com sucesso."
}
```
