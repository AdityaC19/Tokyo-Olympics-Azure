# Tokyo 2020 · Olympic Participation and Medal Analytics

**Azure Databricks · PySpark · Azure Data Lake Storage Gen2**

Five competition datasets capture the Tokyo Games from two perspectives — who participated and how delegations ranked. A Databricks notebook reads the raw CSV files from mounted Azure storage, calculates participation shares by discipline, and writes each dataset to a separate output folder.

![Five source datasets enter Azure storage, pass through a PySpark notebook, and return to five transformed CSV folders.](assets/architecture.svg)

## Medal standings

The United States led China by **one gold medal** and **25 total medals**. Japan finished third by golds and fifth by total medals. The source preserves both rankings, allowing the standings to be compared without recalculating tie positions.

![Gold medals by delegation. United States 39, China 38, Japan 27, Great Britain 22, ROC 20.](assets/medals.svg)

## Source datasets

| File | Data rows | Coverage |
|---|---:|---|
| [Athletes](data/Athletes.csv) | 11,085 | Athlete, delegation, and discipline |
| [Coaches](data/Coaches.csv) | 394 | Coaching assignments by event |
| [Teams](data/Teams.csv) | 743 | Team entries by discipline and event |
| [Entries by gender](data/EntriesGender.csv) | 46 | Female, male, and total entries by discipline |
| [Medals](data/Medals.csv) | 93 | Medal counts and delegation rankings |

## Participation analysis

The 46 discipline records contain **11,316 entries**. This is a count of competition entries, distinct from the 11,085 rows in the athlete file. The notebook casts the three entry counts to integers and divides each gender count by its discipline total to calculate participation shares.

## Processing and outputs

The [PySpark notebook](Tokyo%20Olympic%20Transformation.ipynb) reads each dataset separately. Each write replaces its corresponding output folder under `transformed-data/` with a single headered CSV part file. The medal comparison above uses the values in the repository’s source CSV.

## Reference

[Tokyo Olympics Azure Data Engineering Project](https://www.youtube.com/watch?v=IaA9YNlg5hM)
