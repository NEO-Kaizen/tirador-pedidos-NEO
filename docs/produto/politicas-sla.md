# Política de SLA do MAAT

| Campo | Informação |
|---|---|
| **Autor(a)** | Sabrina Souza |
| **Revisão** | Time de Produto — simplificação editorial com restauração de regras e correções de consistência; decisões de produto preservadas. §5.5 formaliza comportamento antes indefinido do override. |
| **Data de criação** | 04/12/2026 |
| **Última atualização** | 04/12/2026 |
| **Versão** | 2.2 (simplificada) |
| **Status** | Em revisão — proposta para validação |
| **Documento canônico** | `docs/produto/politicas-sla.md` |
| **Substitui** | `docs/produto/regras-sla.md` e as seções 5 e 6 de `docs/produto/diretrizes-itil-neo.md` |
| **Issue** | [#32 — PRODUTO - Refinar regras de SLA das solicitações](https://github.com/NEO-Kaizen/tirador-pedidos-NEO/issues/32) |

> **Fonte única normativa de SLA do MAAT.** `regras-sla.md` e as seções 5–6 de `diretrizes-itil-neo.md` são apenas histórico/conceito. Esta política define comportamento de negócio; não define banco, cronjobs, contratos jurídicos ou penalidades externas.

---

## 1. Objetivo e escopo

A política define como o MAAT mede prazos, aplica prioridade, registra pausas, esperas e decisões, informa vencimentos, calcula a previsão de conclusão e preserva o histórico.

**Abrange:** todas as solicitações; todos os status, inclusive customizáveis; distribuição/atribuição, triagem, mapeamento, desenvolvimento e homologação; pausa, espera, decisão, encerramento, cancelamento e reabertura; indicadores, alertas, permissões, auditoria, métricas e relatórios.

**Não abrange:** penalidades contratuais; integração automática com agendas; e-mail/mensageria externa; custo/capacidade/produtividade por analista; SLA de fornecedor além do registro da dependência.

---

## 2. Conceitos

| Termo | Significado |
|---|---|
| **Etapa (Stage)** | Unidade estável de medição. Catálogo fixo do MVP: `assignment`, `triage`, `mapping`, `development`, `homologation`. |
| **Status** | Rótulo configurável da posição atual; pode ser core ou customizável. Não é etapa. |
| **`slaMode`** | Comportamento do relógio: `consume`, `pause`, `wait`, `close_cycle`, `close_cycle_wait`, `close_terminal`, `none`. |
| **`nextStageId`** | ID da etapa de destino de um status de distribuição: `2` (triage) ou `3` (mapping). |
| **Core** | Status vital cuja identidade e comportamento não podem ser alterados; garante o caminho crítico mesmo sem customizáveis. |
| **Ciclo de SLA** | Uma execução de uma etapa: etapa, política, meta, consumo, pausas e resultado. |
| **Meta de etapa** | Limite em tempo útil conforme prioridade e matriz; em Desenvolvimento, prazo manual com default/bounds. |
| **Tempo consumido** | Tempo transcorrido no calendário oficial enquanto o relógio da etapa está ativo. |
| **Tempo pausado** | Período em que uma dependência registrada suspende o consumo; a idade continua. |
| **Tempo de espera** | Período em priorização/carteira/backlog; não consome SLA, mas é registrado e entra na previsão. |
| **Espera (`sla_wait`)** | Intervalo em priorização/carteira/backlog; não consome SLA, mas a duração é registrada. |
| **Decisão (`slaState=decision`)** | Estado posterior a encerramento por decisão; não consome SLA e não é espera. A latência é lida pelo tempo por Status. |
| **Resultado de SLA** | `cumprido`, `violado`, `não classificado`, `não aplicável`, `cancelado` ou `pulada`. |
| **Resultado de negócio** | Decisão da etapa (elegível, não elegível, direcionado, backlog, duplicado, cancelado, devolvido etc.); fica no resultado da triagem/mapeamento/homologação, conforme a etapa, não no nome do status. |
| **Idade** | Tempo total desde a criação, incluindo expediente, fora do expediente, pausas, esperas e decisões. |
| **Tempo por Status** | Tempo em cada status; métrica de fluxo, **não** consumo de SLA. |
| **Prazo desejado** | Data informada pelo solicitante; independente da meta de SLA. |
| **Previsão de conclusão** | Data estimada ao solicitante; não é garantia e não expõe indicadores internos. |

> **Regra de ouro:** idade, tempo por Status, prazo desejado, tempo de espera, latência de decisão e consumo de SLA são métricas distintas; nenhuma substitui a outra.
>
> Nomes como `Elegível`, `Não elegível`, `Backlog` e `Direcionado` são rótulos de posição/legado; o **resultado de negócio** permanece no resultado da triagem/mapeamento/homologação.

---

## 3. Modelo

### 3.1. Etapas

O catálogo de etapas é **fixo e criado por migration** — não é seed configurável. Administradores **não criam etapas arbitrárias no MVP**. O seed de statuses (Anexo A do contrato) é dado de fábrica editável; não confundir com o catálogo de etapas. IDs: `1=assignment`, `2=triage`, `3=mapping`, `4=development`, `5=homologation`. No contrato, `stageId`/`nextStageId` usam IDs; o código é apenas legível.

| Etapa | Requisito | Fonte da meta | Âncora core |
|---|---|---|---|
| `assignment` | Obrigatória | Matriz por `nextStageId`; default 4h | 1 (→ triagem) e 5 (→ mapeamento) |
| `triage` | Obrigatória | Matriz | 3 |
| `mapping` | Obrigatória | Matriz | 7 |
| `development` | Opcional | Default + mínimo/máximo + alvo manual | 14 (custom) |
| `homologation` | Opcional | Matriz | 15 (custom) |

`pause`, `wait`, `close_cycle`, `close_cycle_wait` e `close_terminal` são **modos**, não etapas, e não têm meta própria. `triageMode`/`mappingMode` do motor v4 são **permissões de transição**; **não** são etapas e **não devem ser usados para medição de SLA**.

### 3.2. Status core

**Conjunto core: 1, 3, 4, 5, 7, 16 e 17.** Core não pode ser renomeado, desativado ou excluído; `stageId`, `nextStageId` e `slaMode` são imutáveis; o próprio status define o motivo.

| Status | Garantia |
|---|---|
| 1 `Solicitação enviada` | Distribuição/atribuição para triagem. |
| 3 `Em triagem` | Triagem e custódia técnica. |
| 4 `Pendente de informações` | Pausa por dependência do solicitante e complementação. |
| 5 `Aguardando mapeamento` | Distribuição/atribuição para mapeamento. |
| 7 `Em mapeamento` | Etapa de mapeamento em execução. |
| 16 `Concluído` | Encerramento bem-sucedido. |
| 17 `Cancelado` | Encerramento por cancelamento. |

- **2** é alias de distribuição→triagem; a âncora é 1.
- **5** é core porque ancora a distribuição→mapeamento; sem ela, a espera por mapeador/agendamento não seria medida.
- **14/15** são opcionais; quando existem e são percorridas, o SLA integral se aplica; quando não, são `não aplicáveis`.
- **9/10/11/12/13** não são core: 9/12 são decisão + espera; 11 é espera; 10/13 são decisões de negócio. O resultado estável é o código de resultado da triagem/mapeamento/homologação, conforme a etapa, não o rótulo do status.
- Customizáveis **nunca** são terminais; somente 16/17 encerram a solicitação.

### 3.3. Grade dos 17 status

Esta é a tabela normativa de negócio. O seed de statuses fica em `docs/produto/portal-config-statuses-amend.md` Anexo A; o catálogo de etapas é fixo por migration, não seed.

| # | Status | Core | Etapa | `nextStageId` | Modo | Observação |
|---|---|---|---|---|---|---|
| 1 | Solicitação enviada | ✅ | 1 | 2 | `consume` | Distribuição→triagem. |
| 2 | Aguardando triagem | — | 1 | 2 | `consume` | Alias de distribuição→triagem. |
| 3 | Em triagem | ✅ | 2 | — | `consume` | Trabalho de triagem. |
| 4 | Pendente de informações | ✅ | — | — | `pause` | Motivo `requester`. |
| 5 | Aguardando mapeamento | ✅ | 1 | 3 | `consume` | Distribuição→mapeamento. |
| 6 | Mapeamento agendado | — | 3 | — | `consume` | Trabalho de mapeamento/agendamento. |
| 7 | Em mapeamento | ✅ | 3 | — | `consume` | Trabalho de mapeamento. |
| 8 | Em análise de viabilidade | — | 3 | — | `consume` | Trabalho de mapeamento. |
| 9 | Elegível | — | — | — | `close_cycle_wait` | Fecha ciclo e abre espera `prioritization`. |
| 10 | Não elegível | — | — | — | `close_cycle` | Decisão; sem SLA ativo. |
| 11 | Priorizado | — | — | — | `wait` | Motivo `portfolio`. |
| 12 | Backlog | — | — | — | `close_cycle_wait` | Motivo `backlog`; fecha ciclo e espera. |
| 13 | Direcionado para outra área | — | — | — | `close_cycle` | Decisão; sem SLA ativo. |
| 14 | Em desenvolvimento | — | 4 | — | `consume` | Exige prazo manual. |
| 15 | Em homologação | — | 5 | — | `consume` | Etapa opcional. |
| 16 | Concluído | ✅ | — | — | `close_terminal` | Encerra com sucesso. |
| 17 | Cancelado | ✅ | — | — | `close_terminal` | Encerra por cancelamento. |

Múltiplos status podem compartilhar etapa/modo; são aliases. O motor não depende do nome do status, apenas de etapa, `nextStageId` e modo. **Motivo implícito (não é campo):** 4 `requester`; 9 `prioritization`; 11 `portfolio`; 12 `backlog`; terceiro/outros = status dedicado configurado. O significado de cada modo está em **§3.5**; os campos e validações do status estão em **§3.6**.

### 3.4. Status customizáveis

Novo status nasce com `isCore=false`, `isTerminal=false`, `stageId=null`, `nextStageId=null`, `slaMode=none`, `isActive=true`.

A combinação válida de modo/campos está em **§3.5**; o significado e as validações de cada campo estão em **§3.6**.

Efeitos: renomear não altera SLA/histórico porque cada pausa/espera guarda snapshot de `statusId`, `statusName`, `slaMode` e `stageId` **da etapa de origem do ciclo** (o status de pausa/espera tem `stageId` nulo); alterar etapa/modo vale para novas entradas (ciclos ativos preservam o snapshot); desativar impede novas entradas mas ciclos existentes continuam; desativar ou alterar `slaMode` de status com pausa/espera aberta é bloqueado até concluir/migrar; se o status de origem for desativado durante a pausa, a retomada exige migração para status equivalente antes de sair da pausa; desativar o último status de etapa obrigatória é bloqueado; o último de etapa opcional é bloqueado com ciclos ativos, senão a etapa fica indisponível/não aplicável; reordenar não altera SLA.

### 3.5. Modos de SLA

**Modo não é etapa.** `consume`, `pause`, `wait`, `close_cycle`, `close_cycle_wait`, `close_terminal` e `none` são comportamentos do relógio; não têm meta própria e não substituem `stageId`/`nextStageId`. `triageMode`/`mappingMode` são permissões de transição, **não** modos de SLA.

| Modo | O que faz | Campos obrigatórios | Fecha ciclo? | Abre espera? | Resultado típico | Detalhe |
|---|---|---|---|---|---|---|
| `none` | Não altera SLA; ciclo ativo continua. | — | Não | Não | — | §3.6 |
| `consume` | Inicia/continua o ciclo da etapa. | `stageId`; `nextStageId` só se `stageId=1` | Não | Não | — | §4/§6.1 |
| `pause` | Pausa o ciclo ativo. | — | Não | Não | `paused` | §6.2 |
| `wait` | Encerra o ciclo ativo como `não aplicável` e registra espera. | — | Sim | Sim | `não aplicável` | §6.3 |
| `close_cycle` | Encerra o ciclo por decisão, sem espera. | — | Sim | Não | `cumprido`/`violado`/`não classificado` | §6.5 |
| `close_cycle_wait` | Encerra o ciclo por decisão e abre espera. | — | Sim | Sim | `cumprido`/`violado`/`não classificado` + espera | §6.4 |
| `close_terminal` | Encerra o ciclo e a solicitação. | `isTerminal=true`, `isCore=true` | Sim | Não | `cumprido`/`violado`/`cancelado` | §6.6 |

> Em `pause`, `wait` e `close_cycle_wait`, o motivo é o próprio status; não há campo.

### 3.6. Campos de SLA do status

| Campo | Tipo | Quando é obrigatório | Significado | Validação |
|---|---|---|---|---|
| `stageId` | inteiro/null | `slaMode=consume` | Etapa medida pelo ciclo. | Etapa ativa; `null` em `pause`, `wait`, `close_cycle`, `close_cycle_wait`, `close_terminal` e `none`. |
| `nextStageId` | inteiro/null | `stageId=1` (`assignment`) | Etapa de destino da distribuição. | `2` (triage) ou `3` (mapping); `null` nos demais. |
| `slaMode` | enum | Sempre | Comportamento do relógio. | `none`, `consume`, `pause`, `wait`, `close_cycle`, `close_cycle_wait`, `close_terminal`; default `none`. |
| `isTerminal` | booleano | `slaMode=close_terminal` | Encerra a solicitação. | Só `true` em 16/17; customizável nunca é terminal. |
| `isCore` | booleano | Status de fábrica | Garante existência/comportamento. | Core bloqueia `stageId`, `nextStageId` e `slaMode`; o próprio status define o motivo. |

**Não há `pauseReason`/`waitReason`.** O motivo é o próprio status: 4=`requester`, 9=`prioritization`, 11=`portfolio`, 12=`backlog`. Para outro motivo, crie um status dedicado. Status core têm `stageId`, `nextStageId` e `slaMode` imutáveis. Customizável não pode ser terminal; `close_terminal` é reservado a 16/17.

---

## 4. Regras por etapa

### 4.1. Distribuição/atribuição

Etapa genérica, repetida para triagem e mapeamento via `nextStageId`.

- **Início:** status com `stageId=1` — 1/2 para triagem; 5 para mapeamento.
- **Meta padrão:** 4h em todas as prioridades nos dois contextos; parametrizável.
- **Término:** responsável da etapa de destino atribuído, primeira ação substantiva, ou entrada na etapa de trabalho.
- **Pausa/cancelamento:** pausa pelo status de pausa aplicável; cancelamento encerra como `cancelado`, **sem classificar como cumprido/violado**.
- **Sem atribuição:** ciclo vence e alerta Administradores; a etapa de trabalho não inicia.
- **Reatribuição:** não reinicia; é handoff.
- **Remoção de responsável após início do trabalho:** não reabre a distribuição; gera alerta de **“sem responsável”** e o trabalho continua.
- **Entrada direta na etapa de trabalho:** encerra a distribuição; o trabalho inicia no status de trabalho.
- **Não reabertura:** a distribuição só inicia enquanto nenhuma etapa de trabalho começou; depois, status `assignment` é `none` e não cria ciclo.

A distribuição→**triagem** é o relógio de **primeira ação interna**; a distribuição→**mapeamento** é handoff interno, não primeira ação. A primeira ação substantiva deve ser registrada no MAAT (ex.: atribuir responsável, salvar primeira análise, registrar primeira pendência, mover para etapa posterior — validar com Produto). Confirmação automática de recebimento não encerra a etapa.

### 4.2. Triagem

- **Início:** atribuição do responsável de triagem ou entrada em `Em triagem`, o que ocorrer primeiro, após a distribuição→triagem.
- **Prioridade:** pode iniciar sem prioridade e **sem meta classificatória**; o estado é **aguardando classificação**. O prazo é aplicado retroativamente quando o score é calculado. O relógio não reinicia; se o consumo já exceder o prazo, o ciclo fica vencido. Preservam-se início, horário do score, prioridade e vencimento.
- **Sem score:** o ciclo não é vencido; fica `não classificado` e aparece como pendência operacional para o Administrador.
- **Pausa:** status 4 (seed) ou status dedicado configurado; pausa e retoma o mesmo ciclo.
- **Reatribuição:** continua o mesmo ciclo; o novo analista herda o saldo.
- **Término:** conclusão, saída para mapeamento, encerramento de ciclo, espera ou terminal.
- **Não aplicável:** se a solicitação for direta a mapeamento, a triagem é `não aplicável` (pulo de fluxo, não bypass administrativo).

### 4.3. Mapeamento

- **Início:** entrada em 6 `Mapeamento agendado`, 7 `Em mapeamento` ou 8 `Em análise de viabilidade`, após a distribuição→mapeamento. Se pular a distribuição, inicia no primeiro status de mapeamento.
- **Escopo:** execução, viabilidade e conclusão; a espera por responsável/agendamento fica na distribuição→mapeamento.
- **Prioridade:** vigente no início; alteração recalcula o ciclo ativo retroativamente.
- **Pausa:** pelo status de pausa aplicável (seed: 4 solicitante; terceiro via status dedicado, se configurado); retoma o mesmo ciclo.
- **Agendamento:** manual; sem integração automática com agendas.
- **`scheduledFor`:** data/hora da reunião; **não** é meta de SLA nem previsão de entrega. Previsão usa `expectedDeliveryAt` ou equivalente; não sobrecarregar `scheduledFor`.
- **Término:** conclusão, desenvolvimento/homologação, encerramento de ciclo, espera ou terminal.

### 4.4. Desenvolvimento

- **Início:** status com etapa `development` (14 ou alias).
- **Meta:** manual, com default 40h, mínimo 4h e máximo 160h definidos na política.
- **Responsável pelo prazo:** o responsável atual (`assigneeId` ou `mappingAssigneeId`) confirma/ajusta o default dentro dos limites, com justificativa. Sem responsável, o Administrador atribui e define. O Administrador pode alterar com `sla:override`.
- **Obrigatoriedade:** a transição exige prazo válido; sem prazo, é bloqueada.
- **Registro:** autor, data/hora, valor, justificativa e histórico.
- **Prioridade:** não há matriz fixa; mudança de prioridade não altera o prazo manual.
- **Pausa:** aplicável.
- **Devolução de homologação:** encerra homologação e inicia novo ciclo de desenvolvimento com novo prazo manual.
- **Término:** conclusão, retorno à homologação, encerramento de ciclo, espera ou terminal.
- **Fora do MVP:** não existe `developmentAssigneeId`.

### 4.5. Homologação

- **Início:** status com etapa `homologation` (15 ou alias).
- **Aprovação:** encerra o ciclo; classificação `cumprido`/`violado` pelo tempo.
- **Devolução formal:** encerra o ciclo; o resultado de SLA é `cumprido`/`violado` pelo tempo, e o resultado de negócio `devolvido` fica registrado na homologação. Inicia novo ciclo de desenvolvimento.
- **Reenvio:** novo ciclo de homologação com a matriz vigente.
- **Histórico:** cada ciclo individual, com tempo, resultado e responsável.
- **Aprovação presumida:** não existe; o término da etapa não presume aprovação.

### 4.6. Etapas opcionais

Dois controles distintos:

- `stage.isEnabled` — a etapa existe no fluxo.
- `policy.stagePolicies[stageId].slaEnabled` — a etapa é medida naquela versão da política. É **por etapa**, não por contexto; `assignment` tem um único `slaEnabled`.

Disponibilidade = `isEnabled` e ao menos um status ativo apontando. Etapa habilitada sem status ativo = erro (“habilitada, mas inalcançável”); desabilitada com status ativo = erro; desabilitada com ciclos ativos = bloqueia/migra. SLA desabilitado = etapa e status fluem, mas sem ciclo/meta/alerta/conformidade; o tempo por Status continua. SLA habilitado + status ativo + solicitação entra = SLA integral. Etapa desabilitada ou fora do caminho (pulo de fluxo) = `não aplicável`, fora do denominador. Padrão de fábrica: etapas e SLA habilitados, pois 14/15 existem no seed; a opcionalidade é por solicitação.

---

## 5. Metas, prioridade, calendário e override

### 5.1. Matriz

Prazos em **horas úteis**. Todos os valores são defaults de fábrica, editáveis por versão da política.

| Etapa | Contexto | Crítica | Alta | Média | Baixa | Marco |
|---|---|---:|---:|---:|---:|---|
| Distribuição | → triagem | 4h | 4h | 4h | 4h | Criação/entrada até atribuição ou primeira ação. |
| Distribuição | → mapeamento | 4h | 4h | 4h | 4h | Entrada em `Aguardando mapeamento` até atribuição/agendamento. |
| Triagem | — | 8h | 16h | 24h | 40h | Início até conclusão da análise. |
| Mapeamento | — | 24h | 40h | 56h | 80h | Início do trabalho até conclusão. |
| Desenvolvimento | — | Manual | Manual | Manual | Manual | Default/mín/máx; alvo por solicitação. |
| Homologação | — | 8h | 16h | 24h | 40h | Entrada até aprovação/devolução formal. |

### 5.2. Prioridade

Usa o mecanismo existente de 10 critérios, pontuação normalizada 10–50 e pesos configuráveis. Não há calculadora paralela.

| Prioridade | Faixa |
|---|---|
| Baixa | 10,0–20,0 |
| Média | 20,1–30,0 |
| Alta | 30,1–40,0 |
| Crítica | 40,1–50,0 |

Mudança de prioridade é retroativa ao ciclo ativo, não reinicia o relógio e preserva vencimento anterior e histórico. Se o consumo já exceder o novo limite, o ciclo passa a vencido. Em Desenvolvimento, não altera o prazo manual.

### 5.3. Parametrização

Por etapa: matriz por etapa/prioridade (incluindo os dois contextos de `assignment`), `slaEnabled` (não por contexto), default/mín/máx de desenvolvimento e alertas. Por política/calendário: calendário. Etapas customizadas são Fase 2.

Validações: valores positivos e dentro do máximo; matriz com todas as prioridades; `slaEnabled=false` não coexiste com meta ativa da mesma etapa; alterações exigem justificativa e nova versão; “restaurar padrões” é auditado.

**Responsabilidade:** matriz, `slaEnabled`, default/mín/máx de desenvolvimento e alertas por etapa = Administrador (`sla:manage`); override de triagem/mapeamento/homologação = Administrador (`sla:override`); alvo de desenvolvimento = responsável atual (`sla:set_stage_target`) e Administrador (`sla:override`).

### 5.4. Calendário

Global e parametrizável: seg–sex, 09h–12h e 13h–18h, intervalo 12h–13h não contabilizado, 8h úteis/dia, `America/Sao_Paulo`. Feriados nacionais/estaduais/municipais são cadastrados manualmente e não consomem SLA; pontos facultativos contam como úteis, exceto se cadastrados como feriado. O cálculo considera apenas minutos dentro do expediente e dos dias úteis; noites, fins de semana, almoço e feriados não consomem.

Só `sla:manage` consulta/altera. Toda alteração registra autor, data/hora, valores anteriores/novos e vigência. Vigência futura afeta solicitações em andamento sem apagar consumo; não reinicia ciclos nem altera metas. Histórico preservado. Fora do expediente, o consumo recomeça no próximo período útil; a idade continua desde a criação.

### 5.5. Override manual

Precedência: **override de meta do ciclo** > matriz da política > defaults. O override **não altera** a etapa/modo do status; ele apenas define a meta/prazo da etapa indicada.

O Administrador informa a etapa a que se refere (triagem, mapeamento, desenvolvimento ou homologação), o prazo/data e a justificativa, no início da etapa ou durante o ciclo. Se a etapa ainda não começou, o override fica para o próximo ciclo. Não altera a matriz global. Mudança de prioridade **não** sobrescreve nem recalcula o override. Remover o override: se for da etapa do ciclo ativo, reaplica a matriz e recalcula a classificação; se for de etapa futura, apenas o remove; se a etapa já passou, descarta sem recalcular. O histórico mantém cálculo e eventual vencimento anteriores. Cada alteração registra valor anterior/novo, autor, data/hora e justificativa. A meta de distribuição é da política, não por solicitação.

---

## 6. Ciclo, pausa, espera e decisão

### 6.1. Ciclo

No máximo **um ciclo ativo** por solicitação.

- Mesma etapa/contexto + `consume` continua o ciclo.
- Outra etapa/contexto encerra o ciclo anterior e inicia o novo. O encerrado por transição é `cumprido` se consumo ≤ meta, `violado` se exceder e `não classificado` se não havia meta. Pausa aberta é encerrada antes da classificação.
- `pause` pausa o ciclo.
- `wait` encerra o ciclo como `não aplicável` e abre espera.
- `close_cycle` encerra por decisão, sem espera.
- `close_cycle_wait` encerra por decisão e abre espera.
- `close_terminal` encerra ciclo e solicitação.

A visão central dos modos e campos está em §3.5/§3.6.

### 6.2. Pausa

No seed, a única pausa é o status 4 `Pendente de informações` (solicitante). Outros motivos — terceiro/fornecedor, aprovação, etc. — usam um **status dedicado** com `slaMode=pause`, criado na configuração. **O status é o motivo; não há campo de motivo.** Qualquer status com `slaMode=pause` pausa o ciclo ativo da etapa corrente. Só é válida registrada no MAAT, com justificativa; suspende consumo, não a idade.

Registra status, justificativa, descrição da dependência, autor, início, fim/retomada e status de origem. Quando o motivo for terceiro/fornecedor, o fornecedor e o protocolo entram na descrição da dependência. Apenas uma pausa aberta por ciclo. Preserva consumo; não reinicia; período pausado não conta; retomada só quando a resposta/dependência for registrada no MAAT (inclusive resposta externa). Recomenda-se exibir “pausado — vencido”, pendente de validação de UX. Sem ciclo ativo, a pausa não cria ciclo: fica **registrada como status** e o SLA começa na próxima etapa.

### 6.3. Espera pura (`wait` — 11)

9 e 12 usam `close_cycle_wait`; 11 usa `wait` puro. 9/12 preservam conformidade; 11 registra espera.

- **Motivo implícito (não é campo):** 9 `prioritization`; 11 `portfolio`; 12 `backlog`. A ordem 11→12 é de exibição; não há progressão obrigatória.
- **Entrada (11):** **se houver** pausa aberta, encerrá-la; **se houver** ciclo ativo, encerrá-lo como `não aplicável` (trabalho interrompido não é trabalho concluído); abrir `sla_wait` com o status; derivar `slaState=waiting`; não criar meta/alertas/conformidade.
- **Durante:** sem consumo; idade e tempo por Status continuam; o cronômetro de espera avança; prioridade/forecast podem mudar; solicitante vê previsão, não o motivo interno.
- **Saída:** `consume` encerra espera e inicia ciclo com meta integral; outro status de espera (`wait`/`close_cycle_wait`) encerra a espera atual e abre a nova — se houver ciclo ativo, `close_cycle_wait` o classifica; se não, apenas abre; `close_cycle` registra decisão; `close_terminal` encerra.
- **Espera ≠ pausa:** pausa preserva o ciclo; espera encerra. Espera não pode ser pausada; uma transição para `pause` a partir de `wait`/`close_cycle_wait` é **bloqueada** — encerre a espera primeiro.

### 6.4. Decisão + espera (`close_cycle_wait` — 9/12)

Encerra o ciclo ativo como `cumprido`/`violado`/`não classificado`, abre espera imediatamente e deriva `slaState=waiting`. O status 9 é `prioritization` por definição; o 12 é `backlog`. `9 Elegível` é rótulo legado: o resultado de negócio fica no resultado da triagem/mapeamento; o status representa a espera de priorização. Um `close_cycle_wait` customizado usa o próprio status como motivo. Preserva a conformidade da triagem/mapeamento; o resultado do ciclo encerrado permanece no histórico. Se não houver ciclo ativo, apenas abre a espera (sem ciclo a classificar) e registra a entrada no histórico. A saída segue §6.3.

### 6.5. Decisão sem espera (`close_cycle` — 10/13)

Encerra o ciclo como `cumprido`/`violado`/`não classificado`, não abre espera, `slaState=decision`. O resultado de negócio deve ser registrado no resultado da triagem/mapeamento. Não é terminal; pode reabrir/mover. Se permanecer, a latência é o tempo por Status e o sistema alerta “sem próximo passo” após o limite operacional; não é violação de SLA.

### 6.6. Terminal (16/17)

Somente 16 e 17 são terminais. 16 encerra o ciclo como `cumprido`/`violado`; 17 encerra como `cancelado`, **sem classificar como cumprido/violado**. Cancelamento preserva consumo, metas, pausas, esperas, decisões, ciclos e vencimentos anteriores.

### 6.7. Reabertura e etapas puladas

Reabertura inicia novo ciclo com a política vigente; ciclos anteriores ficam associados à política de origem. Se reabrir em `consume`, o ciclo inicia imediatamente; em `pause`/`wait`/`close_cycle`/`close_cycle_wait`, não há ciclo até a próxima etapa.

**Pulo de fluxo** = a etapa não se aplica ao caminho (ex.: triagem direto para mapeamento) → `não aplicável`, sem violação e fora do denominador. **Bypass administrativo** = o Administrador força o salto de uma etapa obrigatória que o fluxo exigiria → `pulada`, fora da conformidade e auditada.

### 6.8. `slaState` (derivado, não persistido)

`active` (ciclo ativo), `paused` (pausa), `waiting` (espera), `decision` (decisão sem SLA), `terminal` (encerrada), `not_measured` (etapa existe com `slaEnabled=false`), `none` (status informativo). É sempre derivado de ciclo/pausa/espera/terminal; não é editado por endpoint.

### 6.9. Métricas

| Métrica | Fonte | É SLA? |
|---|---|---|
| Conformidade por etapa | `sla_cycle.outcome` | Sim |
| Fila de distribuição por destino | `assignment` + `nextStageId` | Sim, se `slaEnabled` |
| Espera por priorização | status 9 (`close_cycle_wait`) | Não |
| Aguardando carteira/capacidade | status 11 (`wait`) | Não |
| Espera por backlog | status 12 (`close_cycle_wait`) | Não |
| Outras esperas/customizadas | demais status `wait`/`close_cycle_wait` | Não |
| Latência de decisão | tempo por Status no estado de decisão | Não |
| Lead time | idade da solicitação; decompor por tempo por Status | Não |
| Retrabalho | devoluções de homologação/novos ciclos | Sim, por ciclo |

---

## 7. Alertas, visibilidade e previsão

### 7.1. Alertas

Alertas de consumo vão aos responsáveis internos, não ao solicitante.

| Consumo | Comportamento |
|---|---|
| 70% | Indicador visual de atenção. |
| 90% | Uma notificação ao responsável por ciclo. |
| 100% | Alerta ao responsável e Administradores; indicador persistente. |

90% é emitido uma vez por ciclo; 100% **identifica o vencimento** e não duplica. Não há escalonamento automático; usuário autorizado pode escalonar manualmente (`sla:escalate`) e notificar Administradores. Evitar duplicidade por leitura/tela/recálculo. Em pausa, 70/90/100 são avaliados na retomada. Em espera/decisão não há 70/90/100; pode haver aging operacional **se configurado**, que não é violação. Recálculo retroativo que cruze limiar emite alerta imediatamente, uma vez. Sem responsável, alertas vão aos Administradores. Canal do MVP: notificação interna; e-mail/mensageria externa fora do escopo.

### 7.2. Visibilidade

| Perfil | Visibilidade |
|---|---|
| Administrador | SLA, espera e decisão de todas as solicitações. |
| Gestor/Visualizador | Todas, quando tiver a permissão correspondente. |
| Analista | Somente solicitações sob sua responsabilidade. |
| Solicitante | Apenas a previsão de conclusão; sem percentual, meta, prioridade, espera ou situação interna. |

### 7.3. Previsão de conclusão

Data estimada, individual por solicitação. Usa calendário, metas, prioridade, pausas, esperas, decisões e prazo manual de desenvolvimento; considera etapas atuais/futuras aplicáveis; ignora etapas indisponíveis/puladas; atualiza quando o fluxo muda; não é garantia. Fórmula exata e casos sem prazo de desenvolvimento ou sem saída de espera permanecem em validação. Não exibir percentual, metas, prioridade, espera ou situação interna.

---

## 8. Governança

### 8.1. Versões

Uma política global. Criar/editar/ativar exige `sla:manage`. A solicitação usa a versão da criação; novas versões valem para solicitações criadas depois. Existentes não são recalculadas silenciosamente. Reabertura usa a versão vigente. Alteração de status/etapa vale para novas entradas; ciclos ativos preservam o snapshot. Alteração de meta/`slaEnabled` gera nova versão. Calendário aplica-se a partir da vigência, preservando consumo e sem reiniciar ciclos. O histórico preserva conteúdo, autor, data/hora de ativação e valores anteriores.

### 8.2. Permissões

| Permissão | Uso |
|---|---|
| `sla:manage` | Política, calendário, metas e `slaEnabled`. |
| `sla:pause` | Pausar/retomar via transição para status `pause`; não há endpoint separado. |
| `sla:override` | Meta manual/forecast; não confundir com bypass de status (`OVERRIDE_STATUS_ADMIN`). |
| `sla:set_stage_target` | Alvo de desenvolvimento dentro dos limites. |
| `sla:escalate` | Escalonamento manual; notifica Administradores. |
| `sla:view_all` | Indicadores de todas as solicitações. |
| `sla:view_assigned` | Indicadores das solicitações sob responsabilidade. |

Identificadores finais a confirmar no RBAC. Pausar/retomar é uma transição de status (`PATCH /status`); `sla:pause` é a guarda de negócio adicional, sem endpoint próprio. O responsável pode pausar os próprios ciclos independentemente de permissão geral de gestão.

### 8.3. Auditoria

Registrar no mínimo: versão da política; calendário/feriados/exceções; meta por etapa, `slaEnabled`, `nextStageId` e modo; início/fim de ciclo com consumo; pausas (statusId, statusName snapshot, slaMode, stageId, justificativa, dependência, autor, início/fim); esperas (statusId, statusName snapshot, slaMode, stageId, justificativa/dependência, duração); decisões e latência; score/prioridade; **alteração manual de prioridade com autor e justificativa**; **prazo de desenvolvimento, alterações, limites e responsáveis**; **override com valor anterior/novo e justificativa**; mudanças de etapa, devoluções e ciclos de homologação; entrada/saída de espera; cancelamento/conclusão/reabertura; alertas e escalonamentos; etapas puladas; “sem próximo passo”; configurações anteriores. Nomes de eventos: `contratos/audit/audit.md` (AU6); payload mínimo definido nesta seção.

---

## 9. Defaults e implantação

- **Metas:** §5.1. **Calendário:** §5.4; **feriados vazios**, cadastro manual. **Etapas obrigatórias:** habilitadas por padrão (**imutável**). **Desenvolvimento:** default 40h, mínimo 4h, máximo 160h, obrigatório na entrada. **Alertas:** 70/90/100. **Override:** permitido com justificativa. **Etapas opcionais:** habilitadas. **`slaEnabled`:** habilitado para todas as etapas. **Estimativa:** habilitada; fórmula em validação.
- `slaEnabled` pertence à versão da política, não ao catálogo de etapas. O catálogo expõe `isEnabled`; o status não tem `slaEnabled`.
- A política entra em vigor na ativação. Solicitações anteriores são **grandfathered**: não são retroativamente vencidas. Em andamento, o SLA inicia no próximo evento de etapa ou na data de corte, conforme Produto. Não fazer backfill retroativo artificial; registrar data de corte e regra na ativação.

### 9.1. Impactos de implantação

- **Contratos:** adicionar `stageId`, `nextStageId` e `slaMode`; manter `triageMode`/`mappingMode` como permissões.
- **Motor:** ciclo, pausa, espera, decisão, alertas e cálculo em horas úteis; hooks idempotentes nas transições.
- **Configuração:** telas de política, calendário e comportamento de etapa/status.
- **Fila/acompanhamento:** expor `slaState`, separar prazo desejado de SLA e alimentar a previsão.
- **Auditoria/permissões:** eventos de ciclo/espera/decisão e permissões `sla:*`.
- **Migração:** remover `pauseReason`/`waitReason`; mapear valores antigos para os status canônicos 4/9/11/12; eventos antigos mantêm o snapshot do status; sem backfill artificial.

---

## 10. Critérios de aceite

- [ ] Documento canônico aprovado e referenciado como fonte única.
- [ ] Core e grade dos 17 status definidos com `stageId`, `nextStageId` e `slaMode`.
- [ ] Distribuição genérica com 4h padrão por contexto e término por atribuição/primeira ação.
- [ ] Todas as etapas com metas parametrizáveis e `slaEnabled` por versão.
- [ ] Desenvolvimento com default/mín/máx, responsável atual e override do Administrador.
- [ ] 9/12 como `close_cycle_wait`; 11 como `wait`; 10/13 como `close_cycle`.
- [ ] Pausas, esperas, decisões e encerramentos com resultados definidos e `slaState` derivado.
- [ ] Alertas, visibilidade, previsão, versionamento, permissões e auditoria definidos.
- [ ] Impactos e migração de solicitações existentes documentados.

---

## 11. Pendências

1. Feriados: lista, origem e responsável pela manutenção.
2. Fórmula da previsão de conclusão.
3. Definição fechada de “primeira ação interna substantiva”.
4. Default/mín/máx de desenvolvimento definitivos.
5. Limite operacional de tempo em decisão para “sem próximo passo”.
6. Aging de espera: dias úteis/calendário e limites.
7. Gestor/Visualizador vê SLA, espera e decisão?
8. Data de corte e regra para solicitações existentes.
9. Exibição de “pausado — vencido” e “sem SLA ativo”.
10. Canal de notificação além da plataforma.

---

## 12. Referências

- `regras-sla.md` — histórico.
- `diretrizes-itil-neo.md` — alinhamento conceitual; regras migradas.
- `business-logic.md` — score, faixas, transição e auditoria.
- `fluxos/triagem-e-priorizacao.md` e `fluxos/registro-de-mapeamento.md` — fluxos.
- `product-response v4 — Mapeamento Motor de Status (tabela complementar).md` — motor de status.
- `portal-config-statuses-amend.md` — contrato/seed técnico.
- `Requisitos.md` e `users-and-profiles.md` — requisitos e perfis.
- `contratos/audit/audit.md` — eventos de auditoria.
- Documentos `docs/rules/*` e `docs/rbac.md` da proposta anterior pertencem ao repositório do backend; não referenciados aqui.
- PR #53 — referência legada; não prevalece.

---

## 13. Rastreabilidade resumida

| Requisito | Como usa | Resultado esperado |
|---|---|---|
| RF01/RF03 | Etapa, ciclo, estado, prazo desejado e última movimentação | Distingue prazo desejado vencido, SLA vencido, espera e decisão. |
| RF04 | Triagem, score e prioridade | Triagem separada da distribuição. |
| RF05 | Prioridade existente | Sem calculadora paralela. |
| RF06/RF07 | Distribuição e mapeamento | Previsão separada da data da reunião. |
| RF09 | Previsão de conclusão | Solicitante vê só a data estimada. |
| RF10 | `sla:*` e escopos de leitura | Permissões respeitadas. |
| RF12 | Eventos de ciclo, pausa, espera e decisão | Histórico rastreável. |
| RF13/RF14 | Ciclos, metas, pausas, esperas, decisões e resultados | Dashboard/exportação consistentes com a fila. |

Todos consomem as mesmas regras; fila, dashboard, notificações, estimativa e relatórios não podem divergir.

**Fora do seed:** pausa de terceiro/fornecedor via status dedicado configurável. **Fora do MVP:** etapas customizadas (Fase 2, ADR/issue própria; sempre opcionais, não terminais, não usadas por core). **Não muda:** prioridade 10 critérios/10–50, tempo por Status, 17 status de fábrica (customizáveis até 50), `triageMode`/`mappingMode`, terminais 16/17, ausência de escalonamento automático.
