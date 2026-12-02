# Naturezas de despesa (limite de compra direta)

> Formatos comuns (paginação `?per_page=`/`?q=`, `{ data, message }`, números, erros): [padroes.md](padroes.md).

Base URL: `/api/{ente}/naturezas` — permissão `catalogo`.

Cada instituição cadastra os **objetos/naturezas de despesa** com o **limite anual de compra direta** (art. 75 da Lei 14.133 —
o limite vale por objeto no exercício, não por fornecedor). Toda solicitação direta escolhe uma natureza, e a API **bloqueia**
o item que faria o total do ano naquela natureza passar do limite.

**Naturezas padrão.** Cada instituição já começa com 21 naturezas essenciais (combustíveis, gêneros alimentícios, material
de expediente, limpeza, informática, peças e manutenção de veículos, serviços gráficos, TI, material permanente, obras…),
com o elemento de despesa na `descricao` e o limite do art. 75 vigente em 2026 (Decreto 12.807/2025):

| Inciso | Para | Limite anual inicial |
|--------|------|----------------------|
| I | obras, serviços de engenharia e manutenção de veículos | R$ 130.984,20 |
| II | demais compras e serviços | R$ 65.492,11 |

São criadas **uma vez** por instituição (também nas que já existiam, no deploy) e só as que faltam pelo nome. Depois disso
são cadastros comuns: a instituição edita o limite, desativa ou exclui. A lista está em `database/seeders/NaturezasSeeder.php`.

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/naturezas?ativo=1&q=` | Lista paginada em ordem alfabética; `ativo` filtra (`1`/`0`); `q` busca em nome e descrição |
| GET | `/naturezas/{id}` | Detalhe |
| POST | `/naturezas` | Cria (`201`) |
| PUT/PATCH | `/naturezas/{id}` | Atualiza |
| DELETE | `/naturezas/{id}` | Remove; `409` se usada por solicitação ativa — nesse caso desative (`ativo: false`). Solicitações já excluídas não impedem: são apagadas de vez junto |

## Body

| Campo | Tipo | Obrigatório | Regra |
|-------|------|-------------|-------|
| `nome` | string | Sim | ex.: "Material de expediente" |
| `descricao` | string | Não | |
| `limite_anual` | number | Sim | ≥ 0, em reais |
| `ativo` | boolean | Não | padrão `true`; natureza inativa não pode ser escolhida em solicitação nova |

```json
{
  "message": "Natureza de despesa criada com sucesso.",
  "data": { "id": 1, "nome": "Material de expediente", "descricao": null, "limite_anual": 62725.59, "ativo": true, "created_at": "...", "updated_at": "..." }
}
```

O consumo do ano por natureza está em `GET /solicitacoes/totais-diretos?ano=` ([solicitacoes.md](solicitacoes.md#get-solicitacoestotais-diretosano)).
