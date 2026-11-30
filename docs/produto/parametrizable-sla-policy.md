# Política de SLA Parametrizável — MAAT v2.0 (RF10)

| Item | Valor |
| --- | --- |
| Projeto | MAAT — Módulo de Abertura e Acompanhamento de Tratativas |
| Requisito de origem | **RF10 — Criar Política de SLA parametrizável** (`DLR_MAAT_V2.pdf`, v2.0 de 09/11/2026) |
| Versão deste documento | 0.1 — rascunho para validação |
| Data | 26/11/2026 |
| Autor | Matheus Dellias |
| Público | Squad de desenvolvimento, QA|
| Status | Em andamento

---

## 1. Como ler este documento

Este documento junta o que **já está decidido** com o que é **proposta** do P.O. para o squad refinar. Cada afirmação carrega uma etiqueta:

- **[DLR]** — vem do Documento de Requisitos v2.0 (`DLR_MAAT_V2.pdf`). É requisito.
- **[Repo]** — vem do repositório (`backend-novo/docs`, ADRs, modelo de dados). É estado atual do código ou decisão técnica aceita.
- **[Proposta]** — sugestão do P.O. Pode mudar na refinagem. Valores numéricos marcados assim são **hipóteses**, não vêm do DLR nem do cliente.

> **Aviso de numeração.** No DLR v2.0 (PDF), **RF10 = Criar Política de SLA parametrizável**. Na revisão `docs/revisao-fase2/DLR_MAAT_Versao_2_1.md`, **RF10 passou a ser "Preencher área e gestor automaticamente"**, e a US10 foi reescrita. Este documento segue o DLR v2.0. A divergência precisa ser resolvida antes da refinagem (ver decisão D1, §14).

---

## 2. Objetivo

Dar ao Administrador a capacidade de **definir e manter, sem alterar código, as regras de prazo de atendimento** do MAAT, e dar ao sistema a base para medir, alertar e reportar o cumprimento desses prazos.

Por que isso importa:

- Hoje o MAAT **não tem SLA**. O atraso do legado compara o *prazo desejado* pelo solicitante com a data atual, o que mede uma expectativa e não um compromisso da equipe (**[Repo]** ADR-0024). Por isso `overdue` está **indefinido** na fila e no dashboard até esta regra existir.
- O DLR trata SLA como eixo da versão 2.0: dashboard com taxa de cumprimento (RF03), relatório de SLA e gargalos (RF15), tempo por status (RF13), pausa por terceiro (RF14) e ordem triagem → priorização → mapeamento (RF29).

### 2.1 O que o RF10 pede (texto do DLR)

> **[DLR]** "Os administradores devem configurar e gerenciar políticas de SLA, definindo **prazos de atendimento**, **calendário de dias úteis**, **critérios de priorização manual** e **alertas de consumo do prazo**, permitindo adequar o controle de atendimento às regras operacionais do negócio."

Critério de aceite **[DLR]**: *"Administrador consegue criar e editar políticas de SLA."*

### 2.2 Os quatro blocos de uma política

| Bloco do RF10 | O que a política guarda | Seção |
| --- | --- | --- |
| Prazos de atendimento | Prazo-alvo por **etapa** e por **prioridade**, em horas úteis | §5.2, §5.3 |
| Calendário de dias úteis | Jornada semanal, exceções e feriados, fuso | §5.1 |
| Critérios de priorização manual | Quando e como a prioridade pode ser definida/alterada manualmente e como isso afeta o prazo | §5.6 |
| Alertas de consumo do prazo | Limiares de consumo (%) e quem é avisado | §5.4 |

---

## 3. Escopo

### 3.1 Dentro do RF10

- Cadastro, edição, ativação e desativação de políticas de SLA pelo Administrador.
- Calendário de dias úteis e feriados da política.
- Matriz de prazos etapa × prioridade.
- Mapeamento de status do ciclo para etapas de SLA.
- Configuração de alertas de consumo.
- Auditoria de toda alteração de política (RN13).

### 3.2 Depende do RF10, mas é outro requisito

| Requisito | Relação com a política |
| --- | --- |
| RF13 — tempo gasto por status | Fornece o histórico de entradas e saídas que alimenta o relógio |
| RF14 — pausar SLA por terceiro/fornecedor | Usa a regra de pausa definida aqui |
| RF15 — relatório de SLA e gargalos | Consome os prazos e o consumo |
| RF03 — indicadores do dashboard | "Taxa de cumprimento do SLA" e "solicitações atrasadas" |
| RF20 — notificações no sistema | Canal dos alertas de consumo |
| RF31 — conector de e-mail | Canal opcional dos alertas |
| RF29 — fluxo triagem → priorização → mapeamento | Define a ordem em que prazo e prioridade ficam conhecidos |
| RF01 — solicitações paradas ou atrasadas | Passa a poder usar atraso de SLA |
| RF02 — reabrir solicitação | Define quando começa um novo ciclo de SLA |

### 3.3 Fora do escopo desta versão

- Escalonamento automático (reatribuição ou aviso a níveis superiores) ao estourar o prazo. O DLR cita "escalonamentos" no objetivo (§2.1 do DLR), mas o RF10 só pede alertas. Fica como decisão D9.
- Multas, créditos ou qualquer penalidade contratual.
- SLA para o **solicitante** (ex.: prazo para responder pendência). Hoje a pendência não tem prazo próprio (**[Repo]** §13.1 do modelo de dados).
- Substituir o campo "Prazo desejado" do formulário. Ele continua sendo contexto do solicitante.

---

## 4. Glossário

| Termo | Definição |
| --- | --- |
| **SLA** | Compromisso de prazo da equipe para tratar uma solicitação, por etapa e prioridade |
| **Política de SLA** | Conjunto parametrizável: calendário, etapas, prazos, alertas e regras de pausa |
| **Etapa de SLA** | Trecho do ciclo com prazo próprio (proposta inicial: Triagem, Mapeamento, Homologação) |
| **Prazo-alvo** | Quantidade de horas úteis permitida para uma etapa, dada uma prioridade |
| **Horas úteis** | Tempo dentro da jornada do calendário, descontados fins de semana, feriados e intervalos |
| **Relógio de SLA** | Contador de horas úteis consumidas numa etapa de uma solicitação |
| **Consumo** | Horas úteis já gastas ÷ prazo-alvo, em % |
| **Pausa** | Intervalo em que o relógio não corre (ex.: aguardando informação do solicitante) |
| **Ciclo de SLA** | Percurso completo de uma solicitação; reabertura inicia novo ciclo |
| **Prazo desejado** | Resposta do solicitante no formulário. **Não é SLA** (ADR-0024) |
| **Previsão de conclusão** | `requests.estimated_completion`, data publicada pela equipe. **Não é SLA** (ADR-0024) |

---

## 5. A política de SLA

### 5.1 Calendário de dias úteis

**[DLR]** A política deve conter "calendário de dias úteis".

**[Proposta]** O calendário tem três partes:

1. **Jornada semanal** — por dia da semana: ativo ou não, hora de início, hora de fim e intervalos. Padrão sugerido: segunda a sexta, 09:00–18:00, intervalo 12:00–13:00 (8 h úteis por dia).
2. **Exceções** — feriados e dias de ponto facultativo, com data, nome e se o dia é totalmente não útil ou tem jornada reduzida.
3. **Fuso horário** — o do portal. **[Repo]** Datas são gravadas em UTC e interpretadas no fuso do portal na fronteira (§ de `request_time_preferences` do modelo de dados). O cálculo de horas úteis precisa usar o mesmo fuso.

Regras:

- Feriados são **cadastrados pelo Administrador**; o sistema não embute lista de feriados no código.
- O calendário pertence à política e pode ser reaproveitado por outras políticas.
- Uma política ativa sempre tem um calendário válido, com pelo menos um dia útil e pelo menos uma hora útil por dia ativo.

### 5.2 Etapas de SLA e mapeamento de status

**[Repo]** O ADR-0024 registra a proposta de produto: prazo por **etapa (Triagem, Mapeamento, Homologação)** e por **prioridade**, em horas úteis, pausado em `Pendente de informações`, retomado preservando o tempo consumido e encerrado nos status terminais.

**[Repo]** O código referencia status pela **`key`**, nunca por `id` ou `name`, porque `name` é rótulo editável (ADR-0021). O mapeamento etapa ↔ status deve usar a `key`.

**[Proposta]** Mapeamento inicial sobre os 17 status do seed (§25.6 do modelo de dados):

| Ordem | `key` | Comportamento do relógio | Etapa |
| --- | --- | --- | --- |
| 1 | `solicitacao_enviada` | Inicia o relógio da Triagem | Triagem |
| 2 | `aguardando_triagem` | Corre | Triagem |
| 3 | `em_triagem` | Corre | Triagem |
| 4 | `pendente_de_informacoes` | **Pausa** a etapa em curso | (etapa de origem) |
| 5 | `aguardando_mapeamento` | Inicia o relógio do Mapeamento; corre | Mapeamento |
| 6 | `mapeamento_agendado` | Corre | Mapeamento |
| 7 | `em_mapeamento` | Corre | Mapeamento |
| 8 | `em_analise_de_viabilidade` | Corre | Mapeamento |
| 9 | `elegivel` | Parado (sem etapa) | — |
| 10 | `nao_elegivel` | Parado (sem etapa) | — |
| 11 | `priorizado` | Parado (sem etapa) | — |
| 12 | `backlog` | Parado (sem etapa) | — |
| 13 | `direcionada_para_outra_area` | Parado (sem etapa) | — |
| 14 | `em_desenvolvimento` | Parado — **fora do SLA nesta versão** (D5) | — |
| 15 | `em_homologacao` | Corre | Homologação |
| 16 | `concluido` | **Encerra** o ciclo | — |
| 17 | `cancelado` | **Encerra** o ciclo | — |

Pontos de atenção:

- O catálogo de status é administrável (renomear, desativar, reordenar). Por isso o mapeamento é **configuração da política**, validado contra os status ativos. Status novo criado pelo Administrador entra como "sem etapa" até ser mapeado.
- Só `concluido` e `cancelado` são terminais no seed (**[Repo]** §17.4). `nao_elegivel` e `direcionada_para_outra_area` **não** são terminais; a solicitação continua no fluxo.
- O RF13 menciona "triagem, mapeamento e desenvolvimento", enquanto o ADR-0024 lista Triagem, Mapeamento e Homologação. Não há consenso sobre desenvolvimento (D5).

### 5.3 Matriz de prazos (etapa × prioridade)

**[Repo]** Prioridades vêm de `prioritization.priorities`, quatro faixas por score (RN06/RN07): Baixa (10–20), Média (20,1–30), Alta (30,1–40), Crítica (40,1–50). A prioridade de uma solicitação mora **só** em `prioritization_evaluations.priority_id` (ADR-0016); o SLA a lê pela porta do domínio `prioritization`.

**[Proposta]** Armadilha de ordem: pelo RF29, a prioridade é calculada **durante a triagem**. Logo, ao iniciar a Triagem **a prioridade ainda não existe**. A matriz precisa de uma coluna **"Sem prioridade"** (padrão), usada enquanto não houver avaliação. A etapa de Triagem usa essa coluna.

Valores **hipotéticos** para o primeiro rascunho, em horas úteis. Servem para o squad dimensionar a tela e os testes, e precisam ser validados com o cliente (D2):

| Etapa | Sem prioridade | Baixa | Média | Alta | Crítica |
| --- | --- | --- | --- | --- | --- |
| Triagem | 8 h | — | — | — | — |
| Mapeamento | — | 80 h | 40 h | 24 h | 16 h |
| Homologação | — | 40 h | 24 h | 16 h | 8 h |

Regras da matriz:

- Cada célula é um número inteiro de **minutos** armazenado, exibido em horas úteis. Célula vazia significa "sem SLA para essa combinação".
- Se a prioridade da solicitação não tem célula, vale a coluna "Sem prioridade" da etapa; se também estiver vazia, a etapa **não tem SLA** (relógio não corre, nada é medido).
- A matriz acompanha as faixas de `priorities` existentes. Se o Administrador criar ou remover faixas no futuro, a tela precisa refletir isso.

### 5.4 Alertas de consumo

**[DLR]** "alertas de consumo do prazo".

**[Proposta]**

| Campo | Descrição | Padrão sugerido |
| --- | --- | --- |
| Limiares | Lista de percentuais de consumo que disparam alerta | 50 %, 80 %, 100 % |
| Destinatários | Responsável pela solicitação; opcionalmente o Gestor | Responsável |
| Canal | Notificação no sistema (RF20); e-mail (RF31) opcional | In-app |

Regras:

- Cada limiar dispara **no máximo uma vez** por etapa e por ciclo (idempotente). Pausa e retomada não reabrem um limiar já disparado.
- 100 % significa **prazo estourado**; é o que alimenta `overdue`.
- Falha no envio de e-mail **não bloqueia** o fluxo principal (**[DLR]** RF31: retentativa e alerta ao administrador).
- Todo alerta emitido é registrado (origem automática, solicitação, etapa, limiar).

### 5.5 Pausa e retomada

Há **dois motivos de pausa** com origens diferentes:

| Motivo | Origem | Gatilho | Retomada |
| --- | --- | --- | --- |
| Aguardando solicitante | **[Repo]** Abrir lote de pendências move a solicitação para `pendente_de_informacoes` (§13.1) | Automático, pela mudança de status | Automático, quando todos os itens do lote estão ao menos `responded` |
| Aguardando terceiro ou fornecedor | **[DLR]** RF14 | Manual, pelo analista, com motivo obrigatório | Manual, ao retorno do terceiro |

Regras:

- Pausa **preserva o tempo já consumido** (ADR-0024) e a retomada continua dele.
- O período pausado é **auditado** e **distinto** do consumo (**[DLR]** RF13/RF14).
- Pausas sobrepostas (solicitante e terceiro ao mesmo tempo) contam uma só vez; o relógio só volta a correr quando **todas** terminarem.
- **[Proposta]** Pausa de terceiro **não** exige um status novo no catálogo. Ela é registrada como pausa com motivo, independente do status. O DLR v2.0 desenha um estado `Pausada_SLA`, mas o catálogo de status é administrável e o núcleo é imutável; modelar pausa como entidade evita criar status protegido (D4).

### 5.6 Critérios de priorização manual

**[DLR]** A política define "critérios de priorização manual". O texto é aberto e **não está detalhado** no DLR (D3).

**[Repo]** Hoje a prioridade sai do **cálculo**: média ponderada de 10 critérios com pesos administráveis (RN06 a RN08), registrada como avaliação.

**[Proposta]** Interpretação para refinar: a política define **se e como o analista pode substituir a prioridade calculada**, e o efeito disso no prazo.

- Permissão: só perfis com `prioritization:write` (**[Repo]** Apêndice B).
- Justificativa **obrigatória** e registro em auditoria com valor anterior e novo (RN13).
- Ao mudar a prioridade durante uma etapa, o prazo da etapa em curso é **recalculado** com o novo alvo, **mantendo o consumo já acumulado** (D6).
- A política pode restringir a mudança, por exemplo exigindo justificativa mínima ou limitando rebaixamento. O nível de rigor é decisão do cliente.

### 5.7 Vigência e alteração da política

**[Repo]** O modelo já adota o padrão "mudanças refletem nos próximos cálculos" para os pesos de priorização (RN08).

**[Proposta]** Ao iniciar uma etapa, o relógio guarda um **snapshot** do prazo aplicado (política, versão e minutos). Alterar a política **não muda** relógios em curso; vale para as próximas etapas iniciadas (D7). Isso impede que uma edição de política "estoure" ou "salve" retroativamente centenas de solicitações abertas.

### 5.8 Qual política vale para uma solicitação

**[DLR]** O texto fala em "políticas" no plural e o critério de aceite é "criar e editar políticas".

**[Proposta]**

1. Existe **exatamente uma política padrão** ativa.
2. Opcionalmente, uma política pode ser associada a categorias (`categories`). **[Repo]** A categoria já determina o formulário (ADR-0022).
3. A solicitação usa a política da sua categoria; sem associação, usa a padrão.
4. A política é resolvida **quando o ciclo inicia** e fica registrada no relógio (D8).

---

## 6. Como o relógio funciona

### 6.1 Estados do relógio

```mermaid
stateDiagram-v2
    [*] --> Parado
    Parado --> Correndo: entra em status de etapa
    Correndo --> Pausado: pendente_de_informacoes ou pausa de terceiro
    Pausado --> Correndo: todas as pausas terminam
    Correndo --> Parado: sai da etapa sem status terminal
    Correndo --> Encerrado: status terminal
    Pausado --> Encerrado: cancelado
    Parado --> Encerrado: status terminal
    Encerrado --> Parado: reabertura (novo ciclo)
```

### 6.2 Cálculo

- **Consumo da etapa** = soma das horas úteis em que o relógio esteve `Correndo`, dentro da jornada do calendário, descontadas pausas.
- **Restante** = prazo-alvo − consumo.
- **Estourou** quando consumo > prazo-alvo. **Atraso** = consumo − prazo-alvo.
- **Prazo final projetado** = instante em que o consumo atingirá o alvo, supondo o relógio correndo daqui em diante.
- Etapa encerrada **dentro** do alvo é "cumprida"; **fora** é "descumprida".
- Cumprimento (%) = etapas cumpridas ÷ etapas encerradas com SLA, no período.

### 6.3 Exemplo trabalhado

Calendário: segunda a sexta, 09:00–18:00, intervalo 12:00–13:00 (8 h úteis/dia). Solicitação **Alta** entra no Mapeamento (prazo-alvo **24 h úteis**) na **quinta, 10:00**.

| Momento | O que acontece | Consumo acumulado |
| --- | --- | --- |
| Quinta 10:00 | Relógio inicia | 0 h |
| Quinta 18:00 | Fim do dia (10–12 = 2 h; 13–18 = 5 h) | 7 h |
| Sexta 09:00 | Lote de pendências aberto → `pendente_de_informacoes` | 7 h (**pausado**) |
| Segunda 15:00 | Solicitante responde; retorna ao fluxo (**retoma**) | 7 h |
| Segunda 18:00 | Fim do dia (15–18 = 3 h) | 10 h |
| Terça 18:00 | Dia completo (8 h) | 18 h |
| Quarta 12:00 | 09–12 = 3 h | 21 h |
| **Quarta 16:00** | 13–16 = 3 h → alvo atingido | **24 h** |

O prazo final é **quarta, 16:00**. Sem a pausa, seria **terça, 10:00**. Esse caso deve virar teste automático (RFN05).

### 6.4 Casos de borda que o squad precisa cobrir

- Evento fora do expediente (relógio só começa a contar na próxima hora útil).
- Evento em feriado ou fim de semana.
- Mudança de política enquanto há relógio em curso (snapshot, §5.7).
- Mudança de prioridade no meio da etapa (§5.6).
- Pausa e retomada no mesmo minuto.
- Pausas sobrepostas (solicitante + terceiro).
- Duplicidade (RF25): solicitação marcada como duplicada encerra o relógio sem contar como cumprida nem descumprida (D10).
- Reabertura (RF02): novo ciclo, histórico do anterior preservado (D10).
- Cancelamento antes da triagem (RF07): encerra o ciclo.
- Edição de calendário (feriado criado depois) sobre relógios em curso: **proposta** é que feriados novos valham para o futuro do relógio, pois o cálculo é feito sobre o tempo ainda não decorrido.
- Mudança de status fora do fluxo normal por `request:status_override`.

---

## 7. Regras de negócio propostas

Numeração provisória `RN-SLA-xx`, para não colidir com RN01–RN14 do DLR. Quando aprovadas, podem ser renumeradas a partir de RN15.

| Código | Regra |
| --- | --- |
| RN-SLA-01 | O prazo desejado do solicitante e `estimated_completion` **nunca** são usados como SLA nem como base de atraso (ADR-0024). |
| RN-SLA-02 | O prazo-alvo é definido por **etapa** e **prioridade** e medido em **horas úteis** do calendário da política. |
| RN-SLA-03 | O relógio de uma etapa corre apenas em status mapeados para essa etapa e fora de pausa. |
| RN-SLA-04 | Pausa preserva o consumo; retomada continua do valor preservado. |
| RN-SLA-05 | Estar em `pendente_de_informacoes` pausa o relógio automaticamente. |
| RN-SLA-06 | Pausa por terceiro ou fornecedor é manual, exige motivo e é auditada (RF14). |
| RN-SLA-07 | Status terminais encerram o ciclo de SLA. |
| RN-SLA-08 | Sem prioridade definida, vale a coluna "Sem prioridade" da etapa. Sem célula aplicável, a etapa não tem SLA. |
| RN-SLA-09 | Cada limiar de alerta dispara uma única vez por etapa e ciclo. |
| RN-SLA-10 | Alterar política não altera relógios em curso; vale para etapas iniciadas depois (snapshot). |
| RN-SLA-11 | Mudança manual de prioridade exige justificativa e recalcula o alvo da etapa em curso, mantendo o consumo. |
| RN-SLA-12 | Toda criação, edição, ativação, desativação de política e toda pausa manual geram registro imutável de auditoria (RN13). |
| RN-SLA-13 | Deve existir exatamente uma política padrão ativa; ela não pode ser desativada nem excluída enquanto for a padrão. |
| RN-SLA-14 | Uma política em uso por relógios ou histórico **não é excluída**; é desativada. |
| RN-SLA-15 | Solicitante e painel público **não veem** consumo, alvo, alertas nem notas de SLA (RN04). |
| RN-SLA-16 | O mapeamento etapa ↔ status usa a `key` do status e só aceita status ativos (ADR-0021). |

---

## 8. Requisitos funcionais derivados do RF10

### 8.1 Tela de administração de SLA

Fica na área de configurações do administrador (hoje `configuracoes`, ao lado dos cards de status, categorias e pesos de priorização).

| Id | Requisito | Prioridade |
| --- | --- | --- |
| SLA-F01 | Listar políticas (nome, situação, padrão, última alteração) | Must |
| SLA-F02 | Criar política com nome, descrição, calendário, matriz de prazos e mapeamento de etapas | Must |
| SLA-F03 | Editar política existente | Must |
| SLA-F04 | Ativar e desativar política; marcar uma como padrão | Must |
| SLA-F05 | Gerenciar calendário: jornada semanal, intervalos, fuso | Must |
| SLA-F06 | Gerenciar feriados e exceções (criar, editar, remover) | Must |
| SLA-F07 | Editar matriz etapa × prioridade, exibida em horas úteis | Must |
| SLA-F08 | Mapear status do ciclo para etapas, com aviso de status ativo sem etapa | Must |
| SLA-F09 | Configurar limiares, destinatários e canais de alerta | Should |
| SLA-F10 | Duplicar política | Could |
| SLA-F11 | Associar política a categorias | Should |
| SLA-F12 | Pré-visualizar o prazo final de uma solicitação fictícia (data de início + prioridade) | Could |
| SLA-F13 | Ver o histórico de alterações da política (a partir da auditoria) | Should |

### 8.2 Validações da tela

- Nome obrigatório e único.
- Prazos inteiros positivos; mínimo de 1 h útil.
- Calendário com pelo menos um dia útil; horário de fim maior que o de início; intervalos dentro da jornada e sem sobreposição.
- Feriado sem data duplicada.
- Limiares entre 1 e 100, sem repetição.
- Todo status **ativo e não terminal** ou aparece mapeado, ou aparece como "sem etapa" explícito.
- Não permitir salvar política ativa com matriz toda vazia.

### 8.3 Permissões

**[Repo]** O catálogo de permissões (Apêndice B) tem `portal_config:read` e `portal_config:manage`, hoje restritos a Administrador e Admin Root. O Gestor **não** tem `portal_config:read`. Uma chave nova exige código e ponto de verificação (ADR-0025).

**[Proposta]** Reaproveitar `portal_config:read/manage` para a política (D11). Para **ver** consumo e atraso nas telas operacionais, usar as chaves já existentes: `queue:read`, `request:read` e `reports:read`. Quando o RBAC configurável chegar (Apêndice C), a separação de chaves de SLA pode ser feita sem mudar o contrato.

### 8.4 Auditoria

**[Repo]** A auditoria é por entidade e por ação, em código; `audit_entries` é append-only e carrega `request_id` (ADR-0020). **[Proposta]** Novas entidades: política de SLA, calendário, pausa. Novas ações: criação, atualização, ativação, desativação, definição como padrão, pausa e retomada. Cada registro carrega valores anterior e novo.

---

## 9. Modelo de dados sugerido

**[Repo]** Convenções: cada domínio é dono das suas tabelas e migrations (ADR-0004), chaves `uuid` v4, nomes em `snake_case`, constraints nomeadas (`uk_`, `ck_`, `idx_`), tempos em UTC, portabilidade entre dialetos via Knex (ADR-0003, ADR-0009). Proposta: um domínio novo `sla`.

| Tabela | Finalidade | Colunas principais |
| --- | --- | --- |
| `sla_policies` | A política | `id`, `name` (único), `description`, `calendar_id`, `is_active`, `is_default`, `created_at`, `updated_at` |
| `sla_calendars` | Calendário | `id`, `name`, `timezone` |
| `sla_calendar_hours` | Jornada semanal | `calendar_id`, `weekday` (0–6), `start_time`, `end_time`, `break_start`, `break_end` |
| `sla_calendar_exceptions` | Feriados e exceções | `calendar_id`, `date`, `name`, `kind` (`closed`, `reduced`), horários opcionais |
| `sla_stages` | Etapas da política | `id`, `policy_id`, `key`, `name`, `display_order` |
| `sla_stage_statuses` | Status que pertencem à etapa | `stage_id`, `status_key` |
| `sla_targets` | Matriz de prazos | `stage_id`, `priority_id` (nulo = "sem prioridade"), `target_minutes` |
| `sla_alert_rules` | Limiares de alerta | `policy_id`, `threshold_percent`, `notify_responsible`, `notify_manager`, `channels` |
| `sla_policy_categories` | Associação opcional | `policy_id`, `category_id` |
| `sla_clocks` | Relógio por solicitação e etapa | `id`, `request_id`, `cycle`, `stage_key`, `policy_id`, `target_minutes` (snapshot), `started_at`, `ended_at`, `consumed_minutes`, `state` |
| `sla_pauses` | Pausas | `clock_id`, `reason` (`requester`, `third_party`), `started_at`, `ended_at`, `note`, `created_by_user_id` |
| `sla_alerts_sent` | Alertas emitidos (idempotência) | `clock_id`, `threshold_percent`, `sent_at` |

Observações:

- `sla_targets.priority_id` aponta para `prioritization.priorities`. Por ADR-0004, a leitura entre domínios é por **porta** (`PrioritizationReader`), não por consulta direta.
- Constraints sugeridas: `ck_sla_targets_target_minutes_positive`, `ck_sla_alert_rules_threshold_range` (1–100), UNIQUE `uk_sla_policies_name`, UNIQUE parcial para uma única política padrão.
- Os nomes e tipos finais devem seguir o `docs/03-Data-Model.md` e passar pela revisão de arquitetura.

### 9.1 Dependência crítica: histórico de status

No `03-Data-Model.md` **não encontrei** uma tabela de histórico de mudanças de status. Hoje, a única memória das mudanças é a trilha de auditoria (`audit_entries`, ação de mudança de status). O relógio de SLA, o tempo por status (RF13) e o relatório de gargalos (RF15) dependem de saber **quando** cada status começou e terminou. O squad precisa decidir entre:

1. Reconstruir o histórico a partir da auditoria (acopla SLA ao formato do log); ou
2. Criar uma tabela própria de transições de status, alimentada pelo mesmo evento que gera a auditoria.

**Recomendação:** opção 2 (D12). Ela serve ao RF13, ao RF15, ao RF32 (BI) e ao relógio, e evita que regra de negócio dependa de texto de auditoria.

---

## 10. Integração com o resto do sistema

| Ponto | Mudança esperada |
| --- | --- |
| Fila (`queue`) | `overdueRequests` e `situation=overdue` passam a ter semântica válida: **estouro de SLA**. Exibir consumo/alvo restante por solicitação |
| Dashboard (`reports`) | Publicar `overdue` e **taxa de cumprimento do SLA** (RF03, seção Desempenho Operacional) |
| Detalhe da solicitação | Mostrar etapa atual, alvo, consumo, prazo final projetado e pausas, **somente na visão interna** |
| Painel público | Nenhum dado de SLA (RN04, RN-SLA-15). Pode mostrar a previsão publicada (`estimated_completion`), que continua sendo previsão |
| Pendências | A abertura e o fechamento do lote disparam pausa e retomada automáticas |
| Triagem/priorização | Ao registrar a avaliação, resolve a prioridade e aplica o alvo da etapa correspondente |
| Notificações (RF20) | Novo tipo de evento: alerta de consumo |
| E-mail (RF31) | Alerta opcional por e-mail, sem bloquear o fluxo |
| BI (RF32) | Exportar relógios, pausas e alvos no dataset, com dicionário de dados |
| Exportação (RF12) | Incluir campos de SLA, respeitando permissão (ocultação de sensíveis) |
| Auditoria | Eventos novos conforme §8.4 |

**[Repo]** ADR-0024 deixa um passivo explícito: enquanto o SLA não existir, `queue.overdueRequests`, `dashboard.overdue` e `situation=overdue` **não têm semântica válida**. Esta entrega fecha essa pendência; o squad deve atualizar a matriz de contratos.

---

## 11. Requisitos não funcionais

| Id | Requisito |
| --- | --- |
| SLA-N01 | **Determinismo:** mesma entrada, mesmo resultado. O cálculo usa o relógio injetável do projeto (porta `Clock`), nunca `Date.now()` direto |
| SLA-N02 | **Precisão:** cálculo em minutos inteiros; sem acumular erro de ponto flutuante |
| SLA-N03 | **Fuso:** armazenar em UTC, calcular no fuso do calendário, tratar mudança de horário se o fuso a tiver |
| SLA-N04 | **Desempenho:** abrir a fila e o dashboard não pode recalcular todos os relógios a cada requisição; usar consumo materializado por evento ou job, com tolerância de atualização a definir |
| SLA-N05 | **Idempotência:** reprocessar um evento ou job não duplica pausas, alertas nem consumo |
| SLA-N06 | **Concorrência:** pausa/retomada e mudança de status simultâneas devem resolver sem corromper o relógio (RFN06) |
| SLA-N07 | **Auditoria:** imutável, com valores anterior e novo (RN13) |
| SLA-N08 | **Testabilidade:** cálculo isolado em função pura, coberta por testes com tabela de casos (RFN05) |
| SLA-N09 | **Ambiente reproduzível:** migrations e seed de uma política padrão e calendário fictícios (RFN07) |
| SLA-N10 | **Resiliência:** falha no envio de alerta não bloqueia o fluxo (RF31) |
| SLA-N11 | **Interface:** skeleton loader nas tabelas (RFN01), erros por toast unificado (RFN02) |

---

## 12. Critérios de aceite

### 12.1 Mínimos do RF10 (os do DLR)

```gherkin
Cenário: Administrador cria uma política de SLA
  Dado que estou autenticado como Administrador
  Quando crio uma política com calendário, matriz de prazos e mapeamento de etapas válidos
  Então a política é salva e aparece na lista
  E a criação é registrada na auditoria com responsável, data e valores novos

Cenário: Administrador edita uma política de SLA
  Dado que existe uma política cadastrada
  Quando altero um prazo-alvo e salvo
  Então a política é atualizada
  E a auditoria registra o valor anterior e o novo
```

### 12.2 Parametrização

```gherkin
Cenário: Calendário com feriado
  Dado uma política com um feriado cadastrado na quinta-feira
  Quando calculo o prazo de uma etapa iniciada na quarta-feira
  Então a quinta-feira não conta como dia útil

Cenário: Edição de política não afeta relógios em curso
  Dado uma solicitação com etapa em andamento e alvo de 24 h úteis
  Quando o Administrador altera o alvo para 16 h úteis
  Então a etapa em andamento continua com 24 h
  E a próxima etapa iniciada usa 16 h

Cenário: Status sem etapa
  Dado que o Administrador cria o status "Em revisão jurídica"
  Quando abre o mapeamento de etapas da política
  Então o status aparece como "sem etapa" até ser mapeado

Cenário: Política padrão obrigatória
  Dado que existe apenas uma política ativa e ela é a padrão
  Quando tento desativá-la
  Então o sistema recusa e explica o motivo

Cenário: Validações
  Quando informo prazo zero, horário de fim anterior ao de início ou feriado duplicado
  Então o sistema bloqueia o salvamento e indica o campo
```

### 12.3 Comportamento do relógio (dependente de RF13/RF14, para a Sprint de execução)

```gherkin
Cenário: Pausa por pendência de informação
  Dado uma solicitação com 7 h úteis consumidas no Mapeamento
  Quando o analista abre um lote de pendências
  Então o relógio pausa com 7 h consumidas
  E o período pausado fica registrado e distinto do consumo

Cenário: Retomada
  Dado o lote de pendências respondido pelo solicitante
  Quando a solicitação retorna ao fluxo
  Então o relógio continua de 7 h, não de zero

Cenário: Cálculo do exemplo trabalhado
  Dado a política e o calendário do §6.3
  Então o prazo final projetado é quarta-feira às 16:00

Cenário: Alerta de consumo
  Dado um limiar de 80 %
  Quando o consumo da etapa atinge 80 %
  Então o Responsável recebe uma notificação no sistema
  E o alerta de 80 % não é repetido naquela etapa

Cenário: Visibilidade
  Dado um solicitante acompanhando a solicitação no painel público
  Então não vê alvo, consumo, alertas ou notas de SLA
```

---

## 13. Sugestão de entrega

**[DLR]** O cronograma planeja o RF10 na **Sprint 1 (16/11 a 21/11)**, junto com RF05, RF18, RF19, RF22, RF23 e RF26. Hoje é 26/11, na Sprint 2. Confirmar com o Gerente de Projeto em que pé está o RF10 antes de planejar o que segue.

Proposta de fatiamento vertical, para que cada fatia entregue valor testável:

| Fatia | Conteúdo | Entrega | Depende de |
| --- | --- | --- | --- |
| **A — Política** | CRUD de política, calendário, feriados, matriz, mapeamento de etapas, padrão/ativo, auditoria (SLA-F01 a F08) | Critério de aceite do RF10 do DLR | — |
| **B — Motor puro** | Função de cálculo de horas úteis, testada com tabela de casos, sem integração | Exemplo do §6.3 passando | Fatia A (modelo) |
| **C — Histórico e relógio** | Histórico de transições de status; criação e atualização de `sla_clocks` por evento | Base do RF13 | D12 |
| **D — Pausas** | Pausa automática por pendência e manual por terceiro | RF14 (Sprint 3 no DLR) | Fatia C |
| **E — Consumo visível** | Consumo e atraso na fila, no detalhe e no dashboard; relatório de SLA e gargalos | RF03, RF13, RF15 (Sprint 4 no DLR) | Fatias C e D |
| **F — Alertas** | Limiares, notificação no sistema, e-mail opcional | RF20 e RF31 (Sprint 5 no DLR) | Fatia E |
| **G — Dados para BI** | Exportação de relógios e pausas | RF32 | Fatia C |

**Definição de pronto sugerida para a Fatia A:** critérios de §12.1 e §12.2 passando; testes automáticos de validação e de auditoria; migrations e seed reproduzíveis; telas com skeleton e toast; contrato documentado no padrão do repositório (OpenAPI a partir do zod, ADR-0026); QA atuando no fluxo (RFN04).

---

## 14. Decisões em aberto

Cada item tem uma recomendação do P.O. para acelerar a refinagem. "Quem decide" é uma sugestão.

| # | Pergunta | Recomendação | Quem decide |
| --- | --- | --- | --- |
| D1 | RF10 é "Política de SLA" (DLR v2.0) ou "Preencher área e gestor" (revisão 2.1)? Qual DLR vale? | Manter RF10 = SLA; renumerar o item de área/gestor na revisão 2.1 | P.O. + Gerente de Projeto |
| D2 | Quais são os prazos reais por etapa e prioridade? Os valores do §5.3 são hipóteses | Validar com o cliente antes de ir para produção; o produto sobe com os valores como seed editável | Cliente / Negócio |
| D3 | O que significa "critérios de priorização manual" no RF10? | Adotar a leitura do §5.6: regra de quando e como substituir a prioridade calculada | P.O. + Negócio |
| D4 | Pausa por terceiro é um status novo ou uma pausa com motivo? | Pausa com motivo, sem status novo (§5.5) | Arquitetura + P.O. |
| D5 | Desenvolvimento entra no SLA? O RF13 cita desenvolvimento; o ADR-0024 cita Homologação | Fora do SLA nesta versão; a política permite mapear depois | Cliente |
| D6 | Mudança de prioridade no meio da etapa: recalcula mantendo consumo? | Sim (RN-SLA-11) | P.O. |
| D7 | Edição de política afeta relógios em curso? | Não; snapshot (RN-SLA-10) | P.O. + Arquitetura |
| D8 | Uma política global ou várias, por categoria? | Várias, uma padrão, associação por categoria opcional (SLA-F11) | P.O. |
| D9 | Escalonamento entra na v2.0? O objetivo do DLR cita, o RF10 não pede | Fora; só alertas. Deixar gancho para evolução | P.O. + Cliente |
| D10 | Reabertura e duplicidade: como entram nas métricas? | Reabertura abre novo ciclo e preserva o anterior; duplicada encerra sem contar no cumprimento | P.O. + Negócio |
| D11 | Chave de permissão: reaproveitar `portal_config:*` ou criar `sla_policy:*`? | Reaproveitar agora (ADR-0025: chave nova exige código) | Arquitetura |
| D12 | Histórico de status: reconstruir pela auditoria ou criar tabela de transições? | Tabela de transições (§9.1) | Arquitetura |
| D13 | Retomada após pendência: o ADR-0021 manda voltar para `em_triagem`, mas `pendente_de_informacoes` também admite mapeamento (`mapping_mode = free`). A pausa deve devolver a **etapa de origem**? | O relógio lembra a etapa de origem; o status de retorno é assunto do fluxo | Arquitetura + P.O. |
| D14 | Mapeamento começa em `aguardando_mapeamento` (inclui agendamento, RF06) ou em `em_mapeamento`? | Em `aguardando_mapeamento`, pois a espera pelo agendamento é tempo da equipe | Cliente |

### Riscos

| Risco | Impacto | Mitigação |
| --- | --- | --- |
| Regras de SLA ainda sem aprovação formal. A assinatura do Representante do Negócio está **pendente** no DLR v2.0, e o ADR-0024 condiciona o SLA à aprovação do P.O./cliente | Retrabalho de matriz e de alertas | Entregar a Fatia A com valores editáveis; aprovar a matriz em sessão com o cliente |
| Falta de histórico de status | Impossível medir etapa com precisão | Resolver D12 antes da Fatia C |
| RF10 previsto na Sprint 1 e a revisão 2.1 reatribui o número | Entrega do item errado | Resolver D1 já |
| Cálculo de horas úteis com fuso e feriados | Erros sutis e disputas de prazo | Função pura + tabela de casos + revisão por QA |
| Custo de recálculo na fila | Lentidão | Consumo materializado (SLA-N04) |
| Priorização só ocorre dentro da triagem | Triagem sem prioridade para escolher alvo | Coluna "Sem prioridade" (§5.3) |

---

## 15. Rastreabilidade

| Origem | Item | Onde aparece aqui |
| --- | --- | --- |
| DLR v2.0 | RF10 | Todo o documento |
| DLR v2.0 | RF13, RF14, RF15 | §3.2, §5.5, §6, §10 |
| DLR v2.0 | RF29 | §5.3 |
| DLR v2.0 | RF03, RF01, RF02, RF20, RF31, RF32 | §3.2, §10 |
| DLR v2.0 | RN04, RN13 | §7, §8.4 |
| DLR v2.0 | RFN01, RFN02, RFN04 a RFN07 | §11, §13 |
| DLR v2.0 | US04, US06, US10 | §14 (D1) |
| Repo | ADR-0024 — prazo desejado não é SLA | §2, §5.2, §7, §10 |
| Repo | ADR-0021 — status têm chave estável | §5.2, §7 |
| Repo | ADR-0016 — prioridade tem uma casa só | §5.3 |
| Repo | ADR-0020 — modelo da trilha de auditoria | §8.4 |
| Repo | ADR-0025 — autorização por capability | §8.3 |
| Repo | ADR-0004 — domínio dono do schema | §9 |
| Repo | `03-Data-Model.md` §13.1, §17.4, §21, §23, §25.6, §25.8 | §5, §8, §9 |

---

## 16. Fontes consultadas

- `DLR_MAAT_V2.pdf` — Documento de Requisitos v2.0 (RF10, RF13 a RF15, RF29, RN04, RN06 a RN08, RN13, §9 cronograma, §12 aprovação).
- `docs/revisao-fase2/DLR_MAAT_Versao_2_1.md` — revisão da Fase 2 (onde RF10 muda de significado).
- `backend-novo/docs/adr/0024-requested-deadline-is-not-sla.md`, `0021`, `0016`, `0020`, `0025`.
- `backend-novo/docs/03-Data-Model.md` — modelo de dados alvo, status, prioridades, pendências, catálogo de permissões e pendência "SLA por etapa e prioridade" (§21).
- `backend-novo/docs/db/05-operations.md` e `db/README.md` — regra de que `overdue` não deriva do prazo desejado.
