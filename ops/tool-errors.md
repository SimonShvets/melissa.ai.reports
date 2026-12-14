# Ошибки инструментов за 14 дн.

Код и шаблон сообщения; значения не публикуются (метки в фигурных скобках — выражения из кода). `legacy` — ошибки до кодов, `uncoded` — ошибка SDK без кода, `unexpected` — исключение (только тип), `S…` — сообщение из готовой строки (указано место в коде).

| инструмент | код | шаблон | раз | последний |
|---|---|---|---|---|
| biz_assumption_set | Sda50d9 | (текст из готовой строки) AssumptionRepository.cs:276 | 11 | 2026-12-08 19:16 |
| biz_assumption_set | legacy |  | 3 | 2026-12-04 02:39 |
| biz_assumption_retire | V7ff41e | У идеи #{ideaId} нет активного допущения {k}. | 2 | 2026-12-05 12:28 |
| biz_improvement_save | V4da748 | {Wherecriterion_changes}: должен менять целевой критерий {target}. | 2 | 2026-12-09 11:41 |
| biz_variants_save | S270e43 | (текст из готовой строки) FramingRepository.cs:290 | 2 | 2026-12-06 13:06 |
| market_fact_save | Vda71fc | {name}: не длиннее {max} символов. | 2 | 2026-12-11 02:35 |
| memory_search | legacy |  | 2 | 2026-12-01 14:59 |
| usage_snapshot_save | legacy |  | 2 | 2026-12-03 12:35 |
| biz_assumption_retire | S8205c1 | (текст из готовой строки) AssumptionRepository.cs:175 | 1 | 2026-12-05 13:01 |
| biz_assumption_set | S6c1307 | (текст из готовой строки) AssumptionRepository.cs:115 | 1 | 2026-12-06 02:40 |
| biz_assumption_set | V7acb06 | kind: {string.JoinAssumptionKinds.All}. | 1 | 2026-12-05 12:28 |
| biz_improvement_save | Vbb4d49 | {Wherecriterion_changes}: от 1 до {MaxCriterionChanges} критериев. | 1 | 2026-12-06 18:57 |
| biz_model_run | S4ab563 | (текст из готовой строки) AssumptionTools.cs:158 | 1 | 2026-12-05 12:28 |
| biz_morph_build | legacy |  | 1 | 2026-12-04 15:31 |
| biz_morph_build | V4686c8 | {name}: одно из {string.Joinallowed}; получено «{value}». | 1 | 2026-12-06 02:35 |
| dev_mode_set | unexpected | ArgumentException | 1 | 2026-12-05 12:33 |
| heavy_queue_next | unexpected | ArgumentException | 1 | 2026-12-14 01:21 |
| place_point_save | V979285 | Заметка — не длиннее {MaxNoteLength} символов. | 1 | 2026-12-14 07:08 |
| run_log_start | Sbbed22 | (текст из готовой строки) OpsRepository.cs:225 | 1 | 2026-12-05 12:33 |
| scout_candidate_save | S6894fa | (текст из готовой строки) ScoutRepository.cs:277 | 1 | 2026-12-06 02:34 |

## Вызовы за 14 дн.

| инструмент | вызовов | ошибок | среднее, мс | максимум, мс |
|---|---|---|---|---|
| biz_assumption_set | 356 | 16 | 66 | 1692 |
| market_fact_link | 306 | 0 | 20 | 248 |
| market_fact_save | 264 | 2 | 38 | 562 |
| web_read | 260 | 0 | 6000 | 18465 |
| heavy_queue_next | 227 | 1 | 51 | 1085 |
| settings_get | 82 | 0 | 88 | 625 |
| market_fact_search | 75 | 0 | 245 | 1935 |
| biz_sensitivity | 65 | 0 | 34 | 381 |
| scout_candidate_save | 63 | 1 | 200 | 4324 |
| scout_duplicate_check | 62 | 0 | 224 | 1195 |
| biz_idea_get | 59 | 0 | 37 | 249 |
| biz_score_set | 59 | 0 | 75 | 644 |
| biz_model_run | 57 | 1 | 90 | 550 |
| biz_assumptions_get | 52 | 0 | 101 | 569 |
| biz_score_rubric | 49 | 0 | 6 | 43 |
| biz_idea_update | 47 | 0 | 40 | 593 |
| biz_decision_log | 40 | 0 | 41 | 320 |
| biz_framing_show | 40 | 0 | 94 | 418 |
| memory_save | 40 | 0 | 44 | 240 |
| routine_mark | 39 | 0 | 74 | 580 |
| biz_job_check | 38 | 0 | 10 | 67 |
| run_log_finish | 30 | 0 | 41 | 216 |
| biz_idea_save | 28 | 0 | 18 | 114 |
| biz_improvement_save | 28 | 3 | 85 | 778 |
| biz_morph_build | 24 | 2 | 635 | 1744 |
| biz_variants_save | 24 | 2 | 148 | 873 |
| biz_framing_start | 22 | 0 | 111 | 498 |
| biz_variants_score | 22 | 0 | 374 | 1259 |
| bot_proposal_add | 22 | 0 | 77 | 215 |
| biz_framing_choose | 21 | 0 | 436 | 3944 |
| app_reviews | 19 | 0 | 687 | 6992 |
| run_log_start | 19 | 1 | 85 | 611 |
| bot_proposal_list | 16 | 0 | 212 | 642 |
| biz_ideas_intake | 12 | 0 | 369 | 952 |
| memory_search | 11 | 2 | 7526 | 30053 |
| reminders_due | 11 | 0 | 261 | 1405 |
| scout_signals_save | 11 | 0 | 273 | 1018 |
| place_point_save | 10 | 1 | 197 | 1094 |
| scout_run_finish | 10 | 0 | 219 | 500 |
| scout_run_start | 10 | 0 | 1348 | 4191 |
| biz_projection | 9 | 0 | 62 | 396 |
| biz_ideas_list | 8 | 0 | 75 | 331 |
| biz_score_show | 8 | 0 | 91 | 344 |
| usage_snapshot_save | 8 | 2 | 56 | 132 |
| biz_rank | 7 | 0 | 150 | 672 |
| biz_unit_economics | 7 | 0 | 15 | 60 |
| scout_mini_done | 6 | 0 | 125 | 428 |
| biz_assumption_retire | 5 | 3 | 92 | 232 |
| ops_status | 5 | 0 | 31 | 72 |
| test_show | 5 | 0 | 375 | 691 |
| biz_decision_list | 4 | 0 | 95 | 214 |
| biz_shelf | 4 | 0 | 118 | 215 |
| scout_findings | 4 | 0 | 232 | 786 |
| biz_decision_close | 3 | 0 | 607 | 1590 |
| biz_improvement_accept | 3 | 0 | 247 | 355 |
| biz_market_size | 3 | 0 | 4 | 11 |
| biz_rank_sensitivity | 3 | 0 | 228 | 635 |
| heavy_queue_backlog | 3 | 0 | 94 | 124 |
| launch_draft | 3 | 0 | 293 | 658 |
| memory_retire | 3 | 0 | 15 | 25 |
| ping | 3 | 0 | 6 | 9 |
| biz_dropped_pending | 2 | 0 | 654 | 958 |
| bot_proposal_decide | 2 | 0 | 40 | 64 |
| dev_mode_set | 2 | 1 | 176 | 349 |
| field_count_show | 2 | 0 | 46 | 54 |
| heavy_queue_add | 2 | 0 | 222 | 295 |
| heavy_queue_backlog_cancel | 2 | 0 | 19 | 24 |
| memory_review | 2 | 0 | 41 | 58 |
| place_around | 2 | 0 | 678 | 744 |
| scout_action_log | 2 | 0 | 38 | 68 |
| scout_dropped | 2 | 0 | 76 | 117 |
| scout_metrics | 2 | 0 | 324 | 572 |
| self_review_inputs | 2 | 0 | 205 | 211 |
| web_read_stats | 2 | 0 | 133 | 207 |
| biz_dropped_to_idea | 1 | 0 | 252 | 252 |
| biz_idea_list | 1 | 0 | 21 | 21 |
| db_check | 1 | 0 | 141 | 141 |
| launch_show | 1 | 0 | 100 | 100 |
| place_compare | 1 | 0 | 124 | 124 |
| place_points | 1 | 0 | 88 | 88 |
| scout_finding_reject | 1 | 0 | 57 | 57 |
| scout_finding_to_idea | 1 | 0 | 37 | 37 |
| scout_sources_save | 1 | 0 | 383 | 383 |
| scout_theme_next | 1 | 0 | 38 | 38 |
| usage_report | 1 | 0 | 57 | 57 |
