# Política de SLA das Solicitações (RF10)

**Issues:**
[#46 — PRODUTO - Definir política de SLA para RF10 ser implementada](https://github.com/NEO-Kaizen/tirador-pedidos-NEO/issues/46) ·
[#32 — PRODUTO - Refinar regras de SLA das solicitações](https://github.com/NEO-Kaizen/tirador-pedidos-NEO/issues/32)

**Responsável:** Matheus Dellias
**Status:** Concluído
**Arquivo:** `docs/produto/regras-sla.md`

---

## 1. Objetivo

Este documento define a **política de SLA** que será implementada no Tirador de
Pedidos NEO e substitui a versão anterior desta especificação (issue #32).

A principal mudança: a política **não é mais parametrizável**. Ela é uma regra
fixa, escrita no código do backend. Não existe tela de cadastro ou edição de
SLA. Para alterar prazos, faixas ou regras, é preciso abrir um Pull Request e
fazer um novo deploy.

---

## 2. RF10 atualizada

### Antes

> **RF10 — Criar Política de SLA parametrizável.** Administradores configuram
> políticas de SLA.
> **Critério de aceite:** Administrador consegue criar e editar políticas de SLA.

### Depois

### RF10 — Aplicar política de SLA definida em código

- **Descrição:** O sistema deve calcular o SLA de cada etapa da solicitação
  (Triagem e Mapeamento) seguindo a política fixa descrita neste
  documento e exibir na interface interna o tempo restante e a situação do SLA.
  Não há configuração de SLA pela interface. A política faz parte do código e só
  muda por Pull Request e deploy.
- **Ator:** Analista, Gestor e Administrador (somente leitura).
- **Resultado esperado:** A fila e o detalhe da solicitação mostram, para a
  etapa em andamento, o prazo aplicado, o tempo consumido, o tempo restante e o
  indicador visual. O histórico da solicitação permite reconstruir o SLA de
  cada etapa.
- **Fora do escopo:** tela de configuração de SLA, alertas por e-mail,
  notificações automáticas de vencimento e rotinas agendadas (cron).
- **Status:** Confirmado.

#### Critérios de aceite da RF10

- [ ] A política (prazos, horário útil, feriados, status de cada etapa e de
      pausa) existe em um único módulo do backend, sem tabela nem rota de
      configuração.
- [ ] O SLA da Triagem começa na criação da solicitação e usa o prazo fixo da
      seção 5.
- [ ] O SLA do Mapeamento usa o prazo da Prioridade vigente (seção 5).
- [ ] O tempo em `Pendente de informações` não é contabilizado, e o SLA retoma
      de onde parou.
- [ ] Apenas horas úteis são contadas (seção 4), excluindo finais de semana,
      feriados nacionais, Carnaval e Corpus Christi.
- [ ] A troca de Prioridade no meio da etapa aplica o novo teto e preserva o
      tempo já consumido (seção 8).
- [ ] O indicador segue as faixas Verde, Amarelo e Vermelho e exibe `SLA pausado`
      durante a pausa (seção 10).
- [ ] O cálculo é derivado da trilha de auditoria. Não grava estado próprio de
      SLA e não depende de cron (seção 11).
- [ ] Testes unitários cobrem: virada de dia e de fim de semana, feriado, pausa
      e retomada, troca de Prioridade, reentrada na etapa e encerramento.

---

## 3. Por que sair do modelo parametrizável

- **Escopo do MVP:** uma tela de políticas exige CRUD, validação, versionamento
  de políticas e regra para solicitações em andamento quando a política muda.
  É custo alto para um valor que muda raramente.
- **Previsibilidade:** com a política no código, o comportamento é revisado em
  PR, coberto por teste e igual em todos os ambientes.
- **Coerência com o restante do sistema:** o projeto já trata regras de negócio
  estáveis como código. A RN-010, por exemplo, centraliza em constante o que não
  pode depender de configuração.

---

## 4. Unidade de contagem: horas úteis

| Item              | Regra                                                                            |
| ----------------- | -------------------------------------------------------------------------------- |
| Fuso horário      | `America/Sao_Paulo` (o mesmo usado nos relatórios)                               |
| Dias úteis        | Segunda a sexta-feira                                                            |
| Expediente        | 08:00 às 12:00 e 13:00 às 17:00, o que dá **8 horas úteis por dia**              |
| Finais de semana  | Não contam                                                                       |
| Feriados          | Feriados nacionais, Carnaval e Corpus Christi não contam (lista abaixo)          |
| Fora do expediente | Um evento fora do expediente começa a contar no próximo minuto útil              |

**Feriados nacionais considerados:** 01/01 (Confraternização Universal),
Sexta-feira Santa (data móvel, calculada a partir da Páscoa), 21/04
(Tiradentes), 01/05 (Dia do Trabalho), 07/09 (Independência), 12/10 (Nossa
Senhora Aparecida), 02/11 (Finados), 15/11 (Proclamação da República), 20/11
(Consciência Negra) e 25/12 (Natal).

**Pontos facultativos tratados como dia não útil:** segunda e terça-feira de
Carnaval e Corpus Christi. A Quarta-feira de Cinzas conta como dia útil normal.

As datas fixas ficam em constante. As datas móveis (Carnaval, Sexta-feira Santa
e Corpus Christi) são calculadas no código a partir da Páscoa, sem dependência
externa nem manutenção anual. Feriados estaduais e municipais não entram.

### Exemplo

Solicitação criada na **sexta-feira às 16:00**, com SLA de Triagem de 16h úteis:

| Período              | Horas úteis | Acumulado |
| -------------------- | ----------: | --------: |
| Sexta 16:00–17:00    |          1h |        1h |
| Sábado e domingo     |          0h |        1h |
| Segunda 08:00–17:00  |          8h |        9h |
| Terça 08:00–12:00    |          4h |       13h |
| Terça 13:00–16:00    |          3h |       16h |

O SLA **vence na terça-feira às 16:00**.

---

## 5. Matriz de SLA

| Etapa       | Baixa         | Média        | Alta         | Crítica      |
| ----------- | ------------: | -----------: | -----------: | -----------: |
| Triagem     | 16h (2 dias)  | 16h (2 dias) | 16h (2 dias) | 16h (2 dias) |
| Mapeamento  | 80h (10 dias) | 56h (7 dias) | 40h (5 dias) | 24h (3 dias) |

### Por que a Homologação ficou fora do MVP

A Homologação depende principalmente do Solicitante, que testa e valida a
entrega, e vem depois do desenvolvimento, etapa que o portal não acompanha. Um
SLA ali mediria em boa parte o tempo de terceiros, contrariando a regra central
deste documento. No MVP, `Em homologação` (id 15) **não tem SLA**. A etapa pode
voltar à política numa próxima versão, com o prazo dela e uma regra de pausa
própria.

### Por que a Triagem tem prazo único

No backend, a Prioridade da solicitação (`requests.priority_id`) **é nula até a
priorização**, e a priorização acontece durante ou depois da Triagem. Quando a
solicitação entra na Triagem ainda não existe Prioridade, então um prazo de
Triagem por Prioridade não pode ser calculado. Por isso a Triagem tem um prazo
único de 16h úteis.

### Mapeamento sem Prioridade

Se a solicitação entrar no Mapeamento sem Prioridade definida,
usa-se o prazo da faixa **Média**, e a interface sinaliza `Não priorizada`.
Quando a Prioridade for definida, vale a regra da seção 8.

---

## 6. Status de cada etapa

A política se baseia no **id** do Status, nunca no nome, conforme o
[ADR-0002 do backend](https://github.com/NEO-Kaizen/backend/blob/main/docs/adr/0002-motor-de-status-v4.md).

| Id | Status                        | Papel na política                                        |
| -: | ----------------------------- | -------------------------------------------------------- |
|  1 | Solicitação enviada           | **Triagem**: contagem ativa (início do SLA)              |
|  2 | Aguardando triagem            | **Triagem**: contagem ativa                              |
|  3 | Em triagem                    | **Triagem**: contagem ativa                              |
|  4 | Pendente de informações       | **Pausa** da etapa em andamento                          |
|  5 | Aguardando mapeamento         | **Mapeamento**: contagem ativa (início do SLA)           |
|  6 | Mapeamento agendado           | **Mapeamento**: contagem ativa                           |
|  7 | Em mapeamento                 | **Mapeamento**: contagem ativa                           |
|  8 | Em análise de viabilidade     | **Mapeamento**: contagem ativa                           |
|  9 | Elegível                      | Sem SLA (encerra a etapa anterior)                       |
| 10 | Não elegível                  | Terminal: encerra o SLA                                  |
| 11 | Priorizado                    | Sem SLA                                                  |
| 12 | Backlog                       | Sem SLA                                                  |
| 13 | Direcionado para outra área   | Terminal: encerra o SLA                                  |
| 14 | Em desenvolvimento            | Sem SLA                                                  |
| 15 | Em homologação                | Sem SLA no MVP (seção 5)                                 |
| 16 | Concluído                     | Terminal: encerra o SLA                                  |
| 17 | Cancelado                     | Terminal: encerra o SLA                                  |
| 18+ | Status criados pelo Administrador | Sem SLA; se tiver `isTerminal`, encerra o SLA        |

> **Mudança em relação à versão anterior:** a Triagem começava em
> `Aguardando triagem` (id 2). No sistema atual, toda solicitação **nasce em
> `Solicitação enviada` (id 1)** e nenhum fluxo grava o id 2. Por isso o SLA da
> Triagem passa a começar na **criação da solicitação**.

---

## 7. Ciclo de vida da contagem

### 7.1 Início

O SLA de uma etapa começa quando a solicitação entra em qualquer Status daquela
etapa (seção 6). Na Triagem, isso coincide com a criação.

### 7.2 Pausa e retomada

- Ao entrar em `Pendente de informações` (id 4), a etapa em andamento fica
  pausada.
- O tempo consumido até ali é preservado, e o período em pausa não conta.
- Ao sair do id 4 para um Status da mesma etapa, a contagem continua de onde
  parou. **O SLA nunca recomeça do zero após uma pausa.**
- A pausa pertence à etapa que estava aberta antes do id 4 (Triagem ou
  Mapeamento).

Exemplo: SLA de 24h, com 6h consumidas antes da pausa. A solicitação fica
pausada até o Solicitante responder e então retoma com 18h restantes.

### 7.3 Encerramento da etapa

A etapa é encerrada quando a solicitação vai para um Status que não pertence a
ela e não é de pausa. A situação no encerramento é registrada como:

- **Cumprido:** consumo abaixo de 100%;
- **Vencido:** consumo igual ou acima de 100%.

### 7.4 Encerramento definitivo

Ao chegar a um Status terminal (`isTerminal`: hoje os ids 10, 13, 16 e 17),
qualquer etapa aberta é encerrada. A política usa a **flag** `isTerminal`, e não
uma lista de nomes, para cobrir também Status terminais criados pelo
Administrador.

### 7.5 Reentrada na etapa

Se a solicitação voltar a uma etapa já encerrada (por exemplo, do Mapeamento de
volta para `Em triagem`), a contagem **continua acumulando** sobre o tempo já consumido
naquela etapa. O prazo não é renovado. Isso evita que idas e vindas zerem o SLA.

---

## 8. Troca de Prioridade no meio da etapa

- O prazo da etapa passa a ser o **teto da nova Prioridade**.
- O **tempo consumido é preservado**. Tempo restante = novo teto − consumido.
- Se o consumido já passar do novo teto, o SLA fica **vencido** na hora.

Exemplo: Mapeamento em `Média` (56h) com 30h consumidas. A Prioridade sobe para
`Alta` (40h): restam 10h. A Prioridade sobe para `Crítica` (24h): o SLA fica
vencido há 6h.

> Esta regra substitui o "recálculo proporcional" da versão anterior, que era
> ambíguo. Preservar o tempo consumido é previsível, fácil de auditar e
> explicável ao time.

---

## 9. SLA e prazo desejado são conceitos diferentes

O **prazo desejado** é informado pelo Solicitante e alimenta a métrica
`Atrasadas` / `overdue` da fila e do dashboard. Ele **não** é SLA. Os dois
indicadores convivem e não devem ser misturados na interface nem nos
relatórios.

---

## 10. Indicadores visuais e contador

| Situação  | Consumo da etapa | Exibição                            |
| --------- | ---------------: | ----------------------------------- |
| Verde     |       0% a 69%   | `SLA: 18h restantes`                |
| Amarelo   |      70% a 99%   | `SLA: 3h restantes`                 |
| Vermelho  |    100% ou mais  | `SLA vencido há 5h`                 |
| Pausado   |                — | `SLA pausado — aguardando informações` |
| Sem SLA   |                — | Nada é exibido                      |

- O contador mostra o tempo da **etapa em andamento**, em horas úteis.
- O SLA aparece **somente na área interna** (fila e detalhe da solicitação). Ele
  não é exibido ao Solicitante no MVP.

---

## 11. Diretrizes de implementação

Esta seção orienta o time técnico. A forma do contrato HTTP fica a cargo da
OpenAPI do backend.

1. **Módulo único de política.** Um módulo do backend (sugestão:
   `src/shared/sla/slaPolicy.ts`) concentra a matriz, o expediente, os feriados
   e os ids de cada etapa. Ele não tem tabela, rota ou tela.
2. **Cálculo derivado da auditoria.** O SLA é calculado na leitura a partir da
   trilha de auditoria (`request.status_change`, conclusões de triagem e
   mapeamento, bypass do Administrador e avaliações de priorização). Esses
   eventos já são gravados em `audit_history`, que é append-only. Não é preciso
   tabela de SLA nem cron.
3. **Snapshot com `calculatedAt`.** Segue o mesmo padrão do tempo por Status
   (RF13, `GET /audit-logs/{protocol}/status-times`). O backend devolve o
   snapshot calculado e a interface não faz o contador "correr" por conta
   própria.
4. **Regra por id e flag.** Nenhuma regra depende do nome do Status.
5. **Alteração da política:** Pull Request, testes e deploy. Se a mudança
   afetar solicitações em andamento, registre a decisão em `docs/decisoes/`.

### Ponto de atenção: ADR-0002

O ADR-0002 só garante como imutáveis os Status core (`1, 3, 4, 6, 7, 16, 17`).
Esta política também usa os ids **não-core 2, 5 e 8**, que o Administrador
pode renomear ou desativar. Renomear não quebra a política, porque a regra é por
id. Mas desativar o id 5, por exemplo, deixaria o Mapeamento sem ponto de
entrada.

**Decisão:** abrir uma issue no backend para **tornar core os ids 2, 5 e 8**,
registrada em um novo ADR.

---

## 12. Histórico

Como o SLA é derivado da auditoria, o histórico da solicitação permite
reconstruir, por etapa:

- início da contagem;
- pausas e retomadas;
- trocas de Prioridade e o prazo resultante;
- encerramento, com a situação final (Cumprido ou Vencido).

---

## 13. Decisões

As decisões abaixo estão concluídas e valem para a implementação da RF10. Todas
são constantes no código e podem ser revistas por Pull Request.

| Ponto                         | Decisão                                      | Motivo                                                                                   |
| ----------------------------- | -------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Expediente                    | 08:00–12:00 e 13:00–17:00 (8h/dia)           | Horário comercial padrão, coerente com o prazo em dias da matriz                         |
| Feriados                      | Nacionais + Carnaval (seg/ter) + Corpus Christi | Na prática ninguém trabalha nesses dias; contá-los penalizaria a equipe                 |
| Prazo da Triagem              | 16h úteis, igual para todas as Prioridades   | Ainda não existe Prioridade na Triagem; 2 dias é suficiente para avaliar e priorizar     |
| Matriz do Mapeamento          | 80h / 56h / 40h / 24h                        | Inclui agendar a reunião com as áreas; 3 dias é o mínimo realista para Crítica           |
| Homologação                   | Fora do SLA no MVP                           | Depende do Solicitante e vem depois do desenvolvimento, que o portal não acompanha       |
| Sem Prioridade no Mapeamento  | Usa a faixa Média, sinalizada `Não priorizada` | Não premia quem deixa de priorizar nem pune com o prazo mais curto                      |
| Reentrada na etapa            | Acumula, não renova o prazo                  | Idas e vindas não podem zerar o SLA                                                      |
| Troca de Prioridade           | Novo teto, consumo preservado                | Previsível e fácil de explicar                                                           |
| Visibilidade ao Solicitante   | Não exibido no MVP                           | Evita criar uma promessa externa antes de medir o desempenho real da equipe              |
| Status usados pela política   | Tornar core os ids 2, 5 e 8                  | Garante que o Administrador não desative um Status do qual a política depende            |
| Revisão da política           | Depois de 1 a 2 sprints de uso               | Ajustar os prazos com dados reais de tempo por Status (RF13)                             |

---

## 14. Documentos relacionados

- `docs/produto/diretrizes-itil-neo.md`, seção 5 (Gestão de Nível de Serviço):
  deve ser alinhada a este documento quanto ao início da Triagem (id 1), ao
  prazo único da Triagem, à Homologação fora do MVP, aos feriados, à regra de
  troca de Prioridade e ao fato de a política não ser parametrizável.
- Backend: `docs/rules/requests-lifecycle.md`, `docs/rules/reports.md` e
  `docs/adr/0002-motor-de-status-v4.md`.
- Frontend: `src/lib/types/status-time.ts` (RF13), que hoje registra que nenhum
  campo representa SLA (RF10).

---

## 15. Regra central

> **Quando o andamento da solicitação depender do Solicitante, o SLA é pausado,
> para que o tempo de espera não penalize a equipe interna. A política é única,
> está no código e só muda por Pull Request.**
