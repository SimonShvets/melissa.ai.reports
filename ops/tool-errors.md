# Ошибки инструментов за 14 дн.

Код и шаблон сообщения; значения не публикуются (метки в фигурных скобках — выражения из кода). `legacy` — ошибки до кодов, `uncoded` — ошибка SDK без кода, `unexpected` — исключение (только тип), `S…` — сообщение из готовой строки (указано место в коде).

| инструмент | код | шаблон | раз | последний |
|---|---|---|---|---|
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
| heavy_queue_next | 335 | 1 | 43 | 583 |
| web_read | 120 | 0 | 7013 | 28869 |
| biz_assumption_set | 115 | 1 | 91 | 907 |
| market_fact_link | 72 | 0 | 31 | 172 |
| scout_candidate_save | 69 | 1 | 124 | 633 |
| market_fact_save | 65 | 1 | 38 | 362 |
| menu_ingredient_price | 65 | 1 | 47 | 217 |
| scout_duplicate_check | 64 | 0 | 242 | 1407 |
| market_fact_search | 53 | 0 | 224 | 777 |
| settings_get | 47 | 0 | 73 | 326 |
| menu_recipe_save | 37 | 0 | 65 | 378 |
| biz_assumptions_get | 26 | 0 | 81 | 270 |
| app_reviews | 23 | 0 | 581 | 6992 |
| biz_market_size | 23 | 0 | 5 | 66 |
| biz_model_run | 22 | 0 | 82 | 244 |
| routine_mark | 22 | 0 | 48 | 144 |
| biz_score_rubric | 20 | 0 | 7 | 52 |
| launch_task_add | 17 | 0 | 82 | 319 |
| menu_show | 15 | 0 | 178 | 337 |
| biz_npv_irr | 14 | 0 | 39 | 458 |
| bot_proposal_add | 14 | 0 | 79 | 246 |
| biz_score_set | 13 | 0 | 100 | 185 |
| biz_sensitivity | 13 | 0 | 35 | 91 |
| test_show | 13 | 0 | 427 | 1304 |
| bot_proposal_list | 12 | 0 | 608 | 1740 |
| reminders_due | 12 | 0 | 337 | 1128 |
| biz_idea_get | 11 | 0 | 49 | 183 |
| run_log_finish | 11 | 0 | 57 | 143 |
| scout_run_finish | 11 | 0 | 209 | 357 |
| scout_run_start | 11 | 0 | 1065 | 4191 |
| scout_signals_save | 11 | 0 | 309 | 1119 |
| biz_idea_update | 10 | 0 | 102 | 593 |
| launch_show | 10 | 0 | 662 | 1090 |
| place_point_save | 10 | 1 | 197 | 1094 |
| biz_unit_economics | 9 | 1 | 1 | 6 |
| memory_save | 9 | 0 | 50 | 134 |
| run_log_start | 9 | 0 | 39 | 107 |
| biz_decision_log | 8 | 0 | 31 | 66 |
| biz_framing_start | 8 | 1 | 124 | 419 |
| biz_framing_choose | 7 | 0 | 747 | 3944 |
| biz_morph_build | 7 | 0 | 681 | 1402 |
| biz_projection | 7 | 0 | 1 | 5 |
| biz_variants_save | 7 | 0 | 188 | 315 |
| biz_variants_score | 7 | 0 | 375 | 802 |
| biz_improvement_save | 6 | 1 | 98 | 183 |
| launch_task_done | 6 | 0 | 30 | 83 |
| biz_job_check | 5 | 0 | 3 | 7 |
| launch_knowledge_save | 5 | 0 | 198 | 323 |
| scout_mini_done | 5 | 0 | 69 | 132 |
| launch_draft | 4 | 0 | 576 | 1423 |
| launch_expense_add | 3 | 0 | 90 | 170 |
| memory_retire | 3 | 0 | 15 | 25 |
| memory_search | 3 | 0 | 217 | 265 |
| biz_framing_show | 2 | 0 | 42 | 45 |
| biz_ideas_intake | 2 | 0 | 264 | 394 |
| biz_rank | 2 | 0 | 72 | 95 |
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
| biz_ideas_list | 1 | 0 | 11 | 11 |
| biz_improvement_accept | 1 | 0 | 298 | 298 |
| biz_rank_sensitivity | 1 | 0 | 29 | 29 |
| heavy_queue_backlog | 1 | 0 | 124 | 124 |
| heavy_queue_backlog_cancel | 1 | 0 | 24 | 24 |
| ops_status | 1 | 0 | 47 | 47 |
| place_compare | 1 | 0 | 124 | 124 |
| place_points | 1 | 0 | 88 | 88 |
| scout_dropped | 1 | 0 | 117 | 117 |
| scout_findings | 1 | 0 | 786 | 786 |
| scout_metrics | 1 | 0 | 572 | 572 |
