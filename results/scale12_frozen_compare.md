# BASC-12 frozen comparison

Overall status: **REPRODUCED_AGAINST_FROZEN**

Tolerance: `atol=1e-12`, `rtol=1e-10`, paired NaNs equal.

Row order is ignored after semantic-key alignment. Only `scale_output_dir` is normalized.

| Table | Status | Reference rows | Actual rows | Missing | Extra | Numeric violations | Categorical violations |
|---|---:|---:|---:|---:|---:|---:|---:|
| transfer_ladder.csv | MATCH | 126 | 126 | 0 | 0 | 0 | 0 |
| within_ladder.csv | MATCH | 63 | 63 | 0 | 0 | 0 | 0 |
| transfer_ladder_controls.csv | MATCH | 126 | 126 | 0 | 0 | 0 | 0 |
| portability_summary.csv | MATCH | 42 | 42 | 0 | 0 | 0 | 0 |
| representation_rank_transfer.csv | MATCH | 42 | 42 | 0 | 0 | 0 | 0 |
| representation_rank_within.csv | MATCH | 21 | 21 | 0 | 0 | 0 | 0 |
| compression_baseline_summary.csv | MATCH | 6 | 6 | 0 | 0 | 0 | 0 |
| transfer_decomposition_summary.csv | MATCH | 6 | 6 | 0 | 0 | 0 | 0 |
| transfer_decomposition_control_gated.csv | MATCH | 6 | 6 | 0 | 0 | 0 | 0 |
| transfer_ladder_control_summary.csv | MATCH | 42 | 42 | 0 | 0 | 0 | 0 |
| transfer_ladder_label_permutation_delta.csv | MATCH | 42 | 42 | 0 | 0 | 0 | 0 |
| transfer_auc_subject_bootstrap_ci.csv | MATCH | 126 | 126 | 0 | 0 | 0 | 0 |
| transfer_control_auc_subject_bootstrap_ci.csv | MATCH | 126 | 126 | 0 | 0 | 0 | 0 |
| transfer_auc_ci_summary.csv | MATCH | 42 | 42 | 0 | 0 | 0 | 0 |
| control_auc_ci_summary.csv | MATCH | 42 | 42 | 0 | 0 | 0 | 0 |

Figure regeneration: `completed_not_comparable_to_multiscale_frozen`.
