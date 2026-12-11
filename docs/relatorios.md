# Relatórios

> Formatos comuns (paginação `?per_page=`/`?q=`, `{ data, links, meta }`, números, erros): [padroes.md](padroes.md).

Permissão `relatorios.ver` (todos os perfis). Só leitura. Solicitações excluídas não contam.

> O relatório de compras diretas por natureza (`GET /solicitacoes/totais-diretos?ano=`) está em [solicitacoes.md](solicitacoes.md#get-solicitacoestotais-diretosano).

## Período (vale para as duas rotas)

| Parâmetro | Regra |
|-----------|-------|
| `inicio`, `fim` | `YYYY-MM-DD`, opcionais; o que faltar fica em aberto. `fim` ≥ `inicio` (`422`). |
| `ano` | Usado só quando não vier `inicio` nem `fim`. Padrão: ano corrente (1º/jan a 31/dez). |

A resposta devolve o período aplicado em `periodo: { inicio, fim }` (`null` = em aberto).

## Tipo: licitada ou compra direta (vale para as duas rotas)

`?ehlicitada=1` só licitadas, `?ehlicitada=0` só compras diretas; ausente ou vazio, as duas. Outro valor → `422`.
O filtro vale para tudo: lista de empresas, opções da cascata (secretarias/órgãos), `resumo` e solicitações. A resposta
devolve o filtro aplicado (`ehlicitada` em `/relatorios/empresas`; `filtros.ehlicitada` no relatório da empresa; `null` = as duas).

---

# Relatório por empresa

Filtros em cascata: **empresa → secretaria → órgão**. Cada seleção é uma chamada que já traz as opções do próximo select
e o relatório refinado.

Secretaria e órgão são os **gravados na solicitação** (o órgão do responsável no dia em que ela foi feita, e a secretaria
desse órgão). Se o responsável mudar de órgão depois, as solicitações antigas continuam onde estavam.

## GET /relatorios/empresas?ano=&inicio=&fim=&ehlicitada=&q=&per_page=

Primeiro select: só as empresas com solicitações no período, em ordem alfabética. `q` busca em razão social e CPF/CNPJ.

```json
{
  "data": [
    { "id": 3, "razaosocial": "Alfa Ltda", "cpfcnpj": "12345678000190", "solicitacoes": 12, "total": 18450.3 }
  ],
  "links": { ... },
  "meta": { ... },
  "periodo": { "inicio": "2026-01-01", "fim": "2026-12-31" }
}
```

## GET /relatorios/empresas/{empresa}?ehlicitada=&secretaria_id=&orgao_id=&ano=&inicio=&fim=&per_page=

| Chamada | `filtros.secretarias` | `filtros.orgaos` | `resumo` e `data` |
|---------|-----------------------|------------------|-------------------|
| só a empresa | secretarias com solicitações da empresa | `[]` | toda a empresa |
| + `secretaria_id` | (as mesmas) | órgãos **dessa secretaria** com solicitações da empresa | empresa + secretaria |
| + `orgao_id` | (as mesmas) | (os mesmos) | empresa + secretaria + órgão |

```json
{
  "data": [
    {
      "id": 41, "guia": "7KQ2M", "protocolo": "20260410093012AB3C", "data": "2026-04-10",
      "descricao": "Material de limpeza", "ehlicitada": true,
      "secretaria": { "id": 2, "nome": "Saúde" },
      "orgao": { "id": 5, "nome": "UBS Centro" },
      "responsavel": { "id": 9, "nome": "Bia" },
      "contrato": { "id": 4, "numerocontrato": "12/2026", "licitacao": { "id": 3, "numero": "15/2026" } },
      "natureza": null,
      "valor_total": 50
    }
  ],
  "links": { ... },
  "meta": { ... },
  "empresa": { "id": 3, "razaosocial": "Alfa Ltda", "cpfcnpj": "12345678000190" },
  "periodo": { "inicio": "2026-01-01", "fim": "2026-12-31" },
  "filtros": {
    "ehlicitada": null,
    "secretaria_id": 2,
    "orgao_id": 5,
    "secretarias": [
      { "id": 1, "nome": "Educação", "solicitacoes": 1, "total": 20 },
      { "id": 2, "nome": "Saúde", "solicitacoes": 4, "total": 220 }
    ],
    "orgaos": [
      { "id": 4, "nome": "Hospital", "solicitacoes": 2, "total": 140 },
      { "id": 5, "nome": "UBS Centro", "solicitacoes": 2, "total": 80 }
    ]
  },
  "resumo": {
    "solicitacoes": 2, "total": 80,
    "licitadas": { "solicitacoes": 1, "total": 50 },
    "diretas": { "solicitacoes": 1, "total": 30 }
  }
}
```

- `data`: solicitações da seleção, da mais recente para a mais antiga. `valor_total` = soma de quant × preço dos itens.
  Licitada traz `contrato` (e `natureza: null`); direta traz `natureza` (e `contrato: null`).
- `secretarias` e `orgaos` em ordem alfabética, cada um com a quantidade e o total no período.
- Trocar a secretaria? Limpe o `orgao_id`: um órgão de outra secretaria simplesmente não traz nada.
- Empresa de outro ente ou inexistente → `404`.

Sugestão de tela: select de empresa (de `/relatorios/empresas`) → select de secretaria (de `filtros.secretarias`) →
select de órgão (de `filtros.orgaos`), período no topo, cartões com o `resumo` e a tabela paginada.
