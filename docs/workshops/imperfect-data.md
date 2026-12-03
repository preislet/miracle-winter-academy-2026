# Working with imperfect data: curation, imputation and statistics in practice

<div class="session-meta" markdown>
:material-calendar: Thursday 3 Dec, 10:20–12:20
:material-account-group: <span class="pill all">All participants</span>
:material-laptop: Practical

:material-human-male-board: John Jacobs, Costa Bachas
</div>

Real clinical datasets are messy: inconsistent coding, typos, duplicated patients and missing
values. In this practical you curate synthetic, deliberately uncurated leukaemia datasets, impute
missing values and see how these choices change the statistical results. It follows the morning
lecture *Selected topics from statistics*.

## Learning goals

- Recognise typical data-quality problems in clinical datasets
- Curate an unstructured dataset in Excel, and see how a dedicated curation tool
  (LogiqSuite/LogiqAnalytics) handles structured data
- Understand types of missingness and apply simple imputation methods
- See how curation and imputation choices affect downstream statistical conclusions

## What we will do

1. **Short introduction:** data quality, curation principles and types of missing data.
2. **Curation in Excel:** clean an unstructured synthetic dataset (units, codes, dates, duplicates)
   and document every change.
3. **Demonstration of curation in LogiqSuite / LogiqAnalytics:** the instructor shows the same
   task on structured data in a dedicated curation environment.
4. **Imputation:** compare complete-case analysis with simple and model-based imputation.
5. **Statistics in practice:** run the same analysis on the different versions of the data and
   discuss how much the conclusions change.

## Materials

- Synthetic dataset: [`synthetic patients07a.xlsx`](https://github.com/rse-cuni/training-materials/raw/main/Miracle-Winter-Academy/miracle-imperfect-data/synthetic%20patients07a.xlsx)
  (sheets *Patient* and *Sample*; simulated patients, not real data), also in
  `Miracle-Winter-Academy/miracle-imperfect-data` in the
  [course materials repository](https://github.com/rse-cuni/training-materials/tree/main/Miracle-Winter-Academy/miracle-imperfect-data)
