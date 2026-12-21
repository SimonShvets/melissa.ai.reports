# Ошибки инструментов за 14 дн.

Код и шаблон сообщения; значения не публикуются (метки в фигурных скобках — выражения из кода). `legacy` — ошибки до кодов, `uncoded` — ошибка SDK без кода, `unexpected` — исключение (только тип), `S…` — сообщение из готовой строки (указано место в коде).

| инструмент | код | шаблон | раз | последний |
|---|---|---|---|---|
| biz_assumption_set | Sda50d9 | (текст из готовой строки) AssumptionRepository.cs:276 | 3 | 2026-12-08 19:16 |
| biz_assumption_set | S6c1307 | (текст из готовой строки) AssumptionRepository.cs:115 | 1 | 2026-12-19 02:41 |
| biz_framing_start | S9b78b8 | (текст из готовой строки) JobCheck.cs:36 | 1 | 2026-12-18 02:34 |
| biz_improvement_save | V4da748 | {Wherecriterion_changes}: должен менять целевой критерий {target}. | 1 | 2026-12-09 11:41 |
| biz_unit_economics | Sc49de4 | (текст из готовой строки) UnitEconomics.cs:38 | 1 | 2026-12-16 11:53 |
| heavy_queue_next | unexpected | ArgumentException | 1 | 2026-12-14 01:21 |
| market_fact_save | Vda71fc | {name}: не длиннее {max} символов. | 1 | 2026-12-11 02:35 |
| menu_ingredient_price | Vce171e | {what} — не длиннее {MaxNameLength} символов. | 1 | 2026-12-16 00:43 |
| place_point_save | V979285 | Заметка — не длиннее {MaxNoteLength} символов. | 1 | 2026-12-14 07:08 |
| scout_candidate_save | S6894fa | (текст из готовой строки) ScoutRepository.cs:277 | 1 | 2026-12-16 02:34 |

## Вызовы за 14 дн.

| инструмент | вызовов | ошибок | среднее, мс | максимум, мс |
|---|---|---|---|---|
| heavy_queue_next | 335 | 1 | 44 | 583 |
| web_read | 154 | 0 | 6655 | 28869 |
| biz_assumption_set | 127 | 4 | 85 | 907 |
| market_fact_link | 89 | 0 | 29 | 172 |
| market_fact_save | 82 | 1 | 35 | 362 |
| scout_candidate_save | 75 | 1 | 122 | 633 |
| scout_duplicate_check | 72 | 0 | 241 | 1407 |
| menu_ingredient_price | 65 | 1 | 47 | 217 |
| market_fact_search | 52 | 0 | 209 | 777 |
| settings_get | 50 | 0 | 70 | 326 |
| menu_recipe_save | 37 | 0 | 65 | 378 |
| biz_assumptions_get | 26 | 0 | 81 | 270 |
| app_reviews | 23 | 0 | 581 | 6992 |
| biz_market_size | 22 | 0 | 5 | 66 |
| biz_model_run | 22 | 0 | 79 | 244 |
| biz_score_rubric | 22 | 0 | 6 | 52 |
| routine_mark | 22 | 0 | 48 | 144 |
| biz_score_set | 16 | 0 | 91 | 185 |
| biz_idea_update | 14 | 0 | 78 | 593 |
| biz_npv_irr | 14 | 0 | 39 | 458 |
| biz_sensitivity | 14 | 0 | 82 | 381 |
| bot_proposal_add | 13 | 0 | 75 | 246 |
| memory_save | 13 | 0 | 50 | 134 |
| menu_show | 13 | 0 | 182 | 337 |
| scout_signals_save | 13 | 0 | 292 | 1119 |
| biz_idea_get | 12 | 0 | 45 | 183 |
| reminders_due | 12 | 0 | 251 | 1128 |
| run_log_finish | 12 | 0 | 59 | 143 |
| scout_run_finish | 12 | 0 | 198 | 357 |
| scout_run_start | 12 | 0 | 1093 | 4191 |
| test_show | 12 | 0 | 439 | 1304 |
| bot_proposal_list | 11 | 0 | 544 | 1740 |
| launch_show | 10 | 0 | 662 | 1090 |
| place_point_save | 10 | 1 | 197 | 1094 |
| run_log_start | 10 | 0 | 96 | 611 |
| biz_decision_log | 9 | 0 | 43 | 141 |
| biz_framing_start | 9 | 1 | 120 | 419 |
| biz_framing_choose | 8 | 0 | 711 | 3944 |
| biz_job_check | 8 | 0 | 4 | 15 |
| biz_morph_build | 8 | 0 | 625 | 1402 |
| biz_projection | 8 | 0 | 17 | 130 |
| biz_unit_economics | 8 | 1 | 0 | 3 |
| biz_variants_save | 8 | 0 | 185 | 315 |
| biz_variants_score | 8 | 0 | 398 | 802 |
| biz_improvement_save | 7 | 1 | 89 | 183 |
| launch_knowledge_save | 5 | 0 | 198 | 323 |
| scout_mini_done | 5 | 0 | 69 | 132 |
| biz_framing_show | 4 | 0 | 50 | 91 |
| biz_ideas_intake | 4 | 0 | 205 | 394 |
| biz_score_show | 4 | 0 | 18 | 26 |
| launch_draft | 3 | 0 | 293 | 658 |
| launch_task_add | 3 | 0 | 71 | 144 |
| memory_retire | 3 | 0 | 15 | 25 |
| memory_search | 3 | 0 | 217 | 265 |
| biz_ideas_list | 2 | 0 | 10 | 11 |
| biz_rank | 2 | 0 | 72 | 95 |
| field_count_show | 2 | 0 | 46 | 54 |
| media_read | 2 | 0 | 802146 | 835403 |
| memory_review | 2 | 0 | 290 | 523 |
| place_around | 2 | 0 | 678 | 744 |
| self_review_inputs | 2 | 0 | 258 | 317 |
| web_read_stats | 2 | 0 | 680 | 1301 |
| biz_decision_list | 1 | 0 | 46 | 46 |
| biz_dropped_pending | 1 | 0 | 958 | 958 |
| biz_improvement_accept | 1 | 0 | 298 | 298 |
| biz_rank_sensitivity | 1 | 0 | 29 | 29 |
| heavy_queue_backlog | 1 | 0 | 124 | 124 |
| heavy_queue_backlog_cancel | 1 | 0 | 24 | 24 |
| launch_expense_add | 1 | 0 | 58 | 58 |
| ops_status | 1 | 0 | 47 | 47 |
| place_compare | 1 | 0 | 124 | 124 |
| place_points | 1 | 0 | 88 | 88 |
| reminders_mark_sent | 1 | 0 | 168 | 168 |
| scout_dropped | 1 | 0 | 117 | 117 |
| scout_findings | 1 | 0 | 786 | 786 |
| scout_metrics | 1 | 0 | 572 | 572 |
