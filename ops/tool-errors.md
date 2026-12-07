# Ошибки инструментов за 14 дн.

Код и шаблон сообщения; значения не публикуются (метки в фигурных скобках — выражения из кода). `legacy` — ошибки до кодов, `uncoded` — ошибка SDK без кода, `unexpected` — исключение (только тип), `S…` — сообщение из готовой строки (указано место в коде).

| инструмент | код | шаблон | раз | последний |
|---|---|---|---|---|
| biz_assumption_set | Sda50d9 | (текст из готовой строки) AssumptionRepository.cs:276 | 8 | 2026-12-06 20:47 |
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
| biz_assumption_set | 280 | 13 | 56 | 1692 |
| market_fact_link | 244 | 0 | 18 | 248 |
| market_fact_save | 208 | 1 | 38 | 562 |
| web_read | 163 | 0 | 6103 | 18303 |
| heavy_queue_next | 60 | 0 | 51 | 1085 |
| settings_get | 54 | 0 | 102 | 625 |
| biz_sensitivity | 53 | 0 | 21 | 310 |
| biz_idea_get | 48 | 0 | 34 | 249 |
| biz_score_set | 47 | 0 | 71 | 644 |
| biz_model_run | 45 | 1 | 92 | 550 |
| market_fact_search | 45 | 0 | 303 | 1935 |
| biz_framing_show | 37 | 0 | 97 | 418 |
| biz_assumptions_get | 36 | 0 | 104 | 569 |
| biz_idea_update | 36 | 0 | 28 | 117 |
| biz_score_rubric | 36 | 0 | 6 | 43 |
| biz_decision_log | 32 | 0 | 42 | 320 |
| biz_job_check | 30 | 0 | 12 | 67 |
| biz_idea_save | 28 | 0 | 18 | 114 |
| memory_save | 27 | 0 | 40 | 240 |
| routine_mark | 27 | 0 | 84 | 580 |
| scout_candidate_save | 24 | 1 | 302 | 4324 |
| biz_improvement_save | 23 | 2 | 87 | 778 |
| run_log_finish | 23 | 0 | 34 | 216 |
| scout_duplicate_check | 23 | 0 | 237 | 1195 |
| biz_morph_build | 19 | 2 | 586 | 1744 |
| biz_variants_save | 19 | 2 | 140 | 873 |
| biz_framing_start | 17 | 0 | 101 | 498 |
| biz_variants_score | 17 | 0 | 349 | 1259 |
| biz_framing_choose | 16 | 0 | 251 | 992 |
| bot_proposal_add | 16 | 0 | 78 | 215 |
| run_log_start | 13 | 1 | 65 | 236 |
| bot_proposal_list | 10 | 0 | 145 | 312 |
| memory_search | 10 | 2 | 8252 | 30053 |
| biz_ideas_intake | 8 | 0 | 451 | 952 |
| biz_projection | 8 | 0 | 54 | 396 |
| usage_snapshot_save | 8 | 2 | 56 | 132 |
| app_reviews | 6 | 0 | 372 | 793 |
| biz_ideas_list | 6 | 0 | 97 | 331 |
| biz_unit_economics | 6 | 0 | 17 | 60 |
| biz_assumption_retire | 5 | 3 | 92 | 232 |
| biz_rank | 5 | 0 | 182 | 672 |
| reminders_due | 5 | 0 | 367 | 1405 |
| biz_score_show | 4 | 0 | 165 | 344 |
| biz_shelf | 4 | 0 | 118 | 215 |
| ops_status | 4 | 0 | 27 | 72 |
| scout_mini_done | 4 | 0 | 150 | 428 |
| scout_run_finish | 4 | 0 | 260 | 500 |
| scout_run_start | 4 | 0 | 727 | 1287 |
| scout_signals_save | 4 | 0 | 365 | 1018 |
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
