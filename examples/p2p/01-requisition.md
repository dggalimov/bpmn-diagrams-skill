---
section: 21
title: Подпроцесс «Заявка на закупку»
diagram: bpmn
diagram-mode: as-is
diagram-code: 2.1
process-graph: true
profile: strict
columns-nodes: № | Шаг / имя | lane_id | Система | Проблемы
---

## Пулы и участники
| pool_id | Участник | Тип пула | Чёрный ящик |
|---|---|---|---|
| P_co | ГК «Заказчик» | internal | нет |

## Дорожки (роли)
| lane_id | Роль / ответственный | pool_id | Родитель |
|---|---|---|---|
| L_init | Инициатор заявки | P_co |  |
| L_head | Руководитель ЦФО | P_co |  |

## Узлы
| № | node_id | Тип узла | Подтип | Шаг / имя | lane_id | Триггер | Система | Результат | Проблемы | attached_to | called |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | EV_start | start |  | Возникла потребность | L_init | none |  |  |  |  |  |
| 2 | N_create | task | user | Создать заявку на закупку | L_init |  | выполняется в: 1С:ERP / SYS-3 | DOC: Заявка (Создание) |  |  |  |
| 3 | N_check | task | user | Проверить наличие бюджета | L_head |  | выполняется в: 1С:ERP / SYS-3 |  |  |  |  |
| 4 | GW_bud | gateway | xor | В рамках бюджета? | L_head |  |  |  | PRB-12 |  |  |
| 5 | N_appr | task | user | Утвердить заявку | L_head |  | выполняется в: 1С:ERP / SYS-3 | DOC: Заявка (Утверждена) |  |  |  |
| 6 | EV_ok | end |  | Заявка одобрена | L_head | none |  |  |  |  |  |
| 7 | EV_rej | end |  | Заявка отклонена | L_head | none |  |  |  |  |  |

## Потоки
| flow_id | Источник | Цель | Вид | Условие | default | Сообщение |
|---|---|---|---|---|---|---|
| F1 | EV_start | N_create | seq |  |  |  |
| F2 | N_create | N_check | seq |  |  |  |
| F3 | N_check | GW_bud | seq |  |  |  |
| F4 | GW_bud | N_appr | seq | в рамках бюджета |  |  |
| F5 | GW_bud | EV_rej | seq |  | да |  |
| F6 | N_appr | EV_ok | seq |  |  |  |
