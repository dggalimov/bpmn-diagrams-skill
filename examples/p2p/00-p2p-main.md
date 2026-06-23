---
section: 20
title: P2P — Основной процесс (закупка под потребность)
diagram: bpmn
diagram-mode: as-is
diagram-code: 2
process-graph: true
profile: strict
columns-nodes: № | Шаг / имя | lane_id | Проблемы
---

## Пулы и участники
| pool_id | Участник | Тип пула | Чёрный ящик |
|---|---|---|---|
| P_co | ГК «Заказчик» | internal | нет |

## Дорожки (роли)
| lane_id | Роль / ответственный | pool_id | Родитель |
|---|---|---|---|
| L_cust | Инициатор / ЦФО | P_co |  |
| L_proc | Снабжение | P_co |  |
| L_fin | Финансы | P_co |  |

## Узлы
| № | node_id | Тип узла | Подтип | Шаг / имя | lane_id | Триггер | Система | Результат | Проблемы | attached_to | called |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | EV_start | start |  | Возникла потребность | L_cust | none |  |  |  |  |  |
| 2 | SP_req | callactivity |  | Заявка на закупку | L_cust |  |  |  |  |  | 01-requisition |
| 3 | GW_appr | gateway | xor | Заявка одобрена? | L_fin |  |  |  | PRB-12 |  |  |
| 4 | SP_order | callactivity |  | Заказ поставщику | L_proc |  |  |  |  |  | 02-order |
| 5 | SP_recv | callactivity |  | Приёмка ТМЦ | L_proc |  |  |  |  |  | 03-receipt |
| 6 | SP_inv | callactivity |  | Контроль счёта (3-way-match) | L_fin |  |  |  | PRB-14 |  | 04-invoice |
| 7 | SP_pay | callactivity |  | Оплата поставщику | L_fin |  |  |  |  |  | 05-payment |
| 8 | EV_ok | end |  | Закупка завершена | L_fin | none |  |  |  |  |  |
| 9 | EV_rej | end |  | Заявка отклонена | L_fin | none |  |  |  |  |  |

## Потоки
| flow_id | Источник | Цель | Вид | Условие | default | Сообщение |
|---|---|---|---|---|---|---|
| F1 | EV_start | SP_req | seq |  |  |  |
| F2 | SP_req | GW_appr | seq |  |  |  |
| F3 | GW_appr | SP_order | seq | одобрено |  |  |
| F4 | GW_appr | EV_rej | seq |  | да |  |
| F5 | SP_order | SP_recv | seq |  |  |  |
| F6 | SP_recv | SP_inv | seq |  |  |  |
| F7 | SP_inv | SP_pay | seq |  |  |  |
| F8 | SP_pay | EV_ok | seq |  |  |  |
