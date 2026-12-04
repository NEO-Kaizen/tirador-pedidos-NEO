# Política de SLA do MAAT

| Campo | Informação |
|---|---|
| **Autor(a)** | Sabrina Souza |
| **Data de criação** | 04/12/2026 |
| **Última atualização** | 04/12/2026 |
| **Versão** | 1.0 |

> **Natureza deste documento:** política de negócio para orientar o comportamento esperado do sistema.

## 1. Objetivo e abrangência

Esta política define como o MAAT mede prazos de atendimento, aplica prioridades, registra pausas, informa vencimentos e preserva o histórico de cada solicitação.

Ela orienta Produto, desenvolvimento, QA, dados e demais squads responsáveis por fila, triagem, mapeamento, desenvolvimento, homologação, permissões, notificações, previsão de conclusão, auditoria e relatórios.

Há uma única política global aplicável às solicitações. A solicitação recebe a versão vigente no momento de sua criação; uma reabertura usa a política vigente na data da reabertura.

## 2. Conceitos e estado atual

| Termo | Significado |
| --- | --- |
| **Idade da solicitação** | Tempo total desde a criação. Inclui expediente, período fora do expediente e permanência em Backlog. |
| **Tempo por Status** | Tempo registrado em cada Status a partir das movimentações. É uma métrica de fluxo e não equivale ao consumo de SLA. |
| **Meta de etapa** | Limite de tempo útil para concluir uma etapa, conforme a prioridade e a matriz desta política; em Desenvolvimento, é um prazo manual. |
| **Tempo consumido de SLA** | Tempo transcorrido dentro do calendário oficial enquanto o relógio da etapa está ativo. |
| **Tempo pausado** | Período em que uma dependência registrada suspende o consumo do SLA. A idade continua aumentando. |
| **Primeira ação interna** | Primeiro atendimento substantivo da equipe após a abertura. |
| **Prazo desejado** | Data informada pelo solicitante. É independente das metas de SLA. |
| **Backlog** | Solicitação já analisada e considerada elegível para execução, mas aguardando capacidade, planejamento ou alocação. |
| **Ciclo de etapa** | Uma execução de uma etapa para uma solicitação. Um retorno a uma etapa anterior abre novo ciclo; os anteriores permanecem no histórico. |

## 3. Funcionamento geral

1. A confirmação de recebimento ocorre quando a solicitação é criada.
2. O prazo de primeira ação interna começa na criação e vence após quatro horas úteis.
3. O relógio de Triagem também começa na criação. A solicitação ainda não tem prioridade.
4. Após a análise e o cálculo do score, a prioridade é aplicada retroativamente ao ciclo de Triagem, considerando todo o tempo já consumido.
5. Mapeamento e Homologação usam a prioridade vigente quando cada etapa começa; uma mudança de prioridade durante uma etapa também recalcula seu prazo retroativamente.
6. Desenvolvimento recebe um prazo máximo manual, definido após o Mapeamento e antes de iniciar ou permanecer na etapa.
7. Uma pausa válida exclui seu período do consumo e preserva o tempo acumulado.
8. Backlog não consome SLA. Sua duração é registrada separadamente e considerada na previsão de conclusão.
9. Cada conclusão, devolução, pausa, retomada, alteração de prioridade, prazo manual, cancelamento e reabertura deve ser rastreável.

## 4. Calendário oficial

O MAAT deverá possuir um calendário global e parametrizável, utilizado como referência para o cálculo de todos os SLAs.

| Parâmetro | Regra padrão |
| --- | --- |
| Dias úteis | Segunda a sexta-feira |
| Expediente | 09h–12h e 13h–18h |
| Intervalo | 12h–13h não contabilizado |
| Jornada | 8 horas úteis por dia |
| Fuso | `America/Sao_Paulo` |
| Feriados | Feriados nacionais, estaduais e municipais devem ser cadastrados manualmente no calendário; os dias cadastrados não consomem SLA. |
| Pontos facultativos | Contam como dias úteis, exceto quando cadastrados como feriados. |

> O cálculo considera somente os minutos dentro do expediente e dos dias úteis. Noites, fins de semana, intervalo do almoço e feriados cadastrados não consomem prazo.
Se a solicitação ou a retomada ocorrer fora do expediente, o consumo recomeça no próximo período útil. A idade da solicitação continua sendo contada desde sua criação.

### 4.1. Parametrização e gerenciamento do calendário

O calendário deverá permitir que usuários autorizados configurem:

- Dias considerados úteis na semana.
- Horários de início e encerramento do expediente.
- Intervalos não contabilizados, como almoço.
- Feriados nacionais, estaduais e municipais.
- Exceções de expediente, como dias com horário diferenciado.
- Fuso horário utilizado no cálculo.

**Regras de gerenciamento:**

1. O calendário será global e compartilhado pelas solicitações do MAAT.
2. Somente usuários com permissão específica poderão consultar e alterar suas configurações administrativas.
3. Toda alteração deverá registrar o usuário responsável, a data e o horário da alteração e os valores anteriores e novos.
4. Alterações no calendário deverão possuir uma data de início de vigência.
5. Alterações com vigência futura deverão afetar também as solicitações que já estiverem em andamento, sem apagar o tempo anteriormente consumido.
6. Alterações no calendário não deverão reiniciar os ciclos de SLA nem modificar os prazos definidos na política.
7. O sistema deverá preservar o histórico das configurações anteriores do calendário.

Os valores apresentados na tabela representam a configuração inicial padrão. Eles poderão ser alterados por usuários autorizados, respeitando as regras de vigência e auditoria.

## 5. Prazos por etapa e prioridade

Todos os prazos abaixo são contados em horas úteis do calendário oficial. Os prazos de Desenvolvimento são definidos individualmente para cada solicitação.

| Etapa | Crítica | Alta | Média | Baixa | Marco medido |
| --- | ---: | ---: | ---: | ---: | --- |
| Primeira ação interna | 4 h | 4 h | 4 h | 4 h | Criação até a primeira ação substantiva da equipe. |
| Triagem | 8 h | 16 h | 24 h | 40 h | Criação/entrada na Triagem até a análise e classificação concluídas. |
| Mapeamento | 24 h | 40 h | 56 h | 80 h | Entrada em Mapeamento até sua conclusão/resultado. |
| Desenvolvimento | Definido manualmente | Definido manualmente | Definido manualmente | Definido manualmente | Prazo máximo de conclusão definido para a solicitação após o Mapeamento. |
| Homologação | 8 h | 16 h | 24 h | 40 h | Entrada em Homologação até aprovação ou devolução formal. |

### Primeira ação interna

O relógio começa na criação e é independente da prioridade. A confirmação automática de recebimento não o encerra. A ação que satisfaz esse marco deve ser registrada no MAAT.

### Triagem e classificação inicial

A solicitação começa **sem prioridade**. Não se aplica prioridade provisória. O relógio de Triagem começa na criação/entrada na etapa e acumula tempo desde esse instante.

Quando o score definir a prioridade:

- aplica-se o prazo dessa prioridade retroativamente, desde o início da Triagem;
- o relógio não reinicia;
- se o tempo consumido já for maior que o prazo, registra-se a etapa como vencida;
- preservam-se os horários de início, cálculo do score, prioridade atribuída e vencimento, quando houver.

Exemplo normativo: após 10 horas úteis em Triagem, o score classifica a solicitação como Crítica. O limite é 8 horas; o ciclo fica vencido em 2 horas.

### Mapeamento

O prazo começa quando a solicitação entra em Mapeamento e usa a prioridade vigente. O registro/agendamento é manual no fluxo atual; o SLA não pressupõe integração automática com agendas.

### Desenvolvimento

Após o Mapeamento, o responsável pela solicitação define um prazo máximo para concluir o Desenvolvimento. Esse prazo pode ser informado como data/hora final ou como prazo máximo previsto, conforme a forma de entrada que Produto aprovar.

O prazo:

- é obrigatório para iniciar ou manter a solicitação em Desenvolvimento;
- é definido pelo responsável pela solicitação;
- exige justificativa;
- registra autor e data/hora da definição;
- exige justificativa em cada alteração posterior;
- mantém valores anteriores, novos valores, autores e datas no histórico;
- não apaga tempo consumido nem registros anteriores de vencimento.

Não há matriz fixa para Desenvolvimento. O prazo e os critérios usados para defini-lo continuam sujeitos aos parâmetros de validação da seção 16.

### Homologação

O relógio começa ao entrar em Homologação, com o prazo da prioridade vigente. A aprovação encerra o ciclo. Uma devolução formal para correção encerra aquele ciclo e inicia um ciclo de Desenvolvimento; após a correção e o reenvio, começa um novo ciclo de Homologação com a meta da matriz.

Cada ciclo de Homologação é armazenado individualmente, incluindo tempo consumido e resultado (aprovado ou devolvido). A classificação do ciclo devolvido como cumprido ou violado deve seguir a meta e o tempo transcorrido; nenhuma aprovação é presumida pelo simples fato de a etapa ter terminado.

## 6. Prioridade e recálculo

### Mecanismo existente

O backend já calcula a prioridade a partir de dez critérios pontuados de 1 a 5, com pesos configuráveis. A pontuação é uma média ponderada normalizada para 10 a 50; a classificação utiliza as faixas cadastradas. A documentação de Produto registra como referência Baixa (10–20), Média (20,1–30), Alta (30,1–40) e Crítica (40,1–50). O SLA consome a prioridade calculada pelo mecanismo existente e não cria uma calculadora paralela.

### Alteração manual

A alteração manual de prioridade é permitida com justificativa obrigatória. Aplica-se retroativamente ao ciclo de etapa em andamento, considerando todo o tempo já consumido.

O registro da alteração inclui:

- prioridade anterior e nova;
- justificativa;
- usuário responsável;
- data e horário;
- prazo recalculado e situação resultante.

O histórico do cálculo anterior permanece disponível. Se o tempo já consumido exceder o novo limite, a etapa passa a vencida; uma alteração não reinicia o relógio nem apaga um vencimento anterior. A regra vale para correção de classificação e mudança de contexto.

Exemplo: uma etapa está em prioridade Média, com limite de 24 horas, e consumiu 10 horas. A prioridade muda para Crítica, cujo limite é 8 horas. O ciclo passa a vencido em 2 horas; o consumo continua sendo 10 horas.

## 7. Ciclo, retornos e encerramentos

| Evento | Comportamento do SLA |
| --- | --- |
| Solicitação criada | Inicia a primeira ação interna e a Triagem. O prazo de primeira ação é 4 h; a meta de Triagem será aplicada quando a prioridade for calculada, retroativamente. |
| Score calculado | Atribui prioridade e aplica o limite de Triagem correspondente sobre o tempo já consumido. |
| Mudança de etapa | Encerra o ciclo da etapa anterior e inicia o ciclo da etapa seguinte com a meta aplicável. |
| Entrada em Desenvolvimento | Exige prazo máximo manual e justificativa antes de iniciar ou continuar a etapa. |
| Aprovação em Homologação | Encerra o ciclo de Homologação. |
| Devolução em Homologação | Encerra o ciclo atual como devolvido e inicia novo ciclo de Desenvolvimento; após correção, novo ciclo de Homologação. |
| Entrada em Backlog | Não consome SLA; registra separadamente a duração em Backlog. |
| Saída de Backlog | Inicia o SLA da etapa seguinte aplicável; o tempo anterior em Backlog não é descontado do novo prazo. |
| Etapa não aplicável | Exclui-se da avaliação: não conta como cumprida nem violada. |
| Retorno a uma etapa anterior | Inicia novo ciclo para essa etapa. Os ciclos anteriores permanecem no histórico. |
| Cancelamento pelo solicitante | Encerra a solicitação sem classificá-la como cumprida ou violada. |
| Cancelamento interno | Exige justificativa obrigatória e auditoria. O encerramento não deve apagar consumo ou vencimentos anteriores. |
| Reabertura | Inicia novo ciclo de SLA usando a política vigente no momento da reabertura. Os ciclos anteriores permanecem disponíveis. |
| Conclusão | Encerra o ciclo ativo e preserva consumo, meta, prioridade, pausas e resultado. |

## 8. Backlog

Backlog é o conjunto de solicitações que:

1. já passou pela análise necessária;
2. foi considerado elegível para execução; e
3. aguarda capacidade, planejamento ou alocação.

Uma solicitação recém-enviada não é automaticamente Backlog.

- Solicitações em Backlog não consomem SLA.
- O tempo em Backlog é registrado separadamente e aparece em relatórios e indicadores operacionais.
- Ao sair do Backlog, inicia-se normalmente o SLA da etapa seguinte.
- O tempo de permanência em Backlog deve ser considerado na data estimada de conclusão apresentada ao solicitante.
- O tempo em Backlog não altera o consumo de etapas já concluídas.
- A suspensão por Backlog não deverá ser confundida com as pausas por dependência do solicitante ou de terceiros.

## 9. Pausas e retomadas

Somente estes dois motivos podem pausar SLA:

1. Aguardando informações ou retorno do solicitante.
2. Aguardando retorno de terceiro ou fornecedor.

A pausa só é válida quando registrada no MAAT, com justificativa. Ela suspende o consumo, não a idade da solicitação.

### Autorização

Podem pausar:

- o responsável pela solicitação; ou
- outro usuário que tenha a permissão específica para pausar SLA.

O identificador final dessa permissão deve ser validado na matriz RBAC. A autorização do responsável pela solicitação deve ser preservada mesmo sem conceder permissão geral de gestão da política.

### Dados obrigatórios da pausa

Cada pausa deve guardar:

- motivo e justificativa;
- descrição da informação ou dependência pendente;
- usuário que iniciou a pausa;
- data e hora de início;
- data e hora de encerramento/retomada;
- fornecedor e protocolo externo, quando aplicável.

### Retomada

O SLA retoma quando a resposta ou dependência for registrada como recebida no MAAT. Se a resposta chegar por telefone, e-mail ou canal externo não integrado, o usuário responsável deve registrar esse recebimento para retomar o relógio. O intervalo pausado não é contabilizado e o consumo anterior é preservado.

## 10. Alertas e notificações

Os alertas relacionados ao consumo do SLA são direcionados aos responsáveis internos pela solicitação, e não ao solicitante.

| Consumo do SLA | Comportamento |
| --- | --- |
| 70% | Indicador visual de atenção. |
| 90% | Uma notificação ao responsável por ciclo de SLA. |
| 100% | Alerta de vencimento ao responsável e aos Administradores; indicador visual persistente enquanto vencido. |

O solicitante não recebe notificações sobre o percentual de consumo, aproximação do vencimento ou violação do SLA. Para ele, a informação disponibilizada é a estimativa de conclusão da solicitação, conforme as regras da seção 11.

Regras adicionais:

- O alerta de 90% é emitido uma única vez por ciclo de SLA.
- O alerta de 100% identifica a situação de vencimento.
- Não há escalonamento automático baseado no tempo de atraso.
- Um usuário autorizado pode escalonar manualmente; nesse caso, os Administradores são notificados.
- O sistema deve evitar notificações duplicadas decorrentes de leituras, atualização de tela ou recálculo do mesmo ciclo.
- Durante uma pausa, o consumo não avança. A forma de exibição conjunta de “pausado” e “já vencido” precisa de validação de Produto.

Observação sobre recálculos retroativos:
> Quando uma alteração de prioridade ou um recálculo retroativo fizer com que o consumo do SLA alcance ou ultrapasse 100%, o sistema deverá identificar imediatamente a violação e disparar o alerta correspondente, mesmo que o percentual tenha sido atingido antes do recálculo. O mecanismo deverá evitar notificações duplicadas para o mesmo ciclo.

## 11. Previsão de conclusão para o solicitante

O solicitante visualiza uma **data estimada de conclusão**, não os indicadores internos do SLA.

A estimativa de conclusão é individual por solicitação. Cada solicitação possui sua própria previsão de conclusão, calculada de acordo com seu andamento e as condições específicas do fluxo.

A política de SLA estabelece os critérios globais utilizados nesse cálculo, como calendário de dias úteis, prazos das etapas, regras de contabilização e condições de pausa.

O cálculo da estimativa deve considerar, conforme aplicável:
- A etapa atual da solicitação e as etapas ainda pendentes;
- O tempo de permanência nas etapas;
- Os períodos de pausa, que não representam consumo de SLA;
- O tempo de permanência em Backlog;
- O prazo definido manualmente para a etapa de Desenvolvimento, quando aplicável.

A estimativa deve ser atualizada quando ocorrerem mudanças no fluxo que impactem a previsão de conclusão.

**Importante:** a estimativa representa uma previsão de conclusão, não uma garantia de entrega. A fórmula exata de cálculo e o tratamento de situações sem prazo de Desenvolvimento definido ou sem previsão de saída do Backlog permanecem sujeitos à validação com o Produto.

Não exibir ao solicitante:

- percentual de consumo;
- metas internas por etapa;
- situação interna de atenção ou vencimento;
- prioridade e informações internas protegidas.

Perfis internos continuam tendo acesso aos indicadores de SLA segundo suas permissões.

## 12. Política global, versões e alterações

| Item | Regra |
| --- | --- |
| Escopo | Uma única política global para as solicitações do sistema. |
| Administração | Criar, editar e ativar versões exige permissão específica de gerenciamento. `sla:manage` é um identificador de referência, sujeito à confirmação no RBAC. |
| Aplicação a novas solicitações | A versão vigente na criação é atribuída à solicitação. |
| Alteração da política | Novas versões só passam a valer para solicitações criadas após sua ativação. |
| Solicitações existentes | Continuam usando a versão vigente quando foram criadas. A alteração não recalcula silenciosamente seu histórico nem muda seus alvos. |
| Reabertura | Usa a política vigente no momento da reabertura, em novo ciclo. |
| Histórico de versões | Preservar conteúdo, alterações, responsável e data/hora de ativação de cada versão. |

## 13. Visibilidade, permissões e auditoria

### Visibilidade

| Perfil | Visibilidade proposta |
| --- | --- |
| Administrador | Indicadores de SLA de todas as solicitações. |
| Visualizador | Indicadores de todas as solicitações quando possuir a permissão correspondente. |
| Analista | Indicadores somente das solicitações sob sua responsabilidade. |
| Solicitante | Data estimada de conclusão; sem indicadores internos de SLA. |

### Registro de auditoria

O histórico deve permitir identificar quem fez cada ação, quando ocorreu e, quando aplicável, os valores anteriores e novos. Registrar, no mínimo:

- início e encerramento de cada ciclo e tempo consumido;
- início e fim de cada pausa, motivo, justificativa e referência da dependência;
- score e prioridade atribuída;
- alterações manuais de prioridade, com autor e justificativa;
- prazo de Desenvolvimento, alterações e responsáveis;
- mudanças de etapa, devoluções e ciclos sucessivos de Homologação;
- entrada e saída de Backlog;
- cancelamentos, conclusões e reaberturas;
- alertas e notificações de SLA emitidos e escalonamentos manuais;
- versões da política e suas ativações.

## 14. Exemplos de funcionamento

> Datas, horários e nomes abaixo são hipotéticos e ilustram as regras; não alteram a política.

### 14.1 Triagem vencida antes da classificação

Uma solicitação começa Triagem sem prioridade e acumula 10 horas úteis. O score classifica a solicitação como Crítica. O limite correspondente é 8 horas; o ciclo é registrado como vencido em 2 horas. O relógio não reinicia e o histórico preserva início, score, prioridade e vencimento.

### 14.2 Mudança manual de prioridade

Uma etapa em prioridade Média tem limite de 24 horas e já consumiu 10. O responsável autorizado altera a prioridade para Crítica e informa a justificativa. O novo limite é 8 horas; o ciclo passa a vencido em 2 horas. A prioridade anterior, nova, usuário, data/hora e justificativa permanecem consultáveis.

### 14.3 Solicitação em Backlog

Uma solicitação elegível é colocada em Backlog enquanto aguarda capacidade. Ela permanece ali por cinco dias úteis. Esses cinco dias não consomem SLA, mas aparecem como duração de Backlog e entram na previsão de conclusão. Ao ser retirada do Backlog, começa o SLA da próxima etapa; o prazo dessa etapa não é reduzido pelos dias anteriores.

### 14.4 Espera por fornecedor

Um Mapeamento de prioridade Alta tem meta de 40 horas úteis. Após consumir 10 horas, o responsável registra fornecedor, motivo, justificativa e protocolo externo, e inicia a pausa. O fornecedor responde após dois dias úteis; a resposta é registrada no MAAT e a contagem retoma com 30 horas restantes. Os dois dias ficam no histórico como pausa, não como consumo.

### 14.5 Homologação devolvida para correção

Uma solicitação de prioridade Alta entra em Homologação, cujo limite é 16 horas. A equipe devolve a solução formalmente antes da aprovação. O ciclo de Homologação é encerrado como devolvido, com o tempo consumido registrado; começa um novo ciclo de Desenvolvimento com prazo máximo definido manualmente e justificado. Após a correção, começa novo ciclo de Homologação com a meta de 16 horas. Cada ciclo permanece individual no histórico.

### 14.6 Reabertura

Uma solicitação encerrada é reaberta depois que uma nova versão da política foi ativada. Os ciclos anteriores permanecem associados à versão que os originou. O novo ciclo de SLA usa a versão ativa no momento da reabertura.

### 14.7 Prazo de Desenvolvimento alterado

Depois do Mapeamento, o responsável registra um prazo máximo de conclusão para Desenvolvimento e justifica a definição. Se precisar alterá-lo, registra nova justificativa. O prazo novo passa a orientar a etapa, mas o sistema mantém a data anterior, o autor, o momento, o consumo já realizado e qualquer vencimento registrado sob o prazo anterior.

## 15. Relação com os requisitos funcionais

Os identificadores e títulos abaixo seguem os requisitos informados nesta demanda.

| Requisito | Como usa a política | Resultado esperado |
| --- | --- | --- |
| **RF01 — Mostrar solicitações paradas ou atrasadas** | Consome idade, última movimentação, prazo desejado, tempo em Backlog e situação do SLA. | Distingue solicitação sem movimentação, prazo desejado vencido e SLA vencido; apresenta ordem de entrada e itens de atenção. |
| **RF03 — Indicadores do dashboard** | Consome os mesmos ciclos, metas, prioridade, pausas e resultados da fila. | Apresenta desempenho operacional e distribuição das demandas. |
| **RF06 — Agendamento de reuniões de mapeamento** | Considera a data registrada e sua relação com a etapa de Mapeamento; o registro continua manual. | A agenda não cria um calendário integrado. A política não altera as regras de registro da reunião. |
| **RF10 — Criar Política de SLA parametrizável** | Gerencia a política global, versões, calendário e regras de aplicação. | Usuários com permissão podem criar, editar e ativar versões; alterações passam a valer para novas solicitações. |
| **RF13 — Mostrar o tempo gasto em cada Status** | Usa as transições e os intervalos de tempo por Status, separados dos ciclos de SLA. | Mostra tempo de entrada/saída e distingue espera; não substitui consumo de SLA. |
| **RF14 — Pausar SLA quando aguardar terceiro ou fornecedor** | Usa motivo, justificativa, dependência, autor, início e retomada da pausa. | Exclui o tempo pausado do consumo, preserva o saldo e mantém auditoria. |
| **RF15 — Relatório de SLA e gargalos** | Usa tempos consumidos, metas, prioridades, pausas, Backlog, ciclos e resultados. | Mostra tempo por etapa, atrasos e pontos de acúmulo; mantém Backlog separado do SLA. |
| **RF20 — Notificações relacionadas a eventos e mudanças de situação** | Usa os limiares de 90% e 100%, alertas emitidos e escalonamentos manuais. | Notifica internamente na plataforma. |
| **RF22 — Modelo de cargos e permissões parametrizáveis** | Controla gestão da política, leitura dos indicadores e autorização para pausar. | Respeita perfil e custódia; Administrador, Visualizador, Analista e Solicitante veem apenas o escopo definido nesta política. |
| **RF29 — Rever fluxo de triagem e mapeamento conforme SLA** | Consome a análise, score, prioridade e entrada em Mapeamento. | O cálculo de prioridade ocorre antes do agendamento/liberação de Mapeamento; a meta de Triagem é aplicada retroativamente após o score. |

Todos esses módulos devem consumir os mesmos dados e regras de cálculo. A fila, o dashboard, as notificações e os relatórios não podem divergir na interpretação de prazo, pausa, prioridade ou vencimento.

## 16. Comportamentos definidos e pendências


### Definido por esta política

- Calendário oficial, feriados cadastrados manualmente e pontos facultativos tratados como dias úteis por padrão.
- Metas da primeira ação, Triagem, Mapeamento e Homologação, com aplicação retroativa da prioridade quando o score é calculado.
- Alteração manual de prioridade com justificativa obrigatória e recálculo retroativo do ciclo em andamento.
- Prazo de Desenvolvimento definido manualmente, com justificativa e histórico.
- Backlog sem consumo de SLA, mas com tempo separado e incluído na previsão de conclusão.
- Dois motivos de pausa, condições de registro/retomada e dados obrigatórios.
- Alertas em 70%, 90% e 100%, canais, audiência e ausência de escalonamento automático.
- Política global, versionamento, aplicação a novas solicitações e uso da versão vigente em reaberturas.
- Cancelamento, etapas não aplicáveis, retornos e ciclos de Homologação.

## 17. Orientações para os squads

1. Trate os parâmetros desta política como regras de negócio definidas para orientar a especificação e a implementação; não presuma que já existam no backend.
2. Não misture tempo por Status, idade, prazo desejado, tempo em Backlog e consumo de SLA.
3. Reutilize a prioridade calculada pelo mecanismo existente; não crie classificação paralela.
4. Aplique retroativamente a prioridade ao ciclo de Triagem e a mudanças de prioridade no ciclo em andamento.
5. Registre pausas somente pelos motivos e com os dados definidos; resposta externa só retoma o SLA depois de registrada no MAAT.
6. Preserve versões, prazos, justificativas, ciclos e vencimentos anteriores.
7. Use a mesma interpretação em filas, dashboards, notificações, estimativas e relatórios.

## 18. Referências consultadas

**Produto**

- [`regras-sla.md`](./regras-sla.md) — propostas anteriores de matriz, horas úteis, pausa e alertas.
- [`diretrizes-itil-neo.md`](./diretrizes-itil-neo.md) — fluxo de atendimento, prioridade, matriz e feriados nacionais.
- [`business-logic.md`](./business-logic.md) — cálculo do score, faixas, transição e auditoria.
- [`fluxos/triagem-e-priorizacao.md`](./fluxos/triagem-e-priorizacao.md) — sequência de análise, score e elegibilidade.
- [`fluxos/registro-de-mapeamento.md`](./fluxos/registro-de-mapeamento.md) — agenda e registro manual do Mapeamento.
- Planejamento local de sprints: `docs/sprints/README.md` (arquivo vazio nesta cópia).

**Backend**

- `docs/rules/requests-lifecycle.md` — ciclo de solicitação e transições.
- `docs/rules/status-time.md` — cálculo atual de tempo por Status.
- `docs/rules/triage.md` e `docs/rules/reports.md` — triagem, prioridade e métricas existentes.
- `docs/rules/pending-items.md` — fluxo atual de pendências.
- `docs/rules/audit-trail.md` — auditoria.
- `docs/rules/notifications.md` — eventos e notificações atuais.
- `docs/rbac.md` — perfis, permissões e custódia.

**Referência legada**

- [PR #53 — Política de SLA Parametrizável](https://github.com/NEO-Kaizen/tirador-pedidos-NEO/pull/53/changes), consultado apenas como referência. As regras deste documento seguem as decisões desta atualização, não parâmetros conflitantes do legado.
