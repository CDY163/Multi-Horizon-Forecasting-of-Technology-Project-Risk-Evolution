# Technology Project Risk Evolution Dataset


## Dataset Overview

- 700 projects across 5 technology domains
- 20 predefined risk categories
- 6 project development stages
- 70,000 risk assessment records and 70,049 directed risk relation records
- Project-level training, validation, and test splits of 490, 105, and 105 projects (70:15:15)

## Files

| File | Description |
| --- | --- |
| `project_metadata.csv` | Project attributes and predefined dataset partitions. |
| `risk_catalog.csv` | Risk category identifiers, names, domains, and definitions. |
| `risk_panel.csv` | Stage-wise project indicators, risk assessments, and next-stage outcome labels. |
| `risk_relations.csv` | Directed inter-risk relations, including relation type, strength, and confidence. |
| `forecast_protocol.csv` | Forecast origin, input stages, target stages, and label alignment rules. |
| `data_dictionary.csv` | Field definitions, data types, units, modeling roles, and allowed values. |

All CSV files use UTF-8 encoding.

## Forecasting Protocol

The forecast origin is fixed at the end of Stage 3. Inputs are restricted to current-stage features and risk relations from Stages 1–3, eligible project metadata, and risk category identifiers. The `next_*` fields and post-origin records must not be used as predictive inputs.

| Horizon | Target stage | Label source in `risk_panel.csv` |
| --- | --- | --- |
| 1 | Stage 4: System Integration | Stage 3 `next_*` fields |
| 2 | Stage 5: Testing and Validation | Stage 4 `next_*` fields |
| 3 | Stage 6: Pilot and Acceptance | Stage 5 `next_*` fields |

Stage 6 is represented through the Stage 5 target fields; no independent Stage 6 current-stage records are included.

## Prediction Tasks and Evaluation

The dataset supports four prediction tasks: risk level (four ordered categories), risk status (six categories), schedule impact (days), and budget impact (%). Event occurrence is derived from the risk status (`materialized`) and is used to determine the eligibility of impact targets, rather than as a separate prediction task.

Missing targets are excluded from the corresponding task-specific evaluation and must not be backfilled. Schedule and budget impacts are evaluated only when `next_event_occurred = 1` and the corresponding impact target is available.

The predefined test partition contains the following valid target counts:

| Outcome | h = 1 | h = 2 | h = 3 |
| --- | ---: | ---: | ---: |
| Risk level | 1,986 | 1,934 | 1,881 |
| Risk status | 2,046 | 1,998 | 1,941 |
| Schedule impact | 318 | 276 | 231 |
| Budget impact | 309 | 268 | 224 |

## Data Access and Usage

Use `project_id` to join project metadata and preserve the predefined project-level partitions. Join risk category definitions using `risk_category_id`. Refer to `forecast_protocol.csv` and `data_dictionary.csv` for detailed field specifications and label handling rules.

The dataset is intended for methodological benchmarking and testing of multi-horizon risk forecasting methods. Reported experimental performance should be established by running the relevant models on the released dataset.
