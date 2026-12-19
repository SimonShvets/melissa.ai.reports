# Ошибки инструментов за 14 дн.

Код и шаблон сообщения; значения не публикуются (метки в фигурных скобках — выражения из кода). `legacy` — ошибки до кодов, `uncoded` — ошибка SDK без кода, `unexpected` — исключение (только тип), `S…` — сообщение из готовой строки (указано место в коде).

| инструмент | код | шаблон | раз | последний |
|---|---|---|---|---|
| biz_assumption_set | Sda50d9 | (текст из готовой строки) AssumptionRepository.cs:276 | 11 | 2026-12-08 19:16 |
| biz_assumption_set | S6c1307 | (текст из готовой строки) AssumptionRepository.cs:115 | 2 | 2026-12-19 02:41 |
| biz_improvement_save | V4da748 | {Wherecriterion_changes}: должен менять целевой критерий {target}. | 2 | 2026-12-09 11:41 |
| market_fact_save | Vda71fc | {name}: не длиннее {max} символов. | 2 | 2026-12-11 02:35 |
| scout_candidate_save | S6894fa | (текст из готовой строки) ScoutRepository.cs:277 | 2 | 2026-12-16 02:34 |
| biz_framing_start | S9b78b8 | (текст из готовой строки) JobCheck.cs:36 | 1 | 2026-12-18 02:34 |
| biz_improvement_save | Vbb4d49 | {Wherecriterion_changes}: от 1 до {MaxCriterionChanges} критериев. | 1 | 2026-12-06 18:57 |
| biz_morph_build | V4686c8 | {name}: одно из {string.Joinallowed}; получено «{value}». | 1 | 2026-12-06 02:35 |
| biz_unit_economics | Sc49de4 | (текст из готовой строки) UnitEconomics.cs:38 | 1 | 2026-12-16 11:53 |
| biz_variants_save | S270e43 | (текст из готовой строки) FramingRepository.cs:290 | 1 | 2026-12-06 13:06 |
| heavy_queue_next | unexpected | ArgumentException | 1 | 2026-12-14 01:21 |
| menu_ingredient_price | Vce171e | {what} — не длиннее {MaxNameLength} символов. | 1 | 2026-12-16 00:43 |
| place_point_save | V979285 | Заметка — не длиннее {MaxNoteLength} символов. | 1 | 2026-12-14 07:08 |

## Вызовы за 14 дн.

| инструмент | вызовов | ошибок | среднее, мс | максимум, мс |
|---|---|---|---|---|
| heavy_queue_next | 342 | 1 | 41 | 319 |
| biz_assumption_set | 292 | 13 | 55 | 1017 |
| web_read | 277 | 0 | 6116 | 28869 |
| market_fact_link | 241 | 0 | 17 | 157 |
| market_fact_save | 212 | 2 | 31 | 558 |
| scout_candidate_save | 84 | 2 | 113 | 633 |
| scout_duplicate_check | 81 | 0 | 229 | 1407 |
| market_fact_search | 74 | 0 | 189 | 935 |
| menu_ingredient_price | 62 | 1 | 45 | 178 |
| biz_model_run | 49 | 0 | 76 | 550 |
| biz_sensitivity | 49 | 0 | 32 | 381 |
| settings_get | 47 | 0 | 61 | 326 |
| biz_assumptions_get | 46 | 0 | 60 | 270 |
| biz_score_rubric | 40 | 0 | 5 | 52 |
| menu_recipe_save | 37 | 0 | 65 | 378 |
| biz_score_set | 33 | 0 | 67 | 185 |
| biz_idea_get | 32 | 0 | 38 | 249 |
| biz_decision_log | 30 | 0 | 26 | 141 |
| run_log_finish | 28 | 0 | 33 | 143 |
| biz_idea_update | 26 | 0 | 50 | 593 |
| biz_job_check | 25 | 0 | 3 | 15 |
| app_reviews | 24 | 0 | 576 | 6992 |
| biz_improvement_save | 24 | 3 | 84 | 778 |
| biz_market_size | 22 | 0 | 5 | 66 |
| biz_framing_show | 20 | 0 | 42 | 199 |
| memory_save | 20 | 0 | 50 | 240 |
| biz_framing_start | 19 | 1 | 73 | 419 |
| biz_morph_build | 19 | 1 | 376 | 1402 |
| biz_variants_save | 19 | 1 | 103 | 315 |
| biz_framing_choose | 18 | 0 | 444 | 3944 |
| biz_variants_score | 18 | 0 | 258 | 802 |
| run_log_start | 17 | 0 | 61 | 611 |
| bot_proposal_add | 16 | 0 | 69 | 246 |
| routine_mark | 15 | 0 | 52 | 144 |
| biz_npv_irr | 14 | 0 | 39 | 458 |
| scout_signals_save | 14 | 0 | 281 | 1119 |
| biz_projection | 13 | 0 | 11 | 130 |
| reminders_due | 13 | 0 | 239 | 1128 |
| scout_run_finish | 13 | 0 | 198 | 357 |
| scout_run_start | 13 | 0 | 1042 | 4191 |
| biz_unit_economics | 12 | 1 | 0 | 3 |
| bot_proposal_list | 12 | 0 | 236 | 642 |
| menu_show | 10 | 0 | 158 | 321 |
| place_point_save | 10 | 1 | 197 | 1094 |
| test_show | 10 | 0 | 455 | 1304 |
| biz_ideas_intake | 8 | 0 | 190 | 394 |
| biz_score_show | 6 | 0 | 77 | 344 |
| launch_show | 6 | 0 | 614 | 1088 |
| scout_mini_done | 6 | 0 | 63 | 132 |
| launch_knowledge_save | 5 | 0 | 198 | 323 |
| biz_rank | 4 | 0 | 215 | 672 |
| ops_status | 4 | 0 | 21 | 47 |
| biz_ideas_list | 3 | 0 | 25 | 55 |
| biz_rank_sensitivity | 3 | 0 | 228 | 635 |
| biz_shelf | 3 | 0 | 86 | 112 |
| heavy_queue_backlog | 3 | 0 | 94 | 124 |
| launch_draft | 3 | 0 | 293 | 658 |
| memory_retire | 3 | 0 | 15 | 25 |
| memory_search | 3 | 0 | 176 | 265 |
| biz_decision_list | 2 | 0 | 130 | 214 |
| biz_dropped_pending | 2 | 0 | 654 | 958 |
| biz_improvement_accept | 2 | 0 | 193 | 298 |
| field_count_show | 2 | 0 | 46 | 54 |
| heavy_queue_backlog_cancel | 2 | 0 | 19 | 24 |
| media_read | 2 | 0 | 802146 | 835403 |
| memory_review | 2 | 0 | 41 | 58 |
| place_around | 2 | 0 | 678 | 744 |
| scout_dropped | 2 | 0 | 76 | 117 |
| scout_findings | 2 | 0 | 422 | 786 |
| scout_metrics | 2 | 0 | 324 | 572 |
| self_review_inputs | 2 | 0 | 258 | 317 |
| web_read_stats | 2 | 0 | 133 | 207 |
| biz_decision_close | 1 | 0 | 182 | 182 |
| launch_expense_add | 1 | 0 | 58 | 58 |
| launch_task_add | 1 | 0 | 144 | 144 |
| place_compare | 1 | 0 | 124 | 124 |
| place_points | 1 | 0 | 88 | 88 |
| reminders_mark_sent | 1 | 0 | 168 | 168 |
