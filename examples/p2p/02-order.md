---
section: 22
title: Подпроцесс «Заказ поставщику»
diagram: bpmn
diagram-mode: as-is
diagram-code: 2.2
process-graph: true
profile: strict
columns-nodes: № | Шаг / имя | lane_id | Система
---

## Пулы и участники
| pool_id | Участник | Тип пула | Чёрный ящик |
|---|---|---|---|
| P_co | ГК «Заказчик» | internal | нет |
| P_supp | Поставщик | external | да |

## Дорожки (роли)
| lane_id | Роль / ответственный | pool_id | Родитель |
|---|---|---|---|
| L_proc | Закупщик | P_co |  |

## Узлы
| № | node_id | Тип узла | Подтип | Шаг / имя | lane_id | Триггер | Система | Результат | Проблемы | attached_to | called |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | EV_start | start |  | Заявка одобрена | L_proc | none |  |  |  |  |  |
| 2 | N_select | task | user | Выбрать поставщика | L_proc |  | выполняется в: 1С:ERP / SYS-3 |  |  |  |  |
| 3 | N_form | task | user | Сформировать заказ | L_proc |  | выполняется в: 1С:ERP / SYS-3 | DOC: Заказ |  |  |  |
| 4 | N_send | task | send | Отправить заказ поставщику | L_proc |  |  |  |  |  |  |
| 5 | N_conf | task | receive | Получить подтверждение | L_proc |  |  |  |  |  |  |
| 6 | EV_ok | end |  | Заказ размещён | L_proc | none |  |  |  |  |  |

## Потоки
| flow_id | Источник | Цель | Вид | Условие | default | Сообщение |
|---|---|---|---|---|---|---|
| F1 | EV_start | N_select | seq |  |  |  |
| F2 | N_select | N_form | seq |  |  |  |
| F3 | N_form | N_send | seq |  |  |  |
| F4 | N_send | N_conf | seq |  |  |  |
| F5 | N_conf | EV_ok | seq |  |  |  |
| MF1 | N_send | P_supp | msg |  |  | Заказ поставщику |
| MF2 | P_supp | N_conf | msg |  |  | Подтверждение заказа |
