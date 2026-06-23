---
section: 25
title: Подпроцесс «Оплата поставщику»
diagram: bpmn
diagram-mode: as-is
diagram-code: 2.5
process-graph: true
profile: strict
columns-nodes: № | Шаг / имя | lane_id | Система
---

## Пулы и участники
| pool_id | Участник | Тип пула | Чёрный ящик |
|---|---|---|---|
| P_co | ГК «Заказчик» | internal | нет |

## Дорожки (роли)
| lane_id | Роль / ответственный | pool_id | Родитель |
|---|---|---|---|
| L_acc | Бухгалтер | P_co |  |
| L_head | Казначей | P_co |  |

## Узлы
| № | node_id | Тип узла | Подтип | Шаг / имя | lane_id | Триггер | Система | Результат | Проблемы | attached_to | called |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | EV_start | start |  | Счёт подтверждён | L_acc | none |  |  |  |  |  |
| 2 | N_plan | task | user | Сформировать платёж | L_acc |  | выполняется в: 1С:ERP / SYS-3 |  |  |  |  |
| 3 | GW_lim | gateway | xor | Сумма свыше лимита? | L_acc |  |  |  |  |  |  |
| 4 | N_appr | task | user | Утвердить платёж | L_head |  | выполняется в: 1С:ERP / SYS-3 |  |  |  |  |
| 5 | N_pay | task | user | Провести оплату | L_acc |  | пишет в: SYS-7 / Платёж | DOC: Платёжное поручение |  |  |  |
| 6 | EV_ok | end |  | Поставщик оплачен | L_acc | none |  |  |  |  |  |

## Потоки
| flow_id | Источник | Цель | Вид | Условие | default | Сообщение |
|---|---|---|---|---|---|---|
| F1 | EV_start | N_plan | seq |  |  |  |
| F2 | N_plan | GW_lim | seq |  |  |  |
| F3 | GW_lim | N_appr | seq | свыше лимита |  |  |
| F4 | GW_lim | N_pay | seq |  | да |  |
| F5 | N_appr | N_pay | seq |  |  |  |
| F6 | N_pay | EV_ok | seq |  |  |  |
