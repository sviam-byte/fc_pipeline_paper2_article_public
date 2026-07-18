# Результаты и связь с утверждениями статьи

Все файлы агрегированы. Subject-level identifiers, OOF scores и временные ряды не включены.

| Раздел статьи | Лицензированный вывод | Основные таблицы |
| --- | --- | --- |
| 2.2–2.4 | Состав когорт, диагностический охват, препараты и протоколы описаны для фактически использованных выборок | [`cohorts/`](cohorts/) |
| 3.1 | Внутрикогортные AUC показаны описательно; диапазон seed не является ДИ | [`article/within_auc_cells.csv`](article/within_auc_cells.csv) |
| 3.2 | После participant-level seed averaging часть 168 transfer-ячеек проходит target-label null | [`article/transfer_participant_averaged_168.csv`](article/transfer_participant_averaged_168.csv), [`article/transfer_permutation_summary.json`](article/transfer_permutation_summary.json), [`article/transfer_monte_carlo_batch_comparison.csv`](article/transfer_monte_carlo_batch_comparison.csv) |
| 3.3 | Pooled CV и leave-dataset-out дают разные оценки, но matched-size контроль отсутствует | [`article/c06_summary.csv`](article/c06_summary.csv) |
| 3.4 | Dataset identity предсказывается внутри HC и clinical strata | [`article/domain_summary.csv`](article/domain_summary.csv) |
| 3.5 | Dataset-associated variance fraction описательно выше diagnosis-associated | [`article/transfer_geometry_summary.csv`](article/transfer_geometry_summary.csv) |
| 3.6 | Ни одна определённая edge-set pair не превышает условный set-size baseline после BH/BY | [`article/jaccard_chance_corrected.csv`](article/jaccard_chance_corrected.csv) |
| 3.7 | Motion содержит диагностическую информацию в COBRE/UCLA; это не полный motion-controlled transfer | [`article/motion_summary.csv`](article/motion_summary.csv) |
| 3.8 | В UCLA/BASC-12 результат чувствителен к метрике связности | [`article/metric_summary.csv`](article/metric_summary.csv), [`article/metric_paired_differences.csv`](article/metric_paired_differences.csv), [`article/metric_validation_report.json`](article/metric_validation_report.json) |

BASC-12 reference-comparison tables included in this public repository are aggregate-only artifacts.

Сохранённый контрольный отчёт: [`scale12_frozen_compare.md`](scale12_frozen_compare.md) и его [машинная CSV-версия](scale12_frozen_compare.csv). Все 15 сопоставленных таблиц имеют статус `MATCH` с нулём missing/extra rows и нулём numeric/categorical violations.
