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
| biz_assumption_set | legacy |  | 1 | 2026-12-04 02:39 |
| biz_assumption_set | S6c1307 | (текст из готовой строки) AssumptionRepository.cs:115 | 1 | 2026-12-06 02:40 |
| biz_assumption_set | V7acb06 | kind: {string.JoinAssumptionKinds.All}. | 1 | 2026-12-05 12:28 |
| biz_improvement_save | Vbb4d49 | {Wherecriterion_changes}: от 1 до {MaxCriterionChanges} критериев. | 1 | 2026-12-06 18:57 |
| biz_model_run | S4ab563 | (текст из готовой строки) AssumptionTools.cs:158 | 1 | 2026-12-05 12:28 |
| biz_morph_build | legacy |  | 1 | 2026-12-04 15:31 |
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
| biz_assumption_set | 325 | 14 | 65 | 1017 |
| heavy_queue_next | 297 | 1 | 48 | 1085 |
| web_read | 294 | 0 | 6045 | 28869 |
| market_fact_link | 269 | 0 | 20 | 248 |
| market_fact_save | 237 | 2 | 39 | 562 |
| scout_candidate_save | 82 | 2 | 180 | 4324 |
| scout_duplicate_check | 79 | 0 | 253 | 1407 |
| settings_get | 77 | 0 | 82 | 625 |
| market_fact_search | 76 | 0 | 236 | 1935 |
| menu_ingredient_price | 62 | 1 | 45 | 178 |
| biz_sensitivity | 53 | 0 | 31 | 381 |
| biz_assumptions_get | 51 | 0 | 87 | 569 |
| biz_model_run | 51 | 1 | 91 | 550 |
| biz_score_rubric | 47 | 0 | 6 | 52 |
| biz_score_set | 38 | 0 | 78 | 285 |
| menu_recipe_save | 37 | 0 | 65 | 378 |
| biz_framing_show | 36 | 0 | 71 | 346 |
| biz_idea_get | 35 | 0 | 40 | 249 |
| biz_decision_log | 34 | 0 | 41 | 320 |
| biz_job_check | 31 | 0 | 10 | 67 |
| run_log_finish | 31 | 0 | 39 | 216 |
| biz_idea_update | 29 | 0 | 54 | 593 |
| routine_mark | 29 | 0 | 63 | 208 |
| biz_improvement_save | 28 | 3 | 87 | 778 |
| biz_morph_build | 23 | 2 | 582 | 1501 |
| biz_variants_save | 23 | 2 | 151 | 873 |
| app_reviews | 22 | 0 | 640 | 6992 |
| memory_save | 22 | 0 | 50 | 240 |
| biz_framing_choose | 21 | 0 | 430 | 3944 |
| biz_framing_start | 21 | 0 | 114 | 498 |
| biz_variants_score | 21 | 0 | 379 | 1259 |
| bot_proposal_add | 20 | 0 | 69 | 215 |
| run_log_start | 20 | 1 | 72 | 611 |
| bot_proposal_list | 15 | 0 | 221 | 642 |
| biz_npv_irr | 14 | 0 | 39 | 458 |
| scout_signals_save | 14 | 0 | 268 | 1018 |
| biz_projection | 13 | 0 | 11 | 130 |
| reminders_due | 13 | 0 | 326 | 1405 |
| scout_run_finish | 13 | 0 | 211 | 500 |
| scout_run_start | 13 | 0 | 1144 | 4191 |
| biz_unit_economics | 12 | 1 | 0 | 3 |
| menu_show | 10 | 0 | 158 | 321 |
| place_point_save | 10 | 1 | 197 | 1094 |
| biz_ideas_intake | 9 | 0 | 275 | 952 |
| biz_score_show | 8 | 0 | 91 | 344 |
| test_show | 8 | 0 | 509 | 1304 |
| scout_mini_done | 7 | 0 | 115 | 428 |
| biz_assumption_retire | 5 | 3 | 92 | 232 |
| biz_ideas_list | 5 | 0 | 84 | 331 |
| launch_knowledge_save | 5 | 0 | 198 | 323 |
| launch_show | 5 | 0 | 535 | 1088 |
| ops_status | 5 | 0 | 31 | 72 |
| biz_rank | 4 | 0 | 215 | 672 |
| scout_findings | 4 | 0 | 232 | 786 |
| biz_decision_close | 3 | 0 | 607 | 1590 |
| biz_decision_list | 3 | 0 | 112 | 214 |
| biz_market_size | 3 | 0 | 4 | 11 |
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
| heavy_queue_add | 2 | 0 | 222 | 295 |
| heavy_queue_backlog_cancel | 2 | 0 | 19 | 24 |
| memory_review | 2 | 0 | 41 | 58 |
| memory_search | 2 | 0 | 200 | 265 |
| place_around | 2 | 0 | 678 | 744 |
| scout_action_log | 2 | 0 | 38 | 68 |
| scout_dropped | 2 | 0 | 76 | 117 |
| scout_metrics | 2 | 0 | 324 | 572 |
| self_review_inputs | 2 | 0 | 205 | 211 |
| web_read_stats | 2 | 0 | 133 | 207 |
| launch_task_add | 1 | 0 | 144 | 144 |
| place_compare | 1 | 0 | 124 | 124 |
| place_points | 1 | 0 | 88 | 88 |
| scout_finding_reject | 1 | 0 | 57 | 57 |
| scout_finding_to_idea | 1 | 0 | 37 | 37 |
| scout_theme_next | 1 | 0 | 38 | 38 |
