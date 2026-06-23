---
section: 24
title: Подпроцесс «Контроль счёта (3-way-match)»
diagram: bpmn
diagram-mode: as-is
diagram-code: 2.4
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
| L_acc | Бухгалтер | P_co |  |
| L_proc | Закупщик | P_co |  |

## Узлы
| № | node_id | Тип узла | Подтип | Шаг / имя | lane_id | Триггер | Система | Результат | Проблемы | attached_to | called |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | EV_start | start |  | Счёт поступил | L_acc | none |  |  |  |  |  |
| 2 | N_reg | task | user | Зарегистрировать счёт-фактуру | L_acc |  | выполняется в: 1С:ERP / SYS-3 | DOC: Счёт |  |  |  |
| 3 | N_match | task | service | Сверить заказ / поступление / счёт | L_acc |  | выполняется в: 1С:ERP / SYS-3 |  |  |  |  |
| 4 | GW_match | gateway | xor | 3-way-match сошёлся? | L_acc |  |  |  | PRB-14 |  |  |
| 5 | N_fix | task | user | Урегулировать расхождение | L_proc |  | выполняется в: 1С:ERP / SYS-3 |  |  |  |  |
| 6 | EV_ok | end |  | Счёт подтверждён | L_acc | none |  |  |  |  |  |

## Потоки
| flow_id | Источник | Цель | Вид | Условие | default | Сообщение |
|---|---|---|---|---|---|---|
| F1 | EV_start | N_reg | seq |  |  |  |
| F2 | N_reg | N_match | seq |  |  |  |
| F3 | N_match | GW_match | seq |  |  |  |
| F4 | GW_match | EV_ok | seq | сошёлся |  |  |
| F5 | GW_match | N_fix | seq |  | да |  |
| F6 | N_fix | N_match | seq |  |  |  |
