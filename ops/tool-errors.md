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
| biz_assumption_set | 278 | 13 | 56 | 1692 |
| market_fact_link | 234 | 0 | 17 | 248 |
| market_fact_save | 198 | 1 | 32 | 562 |
| web_read | 135 | 0 | 6263 | 18303 |
| settings_get | 52 | 0 | 97 | 625 |
| biz_sensitivity | 47 | 0 | 22 | 310 |
| biz_idea_get | 46 | 0 | 30 | 222 |
| biz_score_set | 45 | 0 | 72 | 644 |
| biz_model_run | 42 | 1 | 94 | 550 |
| market_fact_search | 41 | 0 | 290 | 1935 |
| heavy_queue_next | 37 | 0 | 56 | 1085 |
| biz_idea_update | 36 | 0 | 28 | 117 |
| biz_assumptions_get | 34 | 0 | 103 | 569 |
| biz_framing_show | 34 | 0 | 104 | 418 |
| biz_score_rubric | 34 | 0 | 7 | 43 |
| biz_decision_log | 30 | 0 | 41 | 320 |
| biz_job_check | 30 | 0 | 12 | 67 |
| biz_idea_save | 28 | 0 | 18 | 114 |
| routine_mark | 27 | 0 | 84 | 580 |
| memory_save | 24 | 0 | 34 | 172 |
| biz_improvement_save | 22 | 2 | 55 | 216 |
| run_log_finish | 22 | 0 | 32 | 216 |
| biz_morph_build | 19 | 2 | 586 | 1744 |
| biz_variants_save | 19 | 2 | 140 | 873 |
| scout_candidate_save | 18 | 1 | 386 | 4324 |
| biz_framing_start | 17 | 0 | 101 | 498 |
| biz_variants_score | 17 | 0 | 349 | 1259 |
| scout_duplicate_check | 17 | 0 | 284 | 1195 |
| biz_framing_choose | 16 | 0 | 251 | 992 |
| bot_proposal_add | 15 | 0 | 78 | 215 |
| run_log_start | 12 | 1 | 69 | 236 |
| memory_search | 10 | 2 | 8252 | 30053 |
| bot_proposal_list | 9 | 0 | 150 | 312 |
| biz_ideas_intake | 8 | 0 | 451 | 952 |
| usage_snapshot_save | 8 | 2 | 56 | 132 |
| biz_ideas_list | 6 | 0 | 97 | 331 |
| app_reviews | 5 | 0 | 367 | 793 |
| biz_assumption_retire | 5 | 3 | 92 | 232 |
| biz_rank | 4 | 0 | 59 | 96 |
| ops_status | 4 | 0 | 27 | 72 |
| reminders_due | 4 | 0 | 444 | 1405 |
| scout_mini_done | 4 | 0 | 150 | 428 |
| biz_projection | 3 | 0 | 140 | 396 |
| biz_shelf | 3 | 0 | 137 | 215 |
| ping | 3 | 0 | 6 | 9 |
| scout_findings | 3 | 0 | 47 | 58 |
| scout_run_finish | 3 | 0 | 300 | 500 |
| scout_run_start | 3 | 0 | 805 | 1287 |
| scout_signals_save | 3 | 0 | 449 | 1018 |
| biz_decision_close | 2 | 0 | 819 | 1590 |
| biz_decision_list | 2 | 0 | 61 | 77 |
| biz_score_show | 2 | 0 | 136 | 251 |
| biz_unit_economics | 2 | 0 | 51 | 60 |
| bot_proposal_decide | 2 | 0 | 40 | 64 |
| dev_mode_set | 2 | 1 | 176 | 349 |
| heavy_queue_add | 2 | 0 | 222 | 295 |
| heavy_queue_backlog | 2 | 0 | 80 | 110 |
| scout_action_log | 2 | 0 | 38 | 68 |
| biz_dropped_pending | 1 | 0 | 351 | 351 |
| biz_dropped_to_idea | 1 | 0 | 252 | 252 |
| biz_idea_list | 1 | 0 | 21 | 21 |
| biz_improvement_accept | 1 | 0 | 355 | 355 |
| biz_rank_sensitivity | 1 | 0 | 22 | 22 |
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
