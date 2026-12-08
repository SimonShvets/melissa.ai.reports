# Ошибки инструментов за 14 дн.

Код и шаблон сообщения; значения не публикуются (метки в фигурных скобках — выражения из кода). `legacy` — ошибки до кодов, `uncoded` — ошибка SDK без кода, `unexpected` — исключение (только тип), `S…` — сообщение из готовой строки (указано место в коде).

| инструмент | код | шаблон | раз | последний |
|---|---|---|---|---|
| biz_assumption_set | Sda50d9 | (текст из готовой строки) AssumptionRepository.cs:276 | 11 | 2026-12-08 19:16 |
| biz_assumption_set | legacy |  | 3 | 2026-12-04 02:39 |
| biz_assumption_retire | V7ff41e | У идеи #{ideaId} нет активного допущения {k}. | 2 | 2026-12-05 12:28 |
| biz_variants_save | S270e43 | (текст из готовой строки) FramingRepository.cs:290 | 2 | 2026-12-06 13:06 |
| memory_search | legacy |  | 2 | 2026-12-01 14:59 |
| usage_snapshot_save | legacy |  | 2 | 2026-12-03 12:35 |
| biz_assumption_retire | S8205c1 | (текст из готовой строки) AssumptionRepository.cs:175 | 1 | 2026-12-05 13:01 |
| biz_assumption_set | S6c1307 | (текст из готовой строки) AssumptionRepository.cs:115 | 1 | 2026-12-06 02:40 |
| biz_assumption_set | V7acb06 | kind: {string.JoinAssumptionKinds.All}. | 1 | 2026-12-05 12:28 |
| biz_improvement_save | V4da748 | {Wherecriterion_changes}: должен менять целевой критерий {target}. | 1 | 2026-12-06 11:51 |
| biz_improvement_save | Vbb4d49 | {Wherecriterion_changes}: от 1 до {MaxCriterionChanges} критериев. | 1 | 2026-12-06 18:57 |
| biz_model_run | S4ab563 | (текст из готовой строки) AssumptionTools.cs:158 | 1 | 2026-12-05 12:28 |
| biz_morph_build | legacy |  | 1 | 2026-12-04 15:31 |
| biz_morph_build | V4686c8 | {name}: одно из {string.Joinallowed}; получено «{value}». | 1 | 2026-12-06 02:35 |
| dev_mode_set | unexpected | ArgumentException | 1 | 2026-12-05 12:33 |
| market_fact_save | Vda71fc | {name}: не длиннее {max} символов. | 1 | 2026-12-06 17:33 |
| run_log_start | Sbbed22 | (текст из готовой строки) OpsRepository.cs:225 | 1 | 2026-12-05 12:33 |
| scout_candidate_save | S6894fa | (текст из готовой строки) ScoutRepository.cs:277 | 1 | 2026-12-06 02:34 |

## Вызовы за 14 дн.

| инструмент | вызовов | ошибок | среднее, мс | максимум, мс |
|---|---|---|---|---|
| biz_assumption_set | 292 | 16 | 55 | 1692 |
| market_fact_link | 261 | 0 | 18 | 248 |
| market_fact_save | 225 | 1 | 37 | 562 |
| web_read | 197 | 0 | 5980 | 18303 |
| heavy_queue_next | 84 | 0 | 52 | 1085 |
| settings_get | 57 | 0 | 97 | 625 |
| biz_sensitivity | 55 | 0 | 33 | 381 |
| biz_score_set | 50 | 0 | 70 | 644 |
| biz_idea_get | 49 | 0 | 34 | 249 |
| biz_model_run | 46 | 1 | 93 | 550 |
| market_fact_search | 46 | 0 | 298 | 1935 |
| biz_idea_update | 40 | 0 | 27 | 117 |
| biz_framing_show | 39 | 0 | 95 | 418 |
| biz_score_rubric | 38 | 0 | 6 | 43 |
| biz_assumptions_get | 37 | 0 | 102 | 569 |
| biz_decision_log | 33 | 0 | 45 | 320 |
| biz_job_check | 33 | 0 | 11 | 67 |
| memory_save | 31 | 0 | 42 | 240 |
| scout_duplicate_check | 31 | 0 | 237 | 1195 |
| scout_candidate_save | 30 | 1 | 261 | 4324 |
| biz_idea_save | 28 | 0 | 18 | 114 |
| routine_mark | 27 | 0 | 84 | 580 |
| biz_improvement_save | 24 | 2 | 85 | 778 |
| run_log_finish | 24 | 0 | 36 | 216 |
| biz_morph_build | 20 | 2 | 568 | 1744 |
| biz_variants_save | 20 | 2 | 142 | 873 |
| biz_framing_start | 18 | 0 | 100 | 498 |
| biz_variants_score | 18 | 0 | 361 | 1259 |
| biz_framing_choose | 17 | 0 | 263 | 992 |
| bot_proposal_add | 16 | 0 | 78 | 215 |
| run_log_start | 14 | 1 | 104 | 611 |
| biz_ideas_intake | 10 | 0 | 389 | 952 |
| bot_proposal_list | 10 | 0 | 145 | 312 |
| memory_search | 10 | 2 | 8252 | 30053 |
| biz_projection | 9 | 0 | 62 | 396 |
| usage_snapshot_save | 8 | 2 | 56 | 132 |
| biz_ideas_list | 7 | 0 | 84 | 331 |
| biz_unit_economics | 7 | 0 | 15 | 60 |
| app_reviews | 6 | 0 | 372 | 793 |
| biz_score_show | 6 | 0 | 114 | 344 |
| reminders_due | 6 | 0 | 307 | 1405 |
| scout_signals_save | 6 | 0 | 309 | 1018 |
| biz_assumption_retire | 5 | 3 | 92 | 232 |
| biz_rank | 5 | 0 | 182 | 672 |
| scout_run_finish | 5 | 0 | 224 | 500 |
| scout_run_start | 5 | 0 | 862 | 1401 |
| biz_shelf | 4 | 0 | 118 | 215 |
| ops_status | 4 | 0 | 27 | 72 |
| scout_mini_done | 4 | 0 | 150 | 428 |
| biz_decision_close | 3 | 0 | 607 | 1590 |
| biz_decision_list | 3 | 0 | 112 | 214 |
| ping | 3 | 0 | 6 | 9 |
| scout_findings | 3 | 0 | 47 | 58 |
| biz_improvement_accept | 2 | 0 | 222 | 355 |
| biz_rank_sensitivity | 2 | 0 | 328 | 635 |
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
| usage_report | 1 | 0 | 57 | 57 |
| web_read_stats | 1 | 0 | 207 | 207 |
