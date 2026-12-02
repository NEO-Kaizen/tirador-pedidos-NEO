# Política de SLA Parametrizável — RF10

**Issue:** [#46 — PRODUTO - Definir política de SLA para RF10 ser implementada](https://github.com/NEO-Kaizen/tirador-pedidos-NEO/issues/46)

**Responsável:** Time de Produto
**Status:** Em revisão
**Arquivo:** `docs/produto/politica-sla-parametrizavel.md`
**Base:** [`regras-sla.md`](regras-sla.md) (issue #32) e [`diretrizes-itil-neo.md`](diretrizes-itil-neo.md), seções 5 e 6

---

## 1. Objetivo e escopo

O SLA do NEO será uma **política parametrizável**: a mecânica de contagem fica fixa no código, e os valores (calendário, prazos, vínculo dos Status, limites do semáforo) são administrados pelo Administrador em Configurações. Esta definição atende ao RF10 original ("Criar Política de SLA parametrizável") e **diverge da tarefa 1 da issue #46**, que propunha uma política fixa no código. A issue e o texto do RF devem ser atualizados para refletir esta decisão.

O documento parte das regras de `docs/produto/regras-sla.md` (issue #32) e da seção 5 de `docs/produto/diretrizes-itil-neo.md`. Ele as ajusta ao funcionamento atual do backend (Motor de Status v4) e resolve as divergências entre as duas. Onde este documento divergir delas, vale este documento.

**Dentro do escopo**

- Calendário de trabalho e contagem em horas úteis.
- Etapas de SLA e seu vínculo com o catálogo de Status.
- Matriz de prazos por etapa e prioridade.
- Início, pausa, retomada, troca de etapa e encerramento da contagem.
- Semáforo, contador e histórico do SLA.
- Telas e permissões de administração da política.

**Fora do escopo desta versão**

- Envio de alertas por e-mail (depende do RF31).
- Penalidades e contratos jurídicos de SLA.
- SLA para as etapas de Priorização e Desenvolvimento.

> **Numeração:** em `docs/produto/requests.md`, o RF10 é "Perfis de Acesso". É preciso alinhar a numeração antes de referenciar o RF10 como SLA em outros documentos.

---

## 2. Conceitos

Os termos abaixo são os canônicos para o SLA e devem entrar no `GLOSSARY.md` do backend.

| Termo | Definição | Evitar |
| --- | --- | --- |
| Política de SLA | Conjunto vigente de regras administráveis: calendário, etapas, metas e limites do semáforo. Existe uma única política ativa. | regra de SLA, contrato |
| Etapa de SLA | Trecho do ciclo de vida com meta própria: Triagem, Mapeamento e Homologação. | fase, passo |
| Meta | Tempo, em horas úteis, que uma etapa tem para ser cumprida em determinada prioridade. | prazo de SLA, teto |
| Relógio | Contagem de uma etapa em uma solicitação. Nasce ao entrar na etapa e é encerrado ao sair dela. | contador, timer |
| Tempo consumido | Soma das horas úteis em que o relógio esteve em andamento. Nunca inclui tempo pausado. | tempo gasto |
| Pausa | Período em que o relógio não avança porque a solicitação depende do Solicitante. | suspensão, congelamento |
| Calendário de trabalho | Fuso, dias úteis, expediente e feriados que definem o que é hora útil. | agenda, jornada |
| Situação do SLA | Estado lido do relógio: no prazo, em risco, vencido, pausado ou encerrado. | status do SLA (Status é termo do Motor) |
| Resultado | Desfecho gravado no encerramento do relógio: cumprido ou violado. | veredito (termo da Triagem) |

O **Prazo desejado** (`desired_deadline`), informado pelo Solicitante, continua existindo e não é SLA. A métrica "Atrasadas" da fila mede esse prazo, e não a Meta.

---

## 3. O que é fixo e o que é parametrizável

A mecânica é fixa no código para que o SLA seja auditável e não dependa de nomes; o Administrador ajusta apenas valores e vínculos. A mesma divisão já vale para o Motor de Status v4: as regras usam flags, e o catálogo é administrável.

| Item | Fixo no código | Parametrizável pelo Administrador | Padrão inicial |
| --- | --- | --- | --- |
| Unidade de contagem | Horas úteis, calculadas pelo calendário | — | — |
| Calendário de trabalho | Regra de cálculo de horas úteis | Fuso, dias úteis, faixas de expediente, feriados | `America/Sao_Paulo`; seg–sex; 09:00–12:00 e 13:00–18:00; feriados nacionais |
| Etapas de SLA | Existência das três etapas e seu papel | Ativar ou desativar cada etapa | Triagem, Mapeamento e Homologação ativas |
| Vínculo com Status | Regras de início, pausa, troca e encerramento (seção 7) | Etapa e pausa de cada Status não-core | Seção 5 |
| Metas | Uma meta por etapa e prioridade | Valor de cada célula da matriz | Seção 6 |
| Prioridade ausente | Uso de uma prioridade provisória | Qual prioridade provisória usar | Média |
| Pausa | Pausa preserva o tempo; retomada nunca reinicia do zero | Quais Status não-core pausam | Só `Pendente de informações` |
| Semáforo | Três faixas e a situação Pausado | Limite de "em risco" | 70% da meta |
| Histórico | Todo evento do relógio é gravado e imutável | — | — |

Os Status core (`1, 3, 4, 6, 7, 16, 17`) também têm o vínculo de SLA imutável, pela mesma regra que hoje protege suas flags.

---

## 4. Calendário de trabalho

Hora útil é todo minuto que cai, ao mesmo tempo, num dia útil, dentro de uma faixa de expediente e fora de um feriado, no fuso do calendário. O calendário é único para todo o portal.

- **Fuso:** padrão `America/Sao_Paulo`, o mesmo já usado pelo dashboard. Todo instante é gravado em UTC e convertido apenas para o cálculo.
- **Dias úteis:** seleção dos dias da semana. O padrão é de segunda a sexta.
- **Expediente:** uma ou mais faixas de horário, iguais para todos os dias úteis. O padrão é 09:00–12:00 e 13:00–18:00, ou seja, 8 horas úteis por dia, a jornada usada nos documentos-base.
- **Feriados:** lista cadastrada pelo Administrador, com data, nome e marca de recorrência anual. Um dia na lista não tem horas úteis. O sistema vem com os feriados nacionais semeados; feriados locais e pontos facultativos são incluídos pelo Administrador.

Isso resolve a divergência entre os documentos-base: o ITIL excluía os feriados nacionais, e o regras-sla deixava o tema em aberto. Agora os feriados são excluídos e a lista é parametrizável.

**Exibição em dias.** As metas são gravadas e exibidas em horas úteis. A tela pode mostrar o equivalente em dias dividindo pela jornada configurada (com 8 h por dia, 24 h = 3 dias úteis), apenas como auxílio de leitura.

**Alterações no calendário** valem a partir do momento em que são salvas, para todos os relógios. O tempo já consumido não é recalculado. Um feriado incluído para uma data futura passa a ser respeitado pelos relógios que estiverem abertos nessa data.

---

## 5. Etapas de SLA e vínculo com os Status

O SLA nunca decide pelo nome de um Status. Cada Status do catálogo ganha dois atributos, e são eles que movem o relógio:

- **Etapa de SLA** (`slaStage`): `triage`, `mapping`, `homologation` ou nenhuma. Indica de qual etapa é o relógio que corre enquanto a solicitação está nesse Status.
- **Pausa** (`isPaused`): o Status pausa o relógio aberto. É a mesma flag que o frontend já prevê no RF13 (tempo por Status) e que ainda falta no backend.

Regras de consistência:

- Um Status com pausa não tem etapa: ele pausa o relógio da etapa anterior.
- Um Status terminal não tem etapa nem pausa.
- Um Status restrito pode ter etapa.
- Um Status novo nasce sem etapa e sem pausa.

Vínculo semeado (referência, não invariante, exceto nos core):

| id | Status | Core | Etapa de SLA | Pausa | Efeito |
| --- | --- | --- | --- | --- | --- |
| 1 | Solicitação enviada | sim | Triagem | não | Inicia o relógio da Triagem na criação |
| 2 | Aguardando triagem | não | Triagem | não | Relógio da Triagem corre |
| 3 | Em triagem | sim | Triagem | não | Relógio da Triagem corre |
| 4 | Pendente de informações | sim | — | sim | Pausa o relógio aberto |
| 5 | Aguardando mapeamento | não | Mapeamento | não | Encerra a Triagem e inicia o Mapeamento |
| 6 | Mapeamento agendado | sim | Mapeamento | não | Relógio do Mapeamento corre |
| 7 | Em mapeamento | sim | Mapeamento | não | Relógio do Mapeamento corre |
| 8 | Em análise de viabilidade | não | Mapeamento | não | Relógio do Mapeamento corre |
| 9 | Elegível | não | — | não | Encerra o relógio aberto |
| 10 | Não elegível | não | — | não | Encerra o relógio aberto |
| 11 | Priorizado | não | — | não | Sem SLA |
| 12 | Backlog | não | — | não | Sem SLA |
| 13 | Direcionado para outra área | não | — | não | Encerra o relógio aberto |
| 14 | Em desenvolvimento | não | — | não | Sem SLA |
| 15 | Em homologação | não | Homologação | não | Inicia o relógio da Homologação |
| 16 | Concluído | sim | — | não | Encerra o relógio aberto |
| 17 | Cancelado | sim | — | não | Encerra o relógio aberto |

Três ajustes em relação aos documentos-base:

- **A Triagem começa na criação (Status 1), e não no Status 2.** Nenhum fluxo do backend leva a solicitação para `Aguardando triagem`: ela nasce em `Solicitação enviada` e entra direto na fila. Se o relógio começasse no Status 2, nunca seria aberto.
- **`Elegível` encerra o Mapeamento**, como no ITIL. O regras-sla não tratava esse Status.
- **Encerrar e ficar sem SLA têm o mesmo efeito no relógio:** em ambos, o relógio aberto é fechado com o resultado apurado naquele instante. A diferença é só de leitura de negócio. `Backlog` não tem relógio, como definido nos documentos-base.

---

## 6. Matriz de metas

Cada etapa ativa tem uma meta por prioridade, em horas úteis, editável pelo Administrador. Os valores iniciais são os dos documentos-base (8 h úteis por dia):

| Etapa | Baixa | Média | Alta | Crítica |
| --- | ---: | ---: | ---: | ---: |
| Triagem | 40 h (5 dias) | 24 h (3 dias) | 16 h (2 dias) | 8 h (1 dia) |
| Mapeamento | 80 h (10 dias) | 56 h (7 dias) | 40 h (5 dias) | 24 h (3 dias) |
| Homologação | 40 h (5 dias) | 24 h (3 dias) | 16 h (2 dias) | 8 h (1 dia) |

As colunas são as faixas da tabela `priorities`, e não nomes fixos no código. Cada célula aceita valores em horas e minutos, gravados internamente em minutos.

### Prioridade provisória

A Triagem e o Mapeamento acontecem **antes** da Priorização. No backend, `requests.priority_id` nasce nulo e só é preenchido pela calculadora de priorização, então a matriz não teria coluna para essas etapas. A regra é:

1. Se a solicitação tem prioridade calculada, usa-se essa prioridade.
2. Se não tem, usa-se a **prioridade provisória** da política, escolhida pelo Administrador. O padrão é **Média**.
3. Quando a prioridade é calculada com um relógio aberto, aplica-se a regra de mudança de prioridade (seção 8).

O relógio grava qual prioridade usou e se ela era provisória. Assim o histórico mostra de onde veio cada meta.

> **Alternativa a validar:** usar a Criticidade percebida (`perceived_criticality`), informada pelo Solicitante na mesma escala, como prioridade provisória. A vantagem é diferenciar as solicitações desde o início. O risco é o Solicitante marcar tudo como Crítica para ganhar prazo menor.

---

## 7. Ciclo do relógio

O relógio reage a toda mudança de Status, de qualquer origem: triagem, mapeamento, troca direta, pendências, RN-010 e reabertura. Ele só consome tempo no estado Em andamento.

```mermaid
stateDiagram-v2
    direction LR
    SemRelogio: Sem relógio<br/>nenhuma etapa aberta
    EmAndamento: Em andamento<br/>consome horas úteis
    Pausado: Pausado<br/>consumo congelado
    Encerrado: Encerrado<br/>cumprido ou violado

    [*] --> SemRelogio
    SemRelogio --> EmAndamento: entra em Status com etapa
    EmAndamento --> Pausado: Status com pausa
    Pausado --> EmAndamento: volta a Status da mesma etapa
    EmAndamento --> Encerrado: Status sem etapa ou de outra etapa
    Pausado --> Encerrado: sai sem voltar à etapa
    Encerrado --> EmAndamento: troca de etapa abre novo relógio
```

| Evento | Efeito no relógio |
| --- | --- |
| Entra num Status com etapa, sem relógio aberto | **Início.** Abre o relógio da etapa, grava a meta da prioridade vigente e a versão da política. |
| Troca para outro Status da mesma etapa | Nada muda; o relógio segue correndo. |
| Entra num Status com pausa | **Pausa.** Fecha o intervalo ativo; o tempo consumido fica preservado. |
| Sai da pausa para um Status da mesma etapa | **Retomada.** Abre novo intervalo ativo e continua de onde parou. Nunca reinicia do zero. |
| Entra num Status de outra etapa (pausado ou não) | **Troca de etapa.** Encerra o relógio atual e abre o da nova etapa. |
| Entra num Status sem etapa e sem pausa | **Encerramento.** Fecha o relógio e grava o resultado: _cumprido_ se o consumido é menor ou igual à meta, _violado_ se não. |
| Sai de um Status terminal para um Status com etapa | **Reabertura** (issue #148). Abre um relógio novo; os encerrados ficam intactos. |

**Cálculo.** Consumido = soma das horas úteis de todos os intervalos ativos. Restante = meta − consumido. Percentual = consumido ÷ meta. O cálculo é feito pelo backend no momento da leitura e devolvido com o instante de cálculo (`calculatedAt`), no mesmo padrão do RF13; a tela não faz o relógio correr por conta própria.

**Mesma etapa, outra vez.** Se a solicitação volta a uma etapa cujo relógio já foi encerrado (por exemplo, Mapeamento → Triagem → Mapeamento), abre-se um relógio novo, numerado como novo ciclo. O primeiro relógio e seu resultado não mudam.

**Violação.** O relógio não para ao chegar a 100%. Ele continua contando o excedente, e o resultado só é gravado no encerramento.

---

## 8. Mudança de prioridade e de política

**Prioridade.** A meta inicial vem da prioridade vigente na entrada da etapa (ITIL). Se a prioridade muda com o relógio aberto (inclusive quando a provisória é substituída pela calculada), a meta passa a ser a da nova prioridade, e o tempo já consumido é mantido (regras-sla, "Casos especiais"). As duas regras dos documentos-base são compatíveis: uma define a meta de entrada, a outra a troca.

| Exemplo | Meta | Consumido | Restante |
| --- | ---: | ---: | ---: |
| Triagem em Média (provisória) | 24 h | 6 h | 18 h |
| Priorização calcula Alta | 16 h | 6 h | 10 h |
| Priorização calcula Baixa | 40 h | 6 h | 34 h |

Se o consumido já for maior ou igual à nova meta, o relógio fica vencido naquele instante. O evento grava a prioridade anterior, a nova e as duas metas.

**Política.** Toda alteração salva gera uma nova versão da política.

- **Metas:** a nova matriz vale para os relógios abertos depois da alteração. Relógios em curso mantêm a meta que gravaram ao abrir; só uma mudança de prioridade a altera.
- **Calendário:** vale para o tempo futuro de todos os relógios (seção 4).
- **Vínculo dos Status:** vale para as próximas transições. Um relógio aberto não é recalculado porque o Status em que está mudou de configuração.
- **Semáforo:** vale imediatamente, porque é só leitura.
- **Etapa desativada:** os relógios abertos dela seguem até o encerramento; nenhum novo é aberto.

---

## 9. Semáforo, contador e alertas

A situação do SLA é lida do percentual consumido da etapa atual. O limite de "em risco" é parametrizável (padrão 70%, entre 1% e 99%); o de vencido é sempre 100%.

| Situação | Condição (padrão) | Cor | Contador |
| --- | --- | --- | --- |
| No prazo | consumido < 70% | Verde | `SLA: 18h restantes` |
| Em risco | 70% ≤ consumido < 100% | Amarelo | `SLA: 5h restantes` |
| Vencido | consumido ≥ 100% | Vermelho | `SLA vencido há 2h` |
| Pausado | Status com pausa | Cinza, com texto | `SLA pausado — aguardando informações` |
| Encerrado | Relógio encerrado | Sem cor | `Triagem: cumprido` ou `Triagem: violado em 3h` |
| Sem SLA | Nenhum relógio aberto | — | Sem contador |

A pausa sempre vem acompanhada de texto, nunca só de cor. O contador vencido mostra o excedente (decisão de UX que o regras-sla deixava em aberto), porque "quanto passou" orienta a ação melhor que um texto fixo.

**Onde aparece.** Para os perfis internos: na fila (coluna e filtro por situação), no detalhe da solicitação e no dashboard (percentual de relógios cumpridos por etapa e prioridade). O Solicitante **não** vê o SLA nesta versão: o acompanhamento público mostra só o Status público, e a meta interna não é compromisso com ele. Isso precisa ser validado com o cliente.

**Alertas.** O RF10 original prevê alertas de consumo do prazo. A política guarda os dois gatilhos (entrar em risco e vencer) e o destinatário (o Responsável da etapa). O disparo fica para uma segunda entrega, porque depende de:

- uma rotina periódica que detecte a passagem pelos limites sem que haja uma requisição;
- novos eventos na plataforma de notificações, que na v1 tem só `status_changed` e só notifica o Solicitante;
- o canal de e-mail (RF31), se o alerta também for por e-mail.

---

## 10. Permissões, auditoria e histórico

**Permissões.** No NEO, uma permissão nova exige código. Esta política cria duas:

| Permissão | Tipo | Quem tem (matriz de referência) |
| --- | --- | --- |
| `sla_policy:manage` | global | Administrador e Admin Root |
| `sla:read` | custodial (`assigned` ou `all`) | Analista em `assigned`; Gestor, Administrador e Admin Root em `all` |

A leitura da política vigente (sem edição) segue a regra de Configurações, que é pública para leitura. O Solicitante não recebe `sla:read`.

**Auditoria da política.** Cada seção salva grava um evento `sla_policy.update` na auditoria append-only, com autor, instante, versão anterior e nova. Como a entidade `sla_policy` é nova, o catálogo em código **e** o `CHECK` do banco são atualizados no mesmo PR, como exige `docs/rules/audit-trail.md`.

**Histórico do relógio.** Os eventos do relógio são gravados num registro próprio, append-only, na mesma transação da mudança de Status que os causou. Se a transação falha, nem o Status nem o evento existem.

| Evento | Dados gravados |
| --- | --- |
| Início | etapa, ciclo, prioridade (e se é provisória), meta, versão da política, Status de origem |
| Pausa | instante, Status de pausa, consumido até ali |
| Retomada | instante, Status de retorno, consumido preservado |
| Mudança de prioridade | prioridade e meta anteriores e novas, consumido |
| Encerramento | instante, Status de saída, consumido, meta, resultado (cumprido/violado) e excedente |

Na linha do tempo interna, início, pausa, retomada e encerramento aparecem como frases prontas em pt-BR, no padrão dos eventos atuais. A justificativa da pendência que causou a pausa continua no registro da pendência, sem duplicação.

---

## 11. Validações da configuração

A edição segue o padrão de Configurações: só o Administrador edita, uma seção por vez, de forma atômica. A seção é salva inteira ou recusada inteira, com código de erro estável.

**Calendário**

- Pelo menos um dia útil.
- Pelo menos uma faixa de expediente, com início menor que o fim.
- Faixas sem sobreposição, dentro do mesmo dia (sem expediente que atravesse a meia-noite).
- Fuso válido da base IANA.
- Feriados com data válida e sem repetição de data.

**Metas**

- Toda etapa ativa tem meta para todas as faixas de prioridade cadastradas.
- Meta inteira em minutos, maior que zero e de no máximo 2.000 horas.
- A prioridade provisória é uma das faixas cadastradas.

**Semáforo**

- Limite de "em risco" inteiro entre 1% e 99%.

**Vínculo dos Status** (salvo junto com a seção de Status, que já é atômica)

- Status core não podem ter etapa nem pausa alteradas: `409` com o mesmo código usado hoje para as flags core.
- Status com pausa não tem etapa.
- Status terminal não tem etapa nem pausa.
- A etapa informada existe e está ativa.

A meta não é comparada com o tamanho do dia nem com outras etapas. Uma meta de Triagem maior que a de Mapeamento é permitida, porque é escolha de negócio.

---

## 12. Impacto técnico sugerido

Esta seção orienta a implementação e não substitui a OpenAPI nem as migrations, que continuam sendo as fontes de verdade. Os nomes são sugestões.

**Pré-requisitos (dívidas atuais que o SLA expõe)**

1. **Centralizar a escrita de Status.** Hoje a RN-010 e as pendências mudam o Status fora do Motor. O relógio precisa reagir a todas as mudanças, então toda escrita de `requests.status_id` deve passar por uma única função transacional.
2. **Retorno das pendências.** Ao fechar o último item, a solicitação volta sempre para `Em triagem`. Se a pausa veio do Mapeamento, isso troca a etapa e abre um relógio de Triagem. O certo é voltar ao Status anterior à pausa.
3. **Terminal pelo nome.** A criação de pendência detecta terminal por `Concluído`/`Cancelado`. Passar a usar `is_terminal`.
4. **RF13 no backend.** Criar `statuses.is_paused` e a rota `GET /audit-logs/{protocol}/status-times`, que o frontend já consome em mock. O SLA reaproveita a mesma flag.

**Persistência**

| Tabela | Conteúdo |
| --- | --- |
| `sla_policies` | Versões da política: limite de risco, prioridade provisória, fuso, dias úteis, vigente desde, autor |
| `sla_business_hours` | Faixas de expediente da versão |
| `sla_holidays` | Data, nome, recorrência anual |
| `sla_stages` | Triagem, Mapeamento e Homologação, com flag de ativa |
| `sla_targets` | Meta em minutos por versão × etapa × prioridade |
| `statuses` (+ colunas) | `sla_stage_id` (nulável) e `is_paused` |
| `request_sla_clocks` | Relógio por solicitação × etapa × ciclo: prioridade, meta, versão, aberto/encerrado, resultado |
| `request_sla_events` | Eventos append-only do relógio (seção 10), com o mesmo guard da auditoria |

**API**

- `GET` e `PATCH /portal-config/sla`, com seções atômicas (calendário, metas, semáforo).
- `PATCH /portal-config/statuses` passa a aceitar `slaStageId` e `isPaused`.
- `GET /requests/{protocol}/sla`: relógios, eventos e situação calculada, com `calculatedAt`.
- A fila e a exportação CSV ganham situação, etapa e restante, com filtro e ordenação por situação.

**Frontend**

- Configurações: card "Política de SLA" (calendário, feriados, matriz, semáforo) e colunas de etapa e pausa no card de Status.
- Fila e detalhe: contador e semáforo (seção 9).
- Dashboard: cumprimento por etapa e prioridade.

**Testes que não podem faltar:** um relógio que atravessa fim de semana, feriado e intervalo de almoço; uma pausa no meio do expediente; uma mudança de prioridade que vence o relógio; uma reabertura; e o horário de verão, caso o fuso escolhido tenha.

---

## 13. Pontos para validação e critérios de aceite

As decisões abaixo são propostas deste documento e precisam do aval do Produto/PO e do cliente antes da implementação.

| Ponto | Proposta | Seção |
| --- | --- | --- |
| Política parametrizável em vez de fixa no código | Mecânica fixa, valores administráveis; atualizar a issue #46 e o RF10 | 1, 3 |
| Horário de expediente | 09:00–12:00 e 13:00–18:00, seg–sex | 4 |
| Feriados | Excluídos; nacionais semeados, locais pelo Administrador | 4 |
| Início da Triagem | Na criação (Status 1), e não no Status 2 | 5 |
| `Elegível` | Encerra o relógio do Mapeamento | 5 |
| Prioridade antes da Priorização | Provisória configurável, padrão Média; alternativa: Criticidade percebida | 6 |
| Retorno a uma etapa já encerrada | Novo relógio (novo ciclo) | 7 |
| Mudança de prioridade | Troca a meta e mantém o consumido | 8 |
| Contador vencido | Mostra o excedente | 9 |
| SLA visível ao Solicitante | Não, nesta versão | 9 |
| Alertas automáticos | Segunda entrega | 9 |
| Numeração do RF10 | Alinhar com `requests.md` (RF10 = Perfis de Acesso) | 1 |

**Critérios de aceite**

- [ ] O Administrador cria e edita a política de SLA: calendário, feriados, metas, prioridade provisória e limite de risco.
- [ ] O Administrador define a etapa e a pausa de cada Status não-core; os core são imutáveis.
- [ ] Toda alteração da política gera nova versão e evento de auditoria.
- [ ] O relógio abre, pausa, retoma, troca de etapa e encerra conforme a seção 7, em qualquer origem de mudança de Status.
- [ ] O tempo consumido conta só horas úteis do calendário vigente e nunca inclui pausas.
- [ ] A retomada continua de onde parou.
- [ ] A mudança de prioridade troca a meta e mantém o consumido.
- [ ] Fila, detalhe e dashboard mostram situação e contador conforme a seção 9, apenas para perfis internos.
- [ ] O histórico permite consultar, por relógio: prioridade, meta, consumido, pausas e resultado.
- [ ] Nenhuma regra de SLA depende do nome de um Status não-core.

---

## 14. Referências

- [Issue #46 — PRODUTO - Definir política de SLA para RF10 ser implementada](https://github.com/NEO-Kaizen/tirador-pedidos-NEO/issues/46)
- [Issue #32 — PRODUTO - Refinar regras de SLA das solicitações](https://github.com/NEO-Kaizen/tirador-pedidos-NEO/issues/32)
- [`regras-sla.md`](regras-sla.md)
- [`diretrizes-itil-neo.md`](diretrizes-itil-neo.md) — seções 5 e 6
- [`requests.md`](requests.md) — numeração dos RFs
- Backend NEO: `docs/rules/requests-lifecycle.md`, `docs/adr/0002-motor-de-status-v4.md`, `docs/rules/pending-items.md`, `docs/rules/assignment.md`, `docs/rules/audit-trail.md`, `docs/rules/notifications.md`, `docs/database/requests-persistence.md`
- Frontend NEO: contrato RF13 em `src/lib/types/status-time.ts` e `src/lib/config/portal-defaults.ts`
