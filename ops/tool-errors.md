# Ошибки инструментов за 14 дн.

Код и шаблон сообщения; значения не публикуются (метки в фигурных скобках — выражения из кода). `legacy` — ошибки до кодов, `uncoded` — ошибка SDK без кода, `unexpected` — исключение (только тип), `S…` — сообщение из готовой строки (указано место в коде).

| инструмент | код | шаблон | раз | последний |
|---|---|---|---|---|
| biz_assumption_set | S6c1307 | (текст из готовой строки) AssumptionRepository.cs:115 | 1 | 2026-12-19 02:41 |
| biz_framing_start | S9b78b8 | (текст из готовой строки) JobCheck.cs:36 | 1 | 2026-12-18 02:34 |
| biz_unit_economics | Sc49de4 | (текст из готовой строки) UnitEconomics.cs:38 | 1 | 2026-12-16 11:53 |
| heavy_queue_next | unexpected | ArgumentException | 1 | 2026-12-14 01:21 |
| market_fact_save | Vda71fc | {name}: не длиннее {max} символов. | 1 | 2026-12-11 02:35 |
| menu_ingredient_price | Vce171e | {what} — не длиннее {MaxNameLength} символов. | 1 | 2026-12-16 00:43 |
| place_point_save | V979285 | Заметка — не длиннее {MaxNoteLength} символов. | 1 | 2026-12-14 07:08 |
| scout_candidate_save | S6894fa | (текст из готовой строки) ScoutRepository.cs:277 | 1 | 2026-12-16 02:34 |

## Вызовы за 14 дн.

| инструмент | вызовов | ошибок | среднее, мс | максимум, мс |
|---|---|---|---|---|
| heavy_queue_next | 335 | 1 | 43 | 583 |
| web_read | 94 | 0 | 7458 | 28869 |
| biz_assumption_set | 81 | 1 | 94 | 907 |
| menu_ingredient_price | 66 | 1 | 51 | 257 |
| scout_candidate_save | 62 | 1 | 129 | 633 |
| scout_duplicate_check | 58 | 0 | 248 | 1407 |
| market_fact_link | 50 | 0 | 31 | 172 |
| market_fact_save | 50 | 1 | 42 | 362 |
| market_fact_search | 45 | 0 | 245 | 777 |
| settings_get | 44 | 0 | 71 | 326 |
| menu_recipe_save | 37 | 0 | 65 | 378 |
| biz_market_size | 23 | 0 | 5 | 66 |
| biz_assumptions_get | 22 | 0 | 79 | 191 |
| routine_mark | 22 | 0 | 48 | 144 |
| app_reviews | 18 | 0 | 681 | 6992 |
| biz_model_run | 18 | 0 | 90 | 244 |
| launch_task_add | 17 | 0 | 82 | 319 |
| biz_score_rubric | 16 | 0 | 8 | 52 |
| menu_show | 15 | 0 | 178 | 337 |
| biz_npv_irr | 14 | 0 | 39 | 458 |
| bot_proposal_add | 14 | 0 | 79 | 246 |
| test_show | 14 | 0 | 418 | 1304 |
| bot_proposal_list | 12 | 0 | 608 | 1740 |
| reminders_due | 12 | 0 | 367 | 1128 |
| biz_idea_get | 11 | 0 | 49 | 183 |
| launch_show | 10 | 0 | 662 | 1090 |
| place_point_save | 10 | 1 | 197 | 1094 |
| scout_run_finish | 10 | 0 | 210 | 357 |
| scout_run_start | 10 | 0 | 896 | 4191 |
| scout_signals_save | 10 | 0 | 316 | 1119 |
| biz_sensitivity | 9 | 0 | 31 | 63 |
| biz_unit_economics | 9 | 1 | 1 | 6 |
| run_log_finish | 9 | 0 | 50 | 143 |
| biz_projection | 7 | 0 | 1 | 5 |
| run_log_start | 7 | 0 | 39 | 107 |
| biz_decision_log | 6 | 0 | 32 | 66 |
| biz_framing_start | 6 | 1 | 146 | 419 |
| biz_idea_update | 6 | 0 | 141 | 593 |
| biz_score_set | 6 | 0 | 115 | 185 |
| launch_task_done | 6 | 0 | 30 | 83 |
| memory_save | 6 | 0 | 40 | 67 |
| biz_framing_choose | 5 | 0 | 926 | 3944 |
| biz_morph_build | 5 | 0 | 577 | 1402 |
| biz_variants_save | 5 | 0 | 213 | 315 |
| biz_variants_score | 5 | 0 | 443 | 802 |
| launch_knowledge_save | 5 | 0 | 198 | 323 |
| scout_mini_done | 5 | 0 | 69 | 132 |
| launch_draft | 4 | 0 | 576 | 1423 |
| biz_improvement_save | 3 | 0 | 141 | 183 |
| launch_expense_add | 3 | 0 | 90 | 170 |
| memory_retire | 3 | 0 | 15 | 25 |
| memory_search | 3 | 0 | 217 | 265 |
| biz_score_show | 2 | 0 | 24 | 26 |
| field_count_show | 2 | 0 | 46 | 54 |
| media_read | 2 | 0 | 802146 | 835403 |
| memory_review | 2 | 0 | 290 | 523 |
| place_around | 2 | 0 | 678 | 744 |
| reminders_mark_sent | 2 | 0 | 117 | 168 |
| self_review_inputs | 2 | 0 | 258 | 317 |
| web_read_stats | 2 | 0 | 680 | 1301 |
| biz_decision_close | 1 | 0 | 122 | 122 |
| biz_decision_list | 1 | 0 | 46 | 46 |
| biz_dropped_pending | 1 | 0 | 958 | 958 |
| biz_framing_show | 1 | 0 | 45 | 45 |
| biz_rank | 1 | 0 | 49 | 49 |
| biz_rank_sensitivity | 1 | 0 | 29 | 29 |
| heavy_queue_backlog | 1 | 0 | 124 | 124 |
| heavy_queue_backlog_cancel | 1 | 0 | 24 | 24 |
| ops_status | 1 | 0 | 47 | 47 |
| place_compare | 1 | 0 | 124 | 124 |
| place_points | 1 | 0 | 88 | 88 |
| scout_dropped | 1 | 0 | 117 | 117 |
| scout_findings | 1 | 0 | 786 | 786 |
| scout_metrics | 1 | 0 | 572 | 572 |
