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
| run_log_start | Sbbed22 | (текст из готовой строки) OpsRepository.cs:225 | 1 | 2026-12-05 12:33 |
| scout_candidate_save | S6894fa | (текст из готовой строки) ScoutRepository.cs:277 | 1 | 2026-12-06 02:34 |

## Вызовы за 14 дн.

| инструмент | вызовов | ошибок | среднее, мс | максимум, мс |
|---|---|---|---|---|
| biz_assumption_set | 337 | 16 | 62 | 1692 |
| market_fact_link | 296 | 0 | 20 | 248 |
| market_fact_save | 249 | 2 | 37 | 562 |
| web_read | 239 | 0 | 5952 | 18465 |
| heavy_queue_next | 154 | 0 | 46 | 1085 |
| settings_get | 67 | 0 | 96 | 625 |
| biz_sensitivity | 59 | 0 | 34 | 381 |
| biz_score_set | 58 | 0 | 74 | 644 |
| biz_idea_get | 55 | 0 | 32 | 249 |
| market_fact_search | 55 | 0 | 268 | 1935 |
| biz_model_run | 51 | 1 | 90 | 550 |
| scout_candidate_save | 48 | 1 | 209 | 4324 |
| scout_duplicate_check | 47 | 0 | 248 | 1195 |
| biz_score_rubric | 46 | 0 | 5 | 43 |
| biz_idea_update | 45 | 0 | 41 | 593 |
| biz_assumptions_get | 43 | 0 | 102 | 569 |
| biz_decision_log | 40 | 0 | 41 | 320 |
| biz_framing_show | 40 | 0 | 94 | 418 |
| biz_job_check | 38 | 0 | 10 | 67 |
| memory_save | 34 | 0 | 44 | 240 |
| routine_mark | 30 | 0 | 83 | 580 |
| biz_idea_save | 28 | 0 | 18 | 114 |
| biz_improvement_save | 27 | 3 | 81 | 778 |
| run_log_finish | 27 | 0 | 41 | 216 |
| biz_morph_build | 23 | 2 | 637 | 1744 |
| biz_variants_save | 23 | 2 | 145 | 873 |
| biz_framing_start | 21 | 0 | 111 | 498 |
| biz_variants_score | 21 | 0 | 367 | 1259 |
| biz_framing_choose | 20 | 0 | 451 | 3944 |
| run_log_start | 17 | 1 | 91 | 611 |
| bot_proposal_add | 16 | 0 | 78 | 215 |
| app_reviews | 15 | 0 | 802 | 6992 |
| biz_ideas_intake | 12 | 0 | 369 | 952 |
| bot_proposal_list | 10 | 0 | 145 | 312 |
| memory_search | 10 | 2 | 8252 | 30053 |
| biz_projection | 9 | 0 | 62 | 396 |
| reminders_due | 9 | 0 | 222 | 1405 |
| scout_signals_save | 9 | 0 | 312 | 1018 |
| biz_ideas_list | 8 | 0 | 75 | 331 |
| biz_score_show | 8 | 0 | 91 | 344 |
| scout_run_finish | 8 | 0 | 227 | 500 |
| scout_run_start | 8 | 0 | 1540 | 4191 |
| usage_snapshot_save | 8 | 2 | 56 | 132 |
| biz_rank | 7 | 0 | 150 | 672 |
| biz_unit_economics | 7 | 0 | 15 | 60 |
| biz_assumption_retire | 5 | 3 | 92 | 232 |
| scout_mini_done | 5 | 0 | 144 | 428 |
| biz_shelf | 4 | 0 | 118 | 215 |
| ops_status | 4 | 0 | 27 | 72 |
| biz_decision_close | 3 | 0 | 607 | 1590 |
| biz_decision_list | 3 | 0 | 112 | 214 |
| biz_improvement_accept | 3 | 0 | 247 | 355 |
| biz_rank_sensitivity | 3 | 0 | 228 | 635 |
| ping | 3 | 0 | 6 | 9 |
| scout_findings | 3 | 0 | 47 | 58 |
| bot_proposal_decide | 2 | 0 | 40 | 64 |
| dev_mode_set | 2 | 1 | 176 | 349 |
| heavy_queue_add | 2 | 0 | 222 | 295 |
| heavy_queue_backlog | 2 | 0 | 80 | 110 |
| scout_action_log | 2 | 0 | 38 | 68 |
| biz_dropped_pending | 1 | 0 | 351 | 351 |
| biz_dropped_to_idea | 1 | 0 | 252 | 252 |
| biz_idea_list | 1 | 0 | 21 | 21 |
| db_check | 1 | 0 | 141 | 141 |
| heavy_queue_backlog_cancel | 1 | 0 | 15 | 15 |
| memory_review | 1 | 0 | 24 | 24 |
| scout_dropped | 1 | 0 | 36 | 36 |
| scout_finding_reject | 1 | 0 | 57 | 57 |
| scout_finding_to_idea | 1 | 0 | 37 | 37 |
| scout_metrics | 1 | 0 | 77 | 77 |
| scout_sources_save | 1 | 0 | 383 | 383 |
| scout_theme_next | 1 | 0 | 38 | 38 |
| self_review_inputs | 1 | 0 | 211 | 211 |
| test_show | 1 | 0 | 530 | 530 |
| usage_report | 1 | 0 | 57 | 57 |
| web_read_stats | 1 | 0 | 207 | 207 |
