# Da Reunião ao Documento: Design Docs de Webhooks gerados com IA

> Entrega do desafio **"Da Reunião ao Documento: Design Docs Gerados por IA"** do MBA em Engenharia de Software com IA (Full Cycle). Enunciado original: [devfullcycle/mba-ia-desafio-design-docs-com-ia](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Sobre o desafio

Uma empresa que opera um Order Management System (Node.js + TypeScript + Prisma/MySQL) decidiu, numa reunião de ~55 minutos, construir um **Sistema de Webhooks de Notificação de Pedidos**: avisar clientes B2B em menos de 10 segundos quando o status de um pedido muda. A única coisa registrada foi a transcrição da call (`TRANSCRICAO.md`).

A tarefa foi transformar essa conversa, junto com o código existente, num pacote de design docs acionável (PRD, RFC, FDD, ADRs e um tracker de rastreabilidade) **sem inventar nada**: cada requisito, decisão e restrição precisa apontar para uma fala da reunião ou para um arquivo real do repositório. Boa parte do trabalho foi separar o que **foi decidido** do que foi **descartado**, **adiado** ou ficou **em aberto**, e colocar cada coisa na "altura" certa de documento.

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
|---|---|
| **Claude Code** (CLI, modelo Claude Opus) | Ferramenta principal. Leu o repositório e a transcrição, mapeou os pontos de integração no código, redigiu todos os documentos, fez a revisão cruzada e rodou scripts de validação no próprio repositório |
| **Claude in Chrome** (extensão) | Leu o enunciado direto da plataforma Full Cycle e o fork no GitHub, nas abas abertas no navegador, para confirmar que o enunciado da plataforma e o README do repositório eram idênticos |
| **PowerShell (via Claude Code)** | Scripts de verificação do tracker: contagem por fonte, validação de cada `[hh:mm] Nome` contra a transcrição e de cada caminho de arquivo contra o disco |

## Workflow adotado

Segui a ordem sugerida no enunciado, com uma etapa de análise antes de escrever qualquer documento:

1. **Contextualização (só leitura).** Leitura integral de `TRANSCRICAO.md` e dos arquivos-chave do código: `order.service.ts` (`changeStatus`), `order.status.ts`, `shared/errors/*`, `auth.middleware.ts` (`requireRole`), `error.middleware.ts`, `validate.middleware.ts`, `shared/logger`, `config/database.ts`, `server.ts`, `app.ts`, `routes/index.ts`, `prisma/schema.prisma` e `package.json`.
2. **Inventário classificado da reunião.** Antes de escrever, a IA produziu um inventário com timestamp em cinco grupos: decisões principais, decisões secundárias, alternativas descartadas, fora de escopo/adiado e questões em aberto. Também listou as "armadilhas" (pontos em que a transcrição se corrige ou é ambígua).
3. **ADRs primeiro** (7 arquivos): as 6 decisões principais mais o snapshot do payload.
4. **RFC** em cima dos ADRs: proposta, 5 alternativas descartadas, 5 questões em aberto, links para os ADRs.
5. **FDD**: modelo de dados, fluxos, 7 contratos HTTP + o contrato de saída, matriz `WEBHOOK_*`, resiliência, observabilidade e a seção de integração com 18 arquivos reais.
6. **PRD** por último entre os grandes, como consolidação de produto, sem detalhes de implementação.
7. **Tracker**, montado varrendo os documentos prontos e **validado por script**.
8. **README** (este arquivo).

Princípios aplicados em toda a interação:
- **Toda afirmação carrega a origem no próprio texto** (`[09:17] Diego` ou caminho de arquivo). Isso facilitou montar o tracker e expôs na hora qualquer afirmação sem origem.
- **O que não tem origem é marcado, não escondido.** Decisões de implementação que a reunião não tomou aparecem no FDD como **[detalhamento FDD]** e numa seção própria do tracker.
- **Cada documento na sua altura.** O PRD não cita tabelas nem endpoints; o RFC aponta para o FDD em vez de repetir contratos; os ADRs explicam o porquê de uma decisão só.

## Prompts customizados

**1. Inventário classificado da transcrição** (base de todos os documentos)

```text
Leia TRANSCRICAO.md inteira e os arquivos de src/ que a feature de webhooks vai tocar.
NÃO escreva documentos ainda. Produza um inventário com timestamp + falante em 5 grupos:
1. Decisões principais (fechadas explicitamente por alguém, ex.: "Decidido", "Tá decidido")
2. Decisões secundárias (timeouts, headers, formato de payload, limites)
3. Alternativas DESCARTADAS, com o motivo do descarte
4. Itens FORA DE ESCOPO ou ADIADOS para fases futuras
5. Questões EM ABERTO (levantadas e não decididas)
Depois liste as "armadilhas": falas que são corrigidas mais adiante, números ambíguos,
coisas que alguém propôs mas não foram aceitas. Para o código, mapeie arquivo + linha
de cada ponto de integração (changeStatus, AppError, requireRole, error middleware, logger).
```

**2. Redação com rastreabilidade obrigatória** (usado para ADRs, RFC, FDD e PRD)

```text
Escreva docs/<DOC>.md seguindo as seções obrigatórias do enunciado.
Regras:
- Toda afirmação factual termina com a origem: `[hh:mm] Nome` da fala que a sustenta
  ou o caminho real do arquivo no repositório.
- Se precisar de um detalhe que a reunião NÃO decidiu, marque como **[detalhamento FDD]**
  e diga por que ele é necessário. Nunca apresente como decisão da reunião.
- Itens descartados ou adiados NUNCA aparecem como requisito.
- Respeite a altura do documento: PRD = por que/o quê; RFC = proposta + alternativas +
  questões abertas (2–4 páginas, sem contratos); FDD = como construir.
- Não cite bibliotecas ou ferramentas que não estão no package.json.
```

**3. Validação do tracker contra as fontes** (script gerado e executado pela IA)

```powershell
$tr = Get-Content TRANSCRICAO.md -Encoding UTF8
foreach ($f in Get-ChildItem docs -Recurse -Filter *.md) {
  $txt = Get-Content $f.FullName -Raw -Encoding UTF8
  # cada "[hh:mm] Nome" citado precisa existir como fala daquele falante
  foreach ($m in [regex]::Matches($txt, '\[(\d\d:\d\d)\] (Larissa|Marcos|Bruno|Diego|Sofia)')) {
    $k = "[$($m.Groups[1].Value)] $($m.Groups[2].Value):"
    if (-not ($tr | Where-Object { $_.StartsWith($k) })) { "$($f.Name): $k" } }
  # cada caminho de código citado precisa existir no disco
  foreach ($m in [regex]::Matches($txt, '`((src|prisma|tests)/[A-Za-z0-9_./-]+\.(ts|prisma))`')) {
    if (-not (Test-Path $m.Groups[1].Value)) { "$($f.Name): PATH $($m.Groups[1].Value)" } } }
```

## Iterações e ajustes

Foram **4 ciclos principais**: inventário → ADRs/RFC → FDD/PRD → tracker com validação. Os ajustes concretos mais relevantes:

1. **`customer_id` vindo do JWT (correção de armadilha).** Na leitura inicial, o requisito de cadastro saiu com "customer_id implícito do JWT", como o PM diz em `[09:31]`. Mas a fala é corrigida logo depois: o JWT é do operador, e o customer vai no body ou no path (`[09:32] Larissa`). Corrigido no PRD (FR-01), no FDD (seção 4.1 e contrato 6.1) e no tracker (FDD-DADOS-02).
2. **"5 tentativas" era ambíguo.** A primeira versão tratava 5 tentativas = 5 envios. Fazendo a conta, os intervalos 1m+5m+30m+2h+12h somam 14 h 36 min, o que só bate com "quase 15 horas entre primeira falha e última tentativa" (`[09:17] Diego`) se forem **envio inicial + 5 retentativas**. O FDD passou a documentar essa leitura explicitamente e a marcá-la para confirmação.
3. **Onde checar o limite de 64 KB.** Como o payload é renderizado na inserção (ADR-007), a ideia inicial era validar o tamanho ali. Na revisão, percebemos que um erro nesse ponto **desfaria a mudança de status** junto com a transação, o que contradiz `[09:40] Bruno`. A validação foi para o worker: o evento grande vai para a DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE`.
4. **Garantia de ordem prometida demais.** A primeira redação repetia "ordem garantida por order_id com single-worker". A revisão crítica mostrou que, durante um retry, um evento posterior do mesmo pedido passa na frente. Isso virou uma **limitação documentada** no FDD (5.3) e um risco no FDD e no PRD.
5. **Observabilidade sem inventar ferramentas.** A tendência natural era citar Prometheus/OpenTelemetry, mas o `package.json` não tem nada disso e a reunião decidiu "não vamos botar nada novo" (`[09:29] Bruno`). Métricas e tracing foram reescritos como **derivados** dos logs Pino e das tabelas, com a cadeia `X-Request-Id → request_id → event_id`.
6. **O tracker tinha números estimados.** A tabela de resumo saiu com contagens "de cabeça" (208 linhas, 80/20). O script de validação mediu **203 linhas, 169 TRANSCRICAO (83%) e 34 CODIGO**, e o resumo foi corrigido com os valores medidos.
7. **Caminhos de arquivo que não existem.** O mesmo script apontou `src/worker.ts` e `src/modules/webhooks/webhook.worker.ts` como inexistentes. São arquivos **propostos** na reunião, não referências quebradas, mas passaram a ser marcados como "a criar" e nunca aparecem com Fonte `CODIGO`.
8. **Convenção conflitante em `docs/adrs/README.md`.** O arquivo base sugeria nomes `0001-titulo.md`, em conflito com o formato exigido (`ADR-NNN-titulo.md`). Ele foi reescrito como índice dos ADRs no formato correto.

## Como navegar a entrega

Ordem sugerida de leitura, do "por quê" ao "como":

| # | Arquivo | O que tem |
|---|---|---|
| 1 | [`docs/PRD.md`](docs/PRD.md) | Problema, público, métricas, escopo/fora de escopo, 17 requisitos funcionais, riscos |
| 2 | [`docs/RFC.md`](docs/RFC.md) | Proposta técnica para revisão, alternativas descartadas, questões em aberto |
| 3 | [`docs/adrs/`](docs/adrs/README.md) | 7 decisões arquiteturais (índice no README da pasta) |
| 4 | [`docs/FDD.md`](docs/FDD.md) | Modelo de dados, fluxos, contratos HTTP, erros `WEBHOOK_*`, observabilidade, integração com o código |
| 5 | [`docs/TRACKER.md`](docs/TRACKER.md) | Origem de cada item (transcrição ou código) e itens de detalhamento sem origem direta |

ADRs:
- [ADR-001: Outbox no MySQL](docs/adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker separado com polling](docs/adrs/ADR-002-worker-separado-com-polling.md)
- [ADR-003: Retry com backoff e DLQ](docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md)
- [ADR-004: HMAC-SHA256 com secret por endpoint](docs/adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md)
- [ADR-005: At-least-once com X-Event-Id](docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)
- [ADR-006: Reuso dos padrões do projeto](docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007: Payload snapshot na inserção](docs/adrs/ADR-007-payload-snapshot-na-insercao.md)

Fontes: [`TRANSCRICAO.md`](TRANSCRICAO.md) (inalterada) e o código em `src/`, `prisma/` e `tests/` (inalterados).
