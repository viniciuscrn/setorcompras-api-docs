# Solicitações de compra

> Formatos comuns (paginação `?per_page=`/`?q=`, `{ data, message }`, números, erros): [padroes.md](padroes.md).

Base URL: `/api/{ente}/solicitacoes` — permissão `solicitacoes` (o relatório `totais-diretos` usa `relatorios.ver`; outros relatórios em [relatorios.md](relatorios.md)).

> Todas as rotas ficam sob o slug da instituição (`/api/{ente}/...`) e exigem `Authorization: Bearer {token}`.

Há dois tipos:

| | Licitada (`ehlicitada: true`) | Direta (`ehlicitada: false`) |
|---|---|---|
| Liga-se a | um **contrato** (`empresa_licitacao_id`) da mesma empresa, **vigente na data** | uma **natureza de despesa** ativa (`natureza_id`) |
| Itens | itens do contrato; quantidade ≤ saldo do item | produtos do catálogo com preço informado |
| Preço | sempre o **preço atual** do item do contrato | informado no item |
| Limite | saldo de cada item do contrato (bloqueia) | **limite anual** da natureza (só avisa — `aviso_limite`) |

Excluir uma solicitação (exclusão lógica) devolve o saldo ao contrato e o limite à natureza.

**Período da solicitação** (licitada e direta). O ano da data decide em qual limite anual a compra entra, então a API
limita quando ela pode ser lançada ou mexida ("hoje" é o dia do servidor):

| Data da solicitação | Quem pode criar, alterar o cabeçalho, mexer nos itens e excluir |
|---|---|
| Futura | ninguém — `422` "A data da solicitação não pode ser futura." |
| Ano corrente, até hoje | quem gerencia solicitações (admin, gerente, compras) |
| Ano anterior | só **admin e gerente**, até **31/01** do ano corrente (`SOLICITACAO_CORTE_ANO_ANTERIOR`, padrão `01-31`) |
| Dois anos atrás ou mais | ninguém (só consulta) |

Vale para a data nova (criar ou mudar a data) e para a data atual da solicitação (qualquer alteração, item ou exclusão).
Fora disso, `422` em `data`, por exemplo: "Solicitações de 2026 só podem ser lançadas ou alteradas por admin ou gerente
até 31/01/2027." ou "Solicitações de 2025 não podem mais ser lançadas nem alteradas.". Consultar continua liberado.

**Limite por unidade gestora.** O limite da natureza é contado por ano **e por unidade gestora**: a secretaria gravada na
solicitação, se for marcada como unidade gestora (fundo com CNPJ próprio), tem conta própria; as demais secretarias somam
juntas na instituição ([secretarias.md](secretarias.md)).

**Aviso fixo de limite (compra direta).** Passar do limite anual da natureza **não bloqueia**. Toda resposta com solicitação
(lista, detalhe, criação, edição) traz `aviso_limite` (string ou `null`): vem preenchido na solicitação com a qual o total
do ano na natureza **e na unidade gestora** — somando em ordem de `data` (e `id`) — passou do limite, e nas seguintes. As anteriores, que couberam,
ficam com `null`. É recalculado a cada consulta: excluir uma solicitação ou baixar um item pode tirar o aviso. Licitada → sempre `null`.

```json
"aviso_limite": "Compra direta acima do limite anual: com esta solicitação, \"Material de expediente\" soma R$ 13.250,00 em 2026 (Fundo Municipal de Saúde), limite de R$ 13.098,41."
```

---

## GET /solicitacoes

Lista paginada. Filtros: `empresa_id`, `responsavel_id`, `orgao_id`, `secretaria_id`, `empresa_licitacao_id`, `natureza_id`, `ehlicitada` (`1`/`0`), `ano`; `q` busca em guia, protocolo, descrição e razão social.

```json
{
  "data": [
    {
      "id": 1, "guia": "1JX26", "protocolo": "202604041525148K3Z", "data": "2026-03-10",
      "descricao": "Material de escritório", "obs": null, "ehlicitada": true,
      "empresa_id": 1, "empresa_licitacao_id": 1, "natureza_id": null, "responsavel_id": 2,
      "orgao_id": 5, "secretaria_id": 2, "user_id": 1,
      "empresa": { ... }, "contrato": { ..., "licitacao": { ... } }, "natureza": null,
      "responsavel": { ... }, "orgao": { "id": 5, "nome": "UBS Centro" }, "secretaria": { "id": 2, "nome": "Saúde" },
      "user": { "id": 1, "name": "Admin" }
    }
  ]
}
```

## GET /solicitacoes/{id}

Igual ao item da lista, mais `produtos` (com `produto` e `item_do_contrato`) e `valor_total`.

## POST /solicitacoes

| Campo | Tipo | Obrigatório | Regra |
|-------|------|-------------|-------|
| `data` | date | Sim | `YYYY-MM-DD` |
| `descricao` | string | Sim | |
| `obs` | string | Não | |
| `ehlicitada` | boolean | Sim | |
| `empresa_id` | integer | Sim | |
| `empresa_licitacao_id` | integer | Se licitada | contrato **da mesma empresa** e **vigente na data**; ignorado na direta |
| `natureza_id` | integer | Se direta | natureza **ativa**; ignorado na licitada |
| `responsavel_id` | integer | Sim | |

`guia`, `protocolo` e `user_id` (o usuário do token) são definidos pela API — se enviados, são ignorados.

`orgao_id` e `secretaria_id` também: a API grava o órgão do responsável e a secretaria desse órgão (retrato do momento).
Se o responsável mudar de órgão depois, a solicitação continua no órgão antigo; trocar o `responsavel_id` da solicitação
refaz o retrato. É o que usa o [relatório por empresa](relatorios.md).

Erros `422`: `empresa_licitacao_id` ("Informe o contrato…", "O contrato informado é de outra empresa."),
`data` ("A data da solicitação está fora da vigência do contrato."), `natureza_id` ("Informe a natureza…", "…desativada.").

## PUT/PATCH /solicitacoes/{id}

Mesmo body. Com itens já lançados **não é possível mudar tipo, empresa, contrato, natureza nem o ano da data** (`422` em `ehlicitada`) —
remova os itens antes.

## DELETE /solicitacoes/{id}

Exclusão lógica. `{ "message": "Solicitação removida com sucesso." }`

A solicitação excluída deixa de prender empresa, natureza, responsável, produto, usuário e item do contrato: se um deles
for excluído depois, ela é apagada de vez junto (ver `padroes.md`).

## GET /solicitacoes/{id}/documento

Dados do documento da solicitação para o **front montar e imprimir**: **Ordem de Fornecimento** (licitada) ou
**Autorização de Compra Direta** (direta). A API só entrega os dados — layout, formatação (CNPJ, moeda, datas) e
impressão/PDF ficam com o front. Permissão `solicitacoes.ver`.

**Solicitação excluída também responde** (`cancelada: true`, `solicitacao.deleted_at` preenchido) — o front imprime com a
marca d'água **CANCELADA** e o aviso "Documento sem validade". As demais rotas continuam `404` para ela.

```json
{
  "data": {
    "tipo": "autorizacao_compra_direta",            // ou "ordem_fornecimento"
    "titulo": "Autorização de Compra Direta",       // ou "Ordem de Fornecimento"
    "cancelada": false,
    "unidade_gestora": { "fundo": false, "nome": "Prefeitura Municipal de ...", "cnpj": "12345678000195" },
    "instituicao": { "id": 1, "nome": "...", "cnpj": "...", "endereco": "...", "bairro": "...", "cidade": "...", "uf": "RN",
                     "tel": "...", "cel": "...", "email": "...", "site": "...", "logo_url": "https://.../instituicao/logo", ... },
    "solicitacao": { "id": 7, "guia": "5CUGE", "protocolo": "20260310...", "data": "2026-03-10", "descricao": "...",
                     "obs": null, "ehlicitada": false, "secretaria": { "id": 1, "nome": "..." },
                     "orgao": { "id": 1, "nome": "..." }, "deleted_at": null },
    "fornecedor": { "id": 3, "razaosocial": "...", "cpfcnpj": "45982805000116", "endereco": "...", "bairro": "...",
                    "cidade": "...", "uf": "RN", "tel": "84999990000", "email": "..." },
    "contrato": null,                                // licitada: { id, numerocontrato, iniciovigencia, fimvigencia,
                                                     //   licitacao: { id, numero, objeto, modalidade, vigenciainicio, vigenciafim } }
    "natureza": { "id": 2, "nome": "Material de copa e cozinha", "descricao": "..." },   // licitada: null
    "fundamento": "Pequenas compras e pronto pagamento (art. 95, § 2º, da Lei 14.133/2021)",  // licitada: null
    "itens": [
      { "id": 10, "numero": 1, "produto_id": 5, "descricao": "Copo de vidro", "unidade": "UN", "marca": null,
        "quant": 12, "preco_unitario": 102.875, "valor_total": 1234.5,
        "motivo_fora_contrato": null, "motivo_fora_contrato_descricao": null, "justificativa": null }
    ],
    "valor_total": 1234.5,
    "valor_total_extenso": "mil duzentos e trinta e quatro reais e cinquenta centavos",
    "ordenador": { "id": 4, "nome": "Fulano", "cargo": "Diretor", "tel": "84999990000", "orgao": "Compras" },
    "lancada": { "por": { "id": 2, "name": "Maria" }, "em": "2026-03-10T14:02:11.000000Z" },
    "emitida": { "por": { "id": 9, "name": "João" }, "em": "2026-03-12T10:30:00.000000Z" }
  }
}
```

- **Cabeçalho:** `unidade_gestora` — o fundo (`fundo: true`, secretaria com `unidade_gestora`) ou a instituição; brasão em
  `instituicao.logo_url` (rota pública) e endereço em `instituicao`. Com fundo, mostrar o nome da instituição embaixo.
- **Itens:** `numero` é o nº do item no contrato (licitada) ou a ordem de lançamento. Na direta, itens com
  `motivo_fora_contrato` devem aparecer nas observações com a descrição do motivo e a `justificativa`.
- **Assinatura:** `ordenador` (o responsável da solicitação). **Rodapé:** "Lançada por `lancada.por.name` em … · Emitida
  por `emitida.por.name` em …" — `lancada.em`/`emitida.em` em ISO 8601 (UTC): converter para o horário local.

---

## GET /solicitacoes/totais-diretos?ano={ano}

Compras diretas do ano **por natureza de despesa** numa **unidade gestora**, contra o limite anual de cada uma, com o
detalhe por empresa. Aparecem as naturezas ativas e as inativas que tiveram gasto no ano. Solicitações excluídas não contam.

`?unidade_gestora_id=` (opcional): id da secretaria marcada como unidade gestora ([secretarias.md](secretarias.md)). Sem ele, a unidade
da instituição (todas as secretarias não marcadas). Secretaria que não é unidade gestora → `422`
("A secretaria informada não é uma unidade gestora."). `unidade_gestora.id` é `null` na instituição.

```json
{
  "ano": 2026,
  "unidade_gestora": { "id": 3, "nome": "Fundo Municipal de Saúde" },
  "data": [
    {
      "natureza_id": 1, "nome": "Material de expediente", "ativo": true, "ano": 2026,
      "limite_anual": 1000.0, "total_gasto": 850.0, "disponivel": 150.0, "percentual_consumido": 85.0,
      "aviso": "Limite anual de compra direta próximo do fim.",
      "empresas": [ { "empresa_id": 1, "razaosocial": "Fornecedora Ltda", "cpfcnpj": "11222333000181", "total": 850.0 } ]
    }
  ]
}
```

`aviso`: a partir de 80 % → "Limite anual de compra direta próximo do fim."; 100 % → "Limite anual de compra direta atingido.";
acima de 100 % → "Limite anual de compra direta ultrapassado." (`disponivel` fica 0; `percentual_consumido` passa de 100).
`percentual_consumido` é `null` quando o limite é 0.

---

# Itens da solicitação

Base URL: `/api/{ente}/solicitacoes/{id}/produtos`. Item de outra solicitação na URL → `404`.

## GET

```json
{
  "data": [
    {
      "id": 1, "solicitacao_id": 1, "produto_id": 3, "licitacao_produto_id": 1,
      "quant": 3, "preco_unitario": 27, "marca": "Chamex",
      "motivo_fora_contrato": null, "motivo_fora_contrato_descricao": null, "justificativa": null,
      "produto": { ... }, "item_do_contrato": { ... },
      "valor_total": 81.0
    }
  ],
  "valor_total": 91.0,
  "aviso_limite": null
}
```

`aviso_limite`: o mesmo aviso fixo da solicitação (veja acima).

## POST / PUT

**Solicitação licitada:**

| Campo | Tipo | Obrigatório | Regra |
|-------|------|-------------|-------|
| `licitacao_produto_id` | integer | Sim | item **do contrato da solicitação** |
| `quant` | number | Sim | > 0 e ≤ `quant_disponivel` do item (na edição, a quantidade do próprio item não conta) |

O `produto_id` vem do item do contrato e o `preco_unitario` é o **preço atual** do item — qualquer valor enviado é ignorado.
A `marca` é copiada do item do contrato.

**Solicitação direta:**

| Campo | Tipo | Obrigatório | Regra |
|-------|------|-------------|-------|
| `produto_id` | integer | Sim | produto **da lista de não licitados da empresa** da solicitação (`422` se não estiver; na edição também vale) |
| `quant` | number | Sim | > 0 |
| `preco_unitario` | number | Sim | ≥ 0 |
| `marca` | string | Não | até 191 caracteres; vazio limpa; ausente no `PUT` mantém a atual |
| `motivo_fora_contrato` | string | Só com contrato vigente | **obrigatório quando o produto tem saldo em contrato vigente** na data da solicitação — valores abaixo; ausente no `PUT` mantém o atual |
| `justificativa` | string | No motivo `outro` | mínimo 15 e máximo 2000 caracteres; obrigatória com `outro`, opcional nos demais; vazio limpa; ausente no `PUT` mantém a atual |

**Motivos da compra fora do contrato** (`motivo_fora_contrato`; a lista também vem em `contratos-vigentes` → `motivos`):

| Valor | Descrição |
|---|---|
| `nao_entregou` | Fornecedor do contrato não entregou |
| `urgencia` | Urgência |
| `preco_menor` | Preço menor que o do contrato |
| `quantidade_minima` | Quantidade abaixo do mínimo do contrato |
| `outro` | Outro (exige `justificativa`) |

Sem motivo, com produto que tem saldo em contrato vigente → `422` em `motivo_fora_contrato`: "Este produto tem saldo no
contrato CT-001/2026 de Papelaria Ltda. Informe o motivo da compra direta." (contrato sem número: "no contrato da licitação
001/2026"). `outro` sem justificativa → `422` em `justificativa`. Produto sem contrato com saldo: os campos são aceitos, não
exigidos. Na compra licitada são ignorados (`null`). O item devolve `motivo_fora_contrato`, `motivo_fora_contrato_descricao`
e `justificativa`.

**Limite anual da natureza (só compra direta):** o item é gravado mesmo que o total do ano na natureza (todas as empresas)
passe do `limite_anual` na unidade gestora da solicitação. Nesse caso a resposta do POST/PUT traz `aviso_limite` (senão `null`):
"As compras diretas de "Material de expediente" em 2026 (Fundo Municipal de Saúde) somam R$ 13.250,00, acima do limite anual de R$ 13.098,41."

**Aviso de preço (só compra direta):** a resposta do POST/PUT traz `aviso_preco` (string ou `null`). **Não bloqueia.**
Referências: a última compra direta do produto **na mesma empresa** (sem contar o próprio item nem solicitações excluídas)
e o **menor preço em contrato vigente** com saldo na data. Avisa quando o preço fica:

- mais de **30 %** acima da última compra da empresa — "Preço 35 % acima da última compra desta empresa (R$ 20,00 em 01/03/2026).";
- mais de **30 %** acima do contrato — "Preço 32 % acima do contrato CT-9/2026 (R$ 25,00).";
- mais de **50 %** abaixo da última compra da empresa — "Preço 52 % abaixo da última compra desta empresa (R$ 25,00 em 05/03/2026). Confira valor e unidade.".

Mais de um aviso vem no mesmo texto, separados por espaço. Abaixo do contrato não avisa (é o motivo `preco_menor`). Sem
referência (primeira compra na empresa e nenhum contrato), `null`. Percentuais iguais para todas as instituições
(`PRECO_ALERTA_ACIMA`, `PRECO_ALERTA_ABAIXO`).

**Aviso de natureza (só compra direta):** a resposta do POST/PUT traz `aviso_natureza` (string ou `null`). **Não bloqueia.**
Vem preenchido quando o produto já foi comprado em compra direta numa **natureza diferente** da desta solicitação
(qualquer empresa e data; sem solicitações excluídas nem o próprio item), citando a mais recente — sinal de lançamento na
natureza errada: "Este produto já foi comprado na natureza "Material de limpeza e higiene" (última vez em 01/03/2026).
Confira se a natureza desta solicitação está correta.". Uma solicitação tem uma natureza só (vira um empenho de uma dotação).

**Aviso de contrato vigente (só compra direta):** a resposta do POST/PUT traz `aviso` (string ou `null`). Vem preenchido
quando o produto tem saldo em algum contrato vigente na data da solicitação — comprar direto o que já foi licitado
exige o `motivo_fora_contrato` (veja acima); com ele, o item é gravado e o aviso volta para o front exibir.

```json
{
  "data": { "id": 7, "produto_id": 3, "quant": 2, "preco_unitario": 30, "marca": null, ... },
  "message": "Item adicionado à solicitação com sucesso.",
  "aviso": "Este produto tem saldo no contrato CT-001/2026 de Papelaria Ltda, por R$ 26,50. Confira se a compra direta se justifica.",
  "aviso_limite": null,
  "aviso_preco": null,
  "aviso_natureza": null
}
```

O preço fica gravado no item: aditivos posteriores não mudam itens já lançados.

## DELETE

`{ "message": "Item removido da solicitação com sucesso." }`

---

# Compra direta: produtos não licitados e contratos vigentes

Solicitações excluídas não contam.

**Produtos não licitados da empresa.** A compra direta só aceita produtos cadastrados na empresa da solicitação.
A lista fica em `/empresas/{empresa}/produtos-nao-licitados`, documentada em [empresas.md](empresas.md#produtos-não-licitados).
Ao escolher a empresa na solicitação direta, o front carrega essa lista: cada produto vem com a `ultima_compra` direta
dela, para sugerir preço e marca.

## GET /produtos/{produto}/contratos-vigentes?data=Y-m-d

Itens de contratos **vigentes na data** (padrão: hoje) com saldo para o produto, do menor preço para o maior, mais o
mesmo `aviso` devolvido na gravação do item. Use a data da solicitação. Item sem saldo não aparece.

```json
{
  "data": [
    {
      "contrato_id": 1, "numerocontrato": "CT-001/2026",
      "empresa": { "id": 4, "razaosocial": "Papelaria Ltda" },
      "licitacao": { "id": 2, "numero": "001/2026" },
      "item_id": 9, "numero_item": 1, "marca": "Chamex",
      "preco_atual": 26.5, "quant_disponivel": 10
    }
  ],
  "aviso": "Este produto tem saldo no contrato CT-001/2026 de Papelaria Ltda, por R$ 26,50. Confira se a compra direta se justifica.",
  "motivos": [
    { "valor": "nao_entregou", "descricao": "Fornecedor do contrato não entregou" },
    { "valor": "urgencia", "descricao": "Urgência" },
    { "valor": "preco_menor", "descricao": "Preço menor que o do contrato" },
    { "valor": "quantidade_minima", "descricao": "Quantidade abaixo do mínimo do contrato" },
    { "valor": "outro", "descricao": "Outro" }
  ]
}
```

Sugestão de tela: ao escolher a empresa, carregar `produtos-nao-licitados` dela (com o último preço); ao escolher o
produto, consultar `contratos-vigentes`: se `data` não vier vazio, mostrar o aviso e o select de motivo (`motivos`), com o
campo de justificativa obrigatório no "Outro", antes de gravar.

---

## Campos gerados

| Campo | Formato | Exemplo |
|-------|---------|---------|
| `guia` | 5 caracteres A-Z/0-9, único | `1JX26` |
| `protocolo` | `YYYYMMDDHHmmss` + 4 caracteres A-Z/0-9, único | `202604041525148K3Z` |
