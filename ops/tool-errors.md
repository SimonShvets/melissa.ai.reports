# Ошибки инструментов за 14 дн.

Код и шаблон сообщения; значения не публикуются (метки в фигурных скобках — выражения из кода). `legacy` — ошибки до кодов, `uncoded` — ошибка SDK без кода, `unexpected` — исключение (только тип), `S…` — сообщение из готовой строки (указано место в коде).

| инструмент | код | шаблон | раз | последний |
|---|---|---|---|---|
| biz_assumption_set | legacy |  | 3 | 2026-12-04 02:39 |
| biz_assumption_retire | V7ff41e | У идеи #{ideaId} нет активного допущения {k}. | 2 | 2026-12-05 12:28 |
| memory_search | legacy |  | 2 | 2026-12-01 14:59 |
| usage_snapshot_save | legacy |  | 2 | 2026-12-03 12:35 |
| biz_assumption_retire | S8205c1 | (текст из готовой строки) AssumptionRepository.cs:175 | 1 | 2026-12-05 13:01 |
| biz_assumption_set | V7acb06 | kind: {string.JoinAssumptionKinds.All}. | 1 | 2026-12-05 12:28 |
| biz_model_run | S4ab563 | (текст из готовой строки) AssumptionTools.cs:158 | 1 | 2026-12-05 12:28 |
| biz_morph_build | legacy |  | 1 | 2026-12-04 15:31 |
| biz_variants_save | S270e43 | (текст из готовой строки) FramingRepository.cs:290 | 1 | 2026-12-05 12:39 |
| dev_mode_set | unexpected | ArgumentException | 1 | 2026-12-05 12:33 |
| run_log_start | Sbbed22 | (текст из готовой строки) OpsRepository.cs:225 | 1 | 2026-12-05 12:33 |

## Вызовы за 14 дн.

| инструмент | вызовов | ошибок | среднее, мс | максимум, мс |
|---|---|---|---|---|
| biz_assumption_set | 115 | 4 | 93 | 1692 |
| market_fact_link | 90 | 0 | 27 | 248 |
| market_fact_save | 76 | 0 | 56 | 562 |
| settings_get | 47 | 0 | 105 | 625 |
| biz_score_set | 30 | 0 | 86 | 644 |
| biz_idea_get | 28 | 0 | 36 | 213 |
| biz_idea_save | 28 | 0 | 18 | 114 |
| web_read | 28 | 0 | 7162 | 18303 |
| routine_mark | 26 | 0 | 85 | 580 |
| biz_idea_update | 24 | 0 | 34 | 117 |
| market_fact_search | 22 | 0 | 466 | 1935 |
| biz_framing_show | 21 | 0 | 140 | 418 |
| memory_save | 20 | 0 | 37 | 172 |
| biz_model_run | 18 | 1 | 119 | 476 |
| biz_sensitivity | 18 | 0 | 38 | 310 |
| biz_score_rubric | 17 | 0 | 10 | 41 |
| biz_assumptions_get | 16 | 0 | 191 | 569 |
| biz_job_check | 13 | 0 | 24 | 67 |
| bot_proposal_add | 13 | 0 | 85 | 215 |
| biz_decision_log | 11 | 0 | 87 | 320 |
| scout_candidate_save | 10 | 0 | 654 | 4324 |
| scout_duplicate_check | 10 | 0 | 392 | 1195 |
| memory_search | 9 | 2 | 9154 | 30053 |
| biz_morph_build | 8 | 1 | 1123 | 1744 |
| biz_variants_save | 8 | 1 | 274 | 873 |
| usage_snapshot_save | 8 | 2 | 56 | 132 |
| biz_framing_start | 7 | 0 | 201 | 498 |
| biz_variants_score | 7 | 0 | 639 | 1259 |
| run_log_finish | 7 | 0 | 79 | 216 |
| biz_framing_choose | 6 | 0 | 286 | 535 |
| biz_improvement_save | 6 | 0 | 101 | 153 |
| bot_proposal_list | 6 | 0 | 124 | 312 |
| run_log_start | 6 | 1 | 128 | 236 |
| biz_assumption_retire | 5 | 3 | 92 | 232 |
| biz_ideas_list | 5 | 0 | 106 | 331 |
| heavy_queue_next | 5 | 0 | 302 | 1085 |
| biz_ideas_intake | 4 | 0 | 725 | 952 |
| app_reviews | 3 | 0 | 480 | 793 |
| biz_projection | 3 | 0 | 140 | 396 |
| biz_rank | 3 | 0 | 64 | 96 |
| ping | 3 | 0 | 6 | 9 |
| reminders_due | 3 | 0 | 575 | 1405 |
| scout_mini_done | 3 | 0 | 191 | 428 |
| biz_decision_close | 2 | 0 | 819 | 1590 |
| biz_decision_list | 2 | 0 | 61 | 77 |
| biz_score_show | 2 | 0 | 136 | 251 |
| biz_unit_economics | 2 | 0 | 51 | 60 |
| bot_proposal_decide | 2 | 0 | 40 | 64 |
| dev_mode_set | 2 | 1 | 176 | 349 |
| heavy_queue_add | 2 | 0 | 222 | 295 |
| scout_action_log | 2 | 0 | 38 | 68 |
| scout_findings | 2 | 0 | 42 | 52 |
| scout_run_finish | 2 | 0 | 381 | 500 |
| scout_run_start | 2 | 0 | 1035 | 1287 |
| scout_signals_save | 2 | 0 | 654 | 1018 |
| biz_dropped_to_idea | 1 | 0 | 252 | 252 |
| biz_idea_list | 1 | 0 | 21 | 21 |
| biz_improvement_accept | 1 | 0 | 355 | 355 |
| biz_shelf | 1 | 0 | 215 | 215 |
| db_check | 1 | 0 | 141 | 141 |
| ops_status | 1 | 0 | 72 | 72 |
| scout_finding_reject | 1 | 0 | 57 | 57 |
| scout_finding_to_idea | 1 | 0 | 37 | 37 |
| scout_sources_save | 1 | 0 | 383 | 383 |
| scout_theme_next | 1 | 0 | 38 | 38 |
| self_review_inputs | 1 | 0 | 211 | 211 |
| usage_report | 1 | 0 | 57 | 57 |
