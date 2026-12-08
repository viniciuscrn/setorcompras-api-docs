# Naturezas de despesa (limite de compra direta)

> Formatos comuns (paginação `?per_page=`/`?q=`, `{ data, message }`, números, erros): [padroes.md](padroes.md).

Base URL: `/api/{ente}/naturezas` — permissão `catalogo`.

Compra direta, aqui, é a **pequena compra sem licitação** (pronto pagamento / contrato verbal, art. 95, § 2º, da Lei 14.133).
Cada instituição cadastra os **objetos/naturezas de despesa** com o **limite anual de compra direta** — o limite vale por
natureza no ano **e por unidade gestora** (cada fundo com CNPJ próprio tem o seu; as demais secretarias somam juntas na
instituição — [secretarias.md](secretarias.md)), não por fornecedor. Toda solicitação direta escolhe uma natureza. Passar do limite **não bloqueia**:
o item é gravado e a API devolve um **aviso** (`aviso_limite` no item, aviso fixo na solicitação e no relatório
`totais-diretos` — veja [solicitacoes.md](solicitacoes.md)).

**Naturezas padrão.** Cada instituição já começa com 21 naturezas essenciais (combustíveis, gêneros alimentícios, material
de expediente, limpeza, informática, peças e manutenção de veículos, serviços gráficos, TI, material permanente, obras…),
com o elemento de despesa na `descricao` e o limite anual inicial de **R$ 13.098,41** (valor de 2026 do art. 95, § 2º;
configurável por `LIMITE_COMPRA_DIRETA`).

> Até 2026-12-08 as naturezas padrão nasciam com os limites de dispensa do art. 75 (R$ 65.492,11 / R$ 130.984,20). No deploy,
> as que a instituição não tinha alterado (mesmo nome, descrição e limite) passam para R$ 13.098,41; as ajustadas ficam como estão.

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
