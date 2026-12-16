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
| usage_snapshot_save | legacy |  | 2 | 2026-12-03 12:35 |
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
| biz_assumption_set | 337 | 14 | 64 | 1017 |
| web_read | 286 | 0 | 6089 | 28869 |
| market_fact_link | 285 | 0 | 20 | 248 |
| heavy_queue_next | 274 | 1 | 49 | 1085 |
| market_fact_save | 249 | 2 | 40 | 562 |
| settings_get | 87 | 0 | 86 | 625 |
| market_fact_search | 81 | 0 | 249 | 1935 |
| scout_candidate_save | 76 | 2 | 185 | 4324 |
| scout_duplicate_check | 75 | 0 | 247 | 1407 |
| menu_ingredient_price | 61 | 1 | 45 | 178 |
| biz_sensitivity | 55 | 0 | 32 | 381 |
| biz_model_run | 53 | 1 | 91 | 550 |
| biz_assumptions_get | 51 | 0 | 88 | 569 |
| biz_score_rubric | 50 | 0 | 6 | 52 |
| biz_framing_show | 41 | 0 | 92 | 418 |
| biz_score_set | 40 | 0 | 92 | 644 |
| routine_mark | 40 | 0 | 73 | 580 |
| biz_idea_get | 38 | 0 | 45 | 249 |
| biz_job_check | 38 | 0 | 10 | 67 |
| menu_recipe_save | 37 | 0 | 65 | 378 |
| biz_decision_log | 35 | 0 | 41 | 320 |
| run_log_finish | 32 | 0 | 40 | 216 |
| biz_idea_update | 30 | 0 | 53 | 593 |
| biz_improvement_save | 29 | 3 | 86 | 778 |
| bot_proposal_add | 27 | 0 | 72 | 215 |
| biz_morph_build | 25 | 2 | 626 | 1744 |
| biz_variants_save | 25 | 2 | 155 | 873 |
| biz_framing_start | 23 | 0 | 111 | 498 |
| biz_variants_score | 23 | 0 | 372 | 1259 |
| biz_framing_choose | 22 | 0 | 423 | 3944 |
| memory_save | 22 | 0 | 50 | 240 |
| app_reviews | 21 | 0 | 655 | 6992 |
| run_log_start | 21 | 1 | 79 | 611 |
| bot_proposal_list | 18 | 0 | 199 | 642 |
| biz_npv_irr | 14 | 0 | 39 | 458 |
| biz_projection | 13 | 0 | 11 | 130 |
| reminders_due | 13 | 0 | 331 | 1405 |
| scout_signals_save | 13 | 0 | 272 | 1018 |
| biz_unit_economics | 12 | 1 | 0 | 3 |
| scout_run_finish | 12 | 0 | 218 | 500 |
| scout_run_start | 12 | 0 | 1210 | 4191 |
| biz_ideas_intake | 10 | 0 | 316 | 952 |
| place_point_save | 10 | 1 | 197 | 1094 |
| menu_show | 9 | 0 | 145 | 321 |
| biz_score_show | 8 | 0 | 91 | 344 |
| usage_snapshot_save | 8 | 2 | 56 | 132 |
| scout_mini_done | 7 | 0 | 115 | 428 |
| test_show | 7 | 0 | 580 | 1304 |
| biz_assumption_retire | 5 | 3 | 92 | 232 |
| biz_ideas_list | 5 | 0 | 84 | 331 |
| ops_status | 5 | 0 | 31 | 72 |
| biz_rank | 4 | 0 | 215 | 672 |
| biz_shelf | 4 | 0 | 118 | 215 |
| scout_findings | 4 | 0 | 232 | 786 |
| biz_decision_close | 3 | 0 | 607 | 1590 |
| biz_decision_list | 3 | 0 | 112 | 214 |
| biz_improvement_accept | 3 | 0 | 247 | 355 |
| biz_market_size | 3 | 0 | 4 | 11 |
| biz_rank_sensitivity | 3 | 0 | 228 | 635 |
| heavy_queue_backlog | 3 | 0 | 94 | 124 |
| launch_draft | 3 | 0 | 293 | 658 |
| launch_show | 3 | 0 | 300 | 406 |
| memory_retire | 3 | 0 | 15 | 25 |
| biz_dropped_pending | 2 | 0 | 654 | 958 |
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
| biz_dropped_to_idea | 1 | 0 | 252 | 252 |
| ping | 1 | 0 | 3 | 3 |
| place_compare | 1 | 0 | 124 | 124 |
| place_points | 1 | 0 | 88 | 88 |
| scout_finding_reject | 1 | 0 | 57 | 57 |
| scout_finding_to_idea | 1 | 0 | 37 | 37 |
| scout_sources_save | 1 | 0 | 383 | 383 |
| scout_theme_next | 1 | 0 | 38 | 38 |
| usage_report | 1 | 0 | 57 | 57 |
