# Ошибки инструментов за 14 дн.

Код и шаблон сообщения; значения не публикуются (метки в фигурных скобках — выражения из кода). `legacy` — ошибки до кодов, `uncoded` — ошибка SDK без кода, `unexpected` — исключение (только тип), `S…` — сообщение из готовой строки (указано место в коде).

| инструмент | код | шаблон | раз | последний |
|---|---|---|---|---|
| biz_assumption_set | S6c1307 | (текст из готовой строки) AssumptionRepository.cs:115 | 1 | 2026-12-19 02:41 |
| biz_framing_start | S9b78b8 | (текст из готовой строки) JobCheck.cs:36 | 1 | 2026-12-18 02:34 |
| biz_unit_economics | Sc49de4 | (текст из готовой строки) UnitEconomics.cs:38 | 1 | 2026-12-16 11:53 |
| heavy_queue_next | unexpected | ArgumentException | 1 | 2026-12-14 01:21 |
| menu_ingredient_price | Vce171e | {what} — не длиннее {MaxNameLength} символов. | 1 | 2026-12-16 00:43 |
| place_point_save | V979285 | Заметка — не длиннее {MaxNoteLength} символов. | 1 | 2026-12-14 07:08 |
| scout_candidate_save | S6894fa | (текст из готовой строки) ScoutRepository.cs:277 | 1 | 2026-12-16 02:34 |

## Вызовы за 14 дн.

| инструмент | вызовов | ошибок | среднее, мс | максимум, мс |
|---|---|---|---|---|
| heavy_queue_next | 336 | 1 | 44 | 900 |
| menu_ingredient_price | 66 | 1 | 51 | 257 |
| web_read | 65 | 0 | 7852 | 28869 |
| biz_assumption_set | 58 | 1 | 66 | 907 |
| market_fact_search | 43 | 0 | 250 | 777 |
| market_fact_save | 41 | 0 | 43 | 362 |
| scout_candidate_save | 41 | 1 | 116 | 633 |
| scout_duplicate_check | 38 | 0 | 253 | 1407 |
| market_fact_link | 37 | 0 | 26 | 172 |
| menu_recipe_save | 37 | 0 | 65 | 378 |
| settings_get | 33 | 0 | 72 | 326 |
| biz_market_size | 23 | 0 | 5 | 66 |
| routine_mark | 18 | 0 | 44 | 144 |
| biz_assumptions_get | 17 | 0 | 68 | 163 |
| launch_task_add | 17 | 0 | 82 | 319 |
| biz_model_run | 16 | 0 | 83 | 244 |
| menu_show | 15 | 0 | 178 | 337 |
| test_show | 15 | 0 | 345 | 1304 |
| app_reviews | 14 | 0 | 254 | 537 |
| biz_npv_irr | 14 | 0 | 39 | 458 |
| bot_proposal_add | 14 | 0 | 92 | 366 |
| bot_proposal_list | 12 | 0 | 608 | 1740 |
| reminders_due | 12 | 0 | 345 | 1128 |
| biz_score_rubric | 10 | 0 | 9 | 52 |
| launch_show | 10 | 0 | 662 | 1090 |
| place_point_save | 10 | 1 | 197 | 1094 |
| biz_sensitivity | 9 | 0 | 31 | 63 |
| biz_unit_economics | 9 | 1 | 1 | 6 |
| biz_projection | 7 | 0 | 1 | 5 |
| run_log_finish | 7 | 0 | 78 | 252 |
| scout_run_finish | 7 | 0 | 196 | 357 |
| scout_run_start | 7 | 0 | 400 | 630 |
| scout_signals_save | 7 | 0 | 335 | 1119 |
| launch_task_done | 6 | 0 | 30 | 83 |
| memory_save | 6 | 0 | 40 | 67 |
| biz_idea_get | 5 | 0 | 85 | 183 |
| launch_knowledge_save | 5 | 0 | 198 | 323 |
| run_log_start | 5 | 0 | 45 | 107 |
| biz_framing_start | 4 | 1 | 88 | 162 |
| biz_score_set | 4 | 0 | 87 | 109 |
| launch_draft | 4 | 0 | 576 | 1423 |
| biz_framing_choose | 3 | 0 | 184 | 248 |
| biz_idea_update | 3 | 0 | 69 | 107 |
| biz_morph_build | 3 | 0 | 297 | 409 |
| biz_variants_save | 3 | 0 | 197 | 315 |
| biz_variants_score | 3 | 0 | 296 | 484 |
| launch_expense_add | 3 | 0 | 90 | 170 |
| memory_retire | 3 | 0 | 15 | 25 |
| memory_search | 3 | 0 | 217 | 265 |
| scout_mini_done | 3 | 0 | 66 | 132 |
| biz_improvement_save | 2 | 0 | 120 | 123 |
| field_count_show | 2 | 0 | 46 | 54 |
| media_read | 2 | 0 | 802146 | 835403 |
| memory_review | 2 | 0 | 290 | 523 |
| place_around | 2 | 0 | 678 | 744 |
| reminders_mark_sent | 2 | 0 | 117 | 168 |
| self_review_inputs | 2 | 0 | 1599 | 2882 |
| web_read_stats | 2 | 0 | 680 | 1301 |
| biz_decision_close | 1 | 0 | 122 | 122 |
| biz_decision_list | 1 | 0 | 46 | 46 |
| biz_decision_log | 1 | 0 | 66 | 66 |
| biz_dropped_pending | 1 | 0 | 958 | 958 |
| biz_framing_show | 1 | 0 | 45 | 45 |
| heavy_queue_backlog | 1 | 0 | 124 | 124 |
| heavy_queue_backlog_cancel | 1 | 0 | 24 | 24 |
| ops_status | 1 | 0 | 47 | 47 |
| place_compare | 1 | 0 | 124 | 124 |
| place_points | 1 | 0 | 88 | 88 |
| scout_dropped | 1 | 0 | 117 | 117 |
| scout_findings | 1 | 0 | 786 | 786 |
| scout_metrics | 1 | 0 | 572 | 572 |
