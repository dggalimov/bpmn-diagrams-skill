---
section: 23
title: Подпроцесс «Приёмка ТМЦ»
diagram: bpmn
diagram-mode: as-is
diagram-code: 2.3
process-graph: true
profile: strict
columns-nodes: № | Шаг / имя | lane_id | Система | Проблемы
---

## Пулы и участники
| pool_id | Участник | Тип пула | Чёрный ящик |
|---|---|---|---|
| P_co | ГК «Заказчик» | internal | нет |
| P_supp | Поставщик | external | да |

## Дорожки (роли)
| lane_id | Роль / ответственный | pool_id | Родитель |
|---|---|---|---|
| L_wh | Кладовщик | P_co |  |
| L_proc | Закупщик | P_co |  |

## Узлы
| № | node_id | Тип узла | Подтип | Шаг / имя | lane_id | Триггер | Система | Результат | Проблемы | attached_to | called |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | EV_start | start |  | Получено уведомление об отгрузке | L_wh | message |  |  |  |  |  |
| 2 | N_recv | task | receive | Получить поставку | L_wh |  | выполняется в: 1С:ERP / SYS-3 |  |  |  |  |
| 3 | N_check | task | user | Проверить количество и качество | L_wh |  | выполняется в: 1С:ERP / SYS-3 |  |  |  |  |
| 4 | GW_ok | gateway | xor | Соответствует заказу? | L_wh |  |  |  |  |  |  |
| 5 | N_post | task | user | Оприходовать ТМЦ | L_wh |  | выполняется в: 1С:ERP / SYS-3 | DOC: Поступление |  |  |  |
| 6 | N_claim | task | user | Оформить претензию поставщику | L_proc |  | выполняется в: 1С:ERP / SYS-3 |  |  |  |  |
| 7 | EV_ok | end |  | ТМЦ оприходованы | L_wh | none |  |  |  |  |  |
| 8 | EV_claim | end |  | Претензия оформлена | L_proc | none |  |  |  |  |  |

## Потоки
| flow_id | Источник | Цель | Вид | Условие | default | Сообщение |
|---|---|---|---|---|---|---|
| F1 | EV_start | N_recv | seq |  |  |  |
| F2 | N_recv | N_check | seq |  |  |  |
| F3 | N_check | GW_ok | seq |  |  |  |
| F4 | GW_ok | N_post | seq | соответствует |  |  |
| F5 | GW_ok | N_claim | seq |  | да |  |
| F6 | N_post | EV_ok | seq |  |  |  |
| F7 | N_claim | EV_claim | seq |  |  |  |
| MF1 | P_supp | N_recv | msg |  |  | Поставка + накладная |
