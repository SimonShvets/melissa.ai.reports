# Ошибки инструментов за 14 дн.

Код и шаблон сообщения; значения не публикуются (метки в фигурных скобках — выражения из кода). `legacy` — ошибки до кодов, `uncoded` — ошибка SDK без кода, `unexpected` — исключение (только тип), `S…` — сообщение из готовой строки (указано место в коде).

| инструмент | код | шаблон | раз | последний |
|---|---|---|---|---|
| biz_assumption_set | Sda50d9 | (текст из готовой строки) AssumptionRepository.cs:276 | 11 | 2026-12-08 19:16 |
| biz_assumption_retire | V7ff41e | У идеи #{ideaId} нет активного допущения {k}. | 2 | 2026-12-05 12:28 |
| biz_improvement_save | V4da748 | {Wherecriterion_changes}: должен менять целевой критерий {target}. | 2 | 2026-12-09 11:41 |
| biz_variants_save | S270e43 | (текст из готовой строки) FramingRepository.cs:290 | 2 | 2026-12-06 13:06 |
| market_fact_save | Vda71fc | {name}: не длиннее {max} символов. | 2 | 2026-12-11 02:35 |
| scout_candidate_save | S6894fa | (текст из готовой строки) ScoutRepository.cs:277 | 2 | 2026-12-16 02:34 |
| biz_assumption_retire | S8205c1 | (текст из готовой строки) AssumptionRepository.cs:175 | 1 | 2026-12-05 13:01 |
| biz_assumption_set | S6c1307 | (текст из готовой строки) AssumptionRepository.cs:115 | 1 | 2026-12-06 02:40 |
| biz_assumption_set | V7acb06 | kind: {string.JoinAssumptionKinds.All}. | 1 | 2026-12-05 12:28 |
| biz_framing_start | S9b78b8 | (текст из готовой строки) JobCheck.cs:36 | 1 | 2026-12-18 02:34 |
| biz_improvement_save | Vbb4d49 | {Wherecriterion_changes}: от 1 до {MaxCriterionChanges} критериев. | 1 | 2026-12-06 18:57 |
| biz_model_run | S4ab563 | (текст из готовой строки) AssumptionTools.cs:158 | 1 | 2026-12-05 12:28 |
| biz_morph_build | V4686c8 | {name}: одно из {string.Joinallowed}; получено «{value}». | 1 | 2026-12-06 02:35 |
| biz_unit_economics | Sc49de4 | (текст из готовой строки) UnitEconomics.cs:38 | 1 | 2026-12-16 11:53 |
| dev_mode_set | unexpected | ArgumentException | 1 | 2026-12-05 12:33 |
| heavy_queue_next | unexpected | ArgumentException | 1 | 2026-12-14 01:21 |
| menu_ingredient_price | Vce171e | {what} — не длиннее {MaxNameLength} символов. | 1 | 2026-12-16 00:43 |
| place_point_save | V979285 | Заметка — не длиннее {MaxNoteLength} символов. | 1 | 2026-12-14 07:08 |
| run_log_start | Sbbed22 | (текст из готовой строки) OpsRepository.cs:225 | 1 | 2026-12-05 12:33 |

## Вызовы за 14 дн.

| инструмент | вызовов | ошибок | среднее, мс | максимум, мс |
|---|---|---|---|---|
| heavy_queue_next | 319 | 1 | 43 | 319 |
| biz_assumption_set | 306 | 13 | 60 | 1017 |
| web_read | 288 | 0 | 6127 | 28869 |
| market_fact_link | 253 | 0 | 19 | 248 |
| market_fact_save | 222 | 2 | 34 | 558 |
| scout_candidate_save | 83 | 2 | 170 | 4324 |
| scout_duplicate_check | 80 | 0 | 248 | 1407 |
| market_fact_search | 74 | 0 | 199 | 935 |
| settings_get | 63 | 0 | 80 | 625 |
| menu_ingredient_price | 62 | 1 | 45 | 178 |
| biz_model_run | 53 | 1 | 81 | 550 |
| biz_sensitivity | 51 | 0 | 32 | 381 |
| biz_assumptions_get | 49 | 0 | 76 | 569 |
| biz_score_rubric | 42 | 0 | 5 | 52 |
| menu_recipe_save | 37 | 0 | 65 | 378 |
| biz_score_set | 36 | 0 | 71 | 185 |
| biz_decision_log | 33 | 0 | 37 | 320 |
| biz_framing_show | 33 | 0 | 57 | 211 |
| biz_idea_get | 32 | 0 | 38 | 249 |
| biz_job_check | 29 | 0 | 8 | 67 |
| run_log_finish | 29 | 0 | 37 | 143 |
| biz_idea_update | 27 | 0 | 51 | 593 |
| biz_improvement_save | 25 | 3 | 85 | 778 |
| routine_mark | 23 | 0 | 57 | 188 |
| app_reviews | 22 | 0 | 637 | 6992 |
| memory_save | 22 | 0 | 50 | 240 |
| biz_variants_save | 21 | 2 | 112 | 315 |
| biz_framing_start | 20 | 1 | 82 | 419 |
| biz_morph_build | 20 | 1 | 499 | 1501 |
| biz_framing_choose | 19 | 0 | 432 | 3944 |
| biz_variants_score | 19 | 0 | 314 | 1259 |
| bot_proposal_add | 19 | 0 | 66 | 215 |
| run_log_start | 19 | 1 | 71 | 611 |
| biz_npv_irr | 14 | 0 | 39 | 458 |
| bot_proposal_list | 14 | 0 | 232 | 642 |
| scout_signals_save | 14 | 0 | 274 | 1018 |
| biz_projection | 13 | 0 | 11 | 130 |
| reminders_due | 13 | 0 | 336 | 1405 |
| scout_run_finish | 13 | 0 | 200 | 357 |
| scout_run_start | 13 | 0 | 1132 | 4191 |
| biz_market_size | 12 | 0 | 9 | 66 |
| biz_unit_economics | 12 | 1 | 0 | 3 |
| menu_show | 10 | 0 | 158 | 321 |
| place_point_save | 10 | 1 | 197 | 1094 |
| biz_ideas_intake | 9 | 0 | 275 | 952 |
| test_show | 9 | 0 | 456 | 1304 |
| biz_score_show | 8 | 0 | 91 | 344 |
| launch_show | 6 | 0 | 614 | 1088 |
| scout_mini_done | 6 | 0 | 132 | 428 |
| biz_assumption_retire | 5 | 3 | 92 | 232 |
| biz_ideas_list | 5 | 0 | 84 | 331 |
| launch_knowledge_save | 5 | 0 | 198 | 323 |
| ops_status | 5 | 0 | 31 | 72 |
| biz_rank | 4 | 0 | 215 | 672 |
| biz_decision_close | 3 | 0 | 607 | 1590 |
| biz_decision_list | 3 | 0 | 112 | 214 |
| biz_rank_sensitivity | 3 | 0 | 228 | 635 |
| biz_shelf | 3 | 0 | 86 | 112 |
| heavy_queue_backlog | 3 | 0 | 94 | 124 |
| launch_draft | 3 | 0 | 293 | 658 |
| memory_retire | 3 | 0 | 15 | 25 |
| biz_dropped_pending | 2 | 0 | 654 | 958 |
| biz_improvement_accept | 2 | 0 | 193 | 298 |
| bot_proposal_decide | 2 | 0 | 40 | 64 |
| dev_mode_set | 2 | 1 | 176 | 349 |
| field_count_show | 2 | 0 | 46 | 54 |
| heavy_queue_backlog_cancel | 2 | 0 | 19 | 24 |
| media_read | 2 | 0 | 802146 | 835403 |
| memory_review | 2 | 0 | 41 | 58 |
| memory_search | 2 | 0 | 200 | 265 |
| place_around | 2 | 0 | 678 | 744 |
| scout_dropped | 2 | 0 | 76 | 117 |
| scout_findings | 2 | 0 | 422 | 786 |
| scout_metrics | 2 | 0 | 324 | 572 |
| self_review_inputs | 2 | 0 | 205 | 211 |
| web_read_stats | 2 | 0 | 133 | 207 |
| heavy_queue_add | 1 | 0 | 295 | 295 |
| launch_expense_add | 1 | 0 | 58 | 58 |
| launch_task_add | 1 | 0 | 144 | 144 |
| place_compare | 1 | 0 | 124 | 124 |
| place_points | 1 | 0 | 88 | 88 |
