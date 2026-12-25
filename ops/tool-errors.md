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
| heavy_queue_next | 337 | 1 | 43 | 583 |
| web_read | 78 | 0 | 7654 | 28869 |
| biz_assumption_set | 70 | 1 | 84 | 907 |
| menu_ingredient_price | 66 | 1 | 51 | 257 |
| scout_candidate_save | 51 | 1 | 124 | 633 |
| scout_duplicate_check | 48 | 0 | 232 | 1407 |
| market_fact_search | 44 | 0 | 246 | 777 |
| market_fact_save | 41 | 0 | 43 | 362 |
| market_fact_link | 37 | 0 | 26 | 172 |
| menu_recipe_save | 37 | 0 | 65 | 378 |
| settings_get | 37 | 0 | 68 | 326 |
| biz_market_size | 23 | 0 | 5 | 66 |
| biz_assumptions_get | 20 | 0 | 74 | 186 |
| routine_mark | 19 | 0 | 43 | 144 |
| biz_model_run | 17 | 0 | 88 | 244 |
| launch_task_add | 17 | 0 | 82 | 319 |
| menu_show | 15 | 0 | 178 | 337 |
| test_show | 15 | 0 | 387 | 1304 |
| app_reviews | 14 | 0 | 254 | 537 |
| biz_npv_irr | 14 | 0 | 39 | 458 |
| bot_proposal_add | 14 | 0 | 79 | 246 |
| biz_score_rubric | 12 | 0 | 10 | 52 |
| bot_proposal_list | 12 | 0 | 608 | 1740 |
| reminders_due | 12 | 0 | 381 | 1128 |
| launch_show | 10 | 0 | 662 | 1090 |
| place_point_save | 10 | 1 | 197 | 1094 |
| biz_sensitivity | 9 | 0 | 31 | 63 |
| biz_unit_economics | 9 | 1 | 1 | 6 |
| run_log_finish | 8 | 0 | 49 | 143 |
| scout_run_finish | 8 | 0 | 200 | 357 |
| scout_run_start | 8 | 0 | 463 | 908 |
| scout_signals_save | 8 | 0 | 306 | 1119 |
| biz_projection | 7 | 0 | 1 | 5 |
| launch_task_done | 6 | 0 | 30 | 83 |
| memory_save | 6 | 0 | 40 | 67 |
| run_log_start | 6 | 0 | 42 | 107 |
| biz_framing_start | 5 | 1 | 91 | 162 |
| biz_idea_get | 5 | 0 | 85 | 183 |
| biz_idea_update | 5 | 0 | 50 | 107 |
| biz_score_set | 5 | 0 | 101 | 157 |
| launch_knowledge_save | 5 | 0 | 198 | 323 |
| biz_framing_choose | 4 | 0 | 172 | 248 |
| biz_morph_build | 4 | 0 | 371 | 593 |
| biz_variants_save | 4 | 0 | 204 | 315 |
| biz_variants_score | 4 | 0 | 354 | 527 |
| launch_draft | 4 | 0 | 576 | 1423 |
| scout_mini_done | 4 | 0 | 57 | 132 |
| biz_improvement_save | 3 | 0 | 141 | 183 |
| launch_expense_add | 3 | 0 | 90 | 170 |
| memory_retire | 3 | 0 | 15 | 25 |
| memory_search | 3 | 0 | 217 | 265 |
| field_count_show | 2 | 0 | 46 | 54 |
| media_read | 2 | 0 | 802146 | 835403 |
| memory_review | 2 | 0 | 290 | 523 |
| place_around | 2 | 0 | 678 | 744 |
| reminders_mark_sent | 2 | 0 | 117 | 168 |
| self_review_inputs | 2 | 0 | 258 | 317 |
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
