# DIQA Evaluation Datasets

The datasets used to evaluate DIQA (Data Integrity & Quality Assistant), an LLM-powered system that detects
and corrects data quality errors in tabular data.

The evaluation uses three public benchmark tables, Hospital, Flights and Tax, each in three versions: the
original dirty file, and two copies of the clean file with semantic errors injected at 15% and 30%. That gives
nine configurations in total.

## Contents

| Folder | Version | Rows | Columns | Error cells | Share of cells |
|---|---|---|---|---|---|
| `hospital/` | original dirty | 1,000 | 19 | 509 | 2.68% |
| `hospital_inj15/` | 15% injected | 1,000 | 19 | 1,817 | 9.56% |
| `hospital_inj30/` | 30% injected | 1,000 | 19 | 3,634 | 19.13% |
| `flights/` | original dirty | 2,376 | 6 | 4,920 | 34.51% |
| `flights_inj15/` | 15% injected | 2,376 | 6 | 1,780 | 12.49% |
| `flights_inj30/` | 30% injected | 2,376 | 6 | 3,565 | 25.01% |
| `tax-50k/` | original dirty | 50,000 | 15 | 6,937 | 0.92% |
| `tax_50k_inj15/` | 15% injected | 50,000 | 15 | 90,615 | 12.08% |
| `tax_50k_inj30/` | 30% injected | 50,000 | 15 | 181,231 | 24.16% |

Column counts exclude the `index` column, which only numbers the rows and is never corrupted.

Each folder holds a pair of files with the same rows in the same order:

- `<name>_dirty.csv`: the table with errors, which is the input to the system.
- `<name>_clean.csv`: the same table without errors, which is the ground truth.

## How errors are counted

A cell is an error when its value in the dirty file differs from its value in the clean file, with both read
as text. Precision, recall and F1 are computed cell by cell against this ground truth.

## The original dirty versions

These are the benchmark tables as published, with their original errors. Some cells in the Tax clean file
were corrected where the clean file was provably wrong or wrote the same value differently from the dirty file:

- ZIP codes that had lost their leading zero were padded back to five digits (`1907` becomes `01907`).
- Whole-number tax rates were written with `.0`, like the rest of the column.
- Phone numbers starting with 1, which the North American numbering plan does not allow, were changed to start
  with 2, so the dirty file's numbers starting with 1 now count as errors.

## The injected versions

Each injected version was generated separately from the clean file by a seeded, reproducible script, so no
version was built on top of another. Only semantic errors were injected: errors that need an understanding
of what the columns mean to detect.

**Flights.** The rate is a share of the 11,880 cells in the five columns that may be corrupted (`flight` and
the four scheduled and actual departure and arrival times), with an equal share per column. The row identifier
and the `src` column were never modified, and every injected value already appears in its column. Six error
types:

| Error type | Example |
|---|---|
| Functional-dependency violation | a time that conflicts with the other records of the same flight |
| Conditional-dependency violation | a United flight reported by an American Airlines source |
| Wrong entity reference | a row pointing to another, similar flight |
| Misfielded value | a scheduled time entered as the actual time, or the reverse |
| Reference-frame error | a time in the wrong time zone, or with a.m. and p.m. swapped |
| Denial-constraint violation | a delay or flight duration outside the bounds seen in the clean data |

**Hospital.** `ProviderNumber`, `MeasureCode`, `HospitalType`, `Address2` and `Address3` were never modified.
Eight error types, in equal shares:

| Error type | Example |
|---|---|
| Functional-dependency violation | a hospital name that does not match its provider number |
| Conditional-dependency violation | "heart attack" for a measure code starting with `pn-` (pneumonia) |
| Denial-constraint violation | a sample of "0 patients" next to a reported score |
| Derived-attribute error | a `Stateavg` label that is not the state followed by the measure code |
| Misfielded value | a city written in the county column |
| Reference violation | a county that does not belong to the row's state |
| Synonym | "for-profit" written for "proprietary" |
| Disguised missing value | the column's most common value written over the true value |

Four guards limited the injection: at most 2 errors per row at 15% (4 at 30%), at most 40% of an entity's
values changed so the true value stays the majority, only entities with at least 3 rows, and no error type
above 35% of all injections.

**Tax.** Only `gender` and `phone` were never modified. Six error types:

| Error type | Example |
|---|---|
| Functional-dependency violation (key) | an area code that no longer matches its state |
| Functional-dependency violation (dependent) | a state that no longer matches its ZIP code or area code |
| Conditional-dependency violation (constant) | a single exemption given to a married person |
| Conditional-dependency violation (variable) | a child exemption that breaks the exemption table |
| Denial-constraint violation | a tax rate that breaks the rule that the rate rises with salary |
| Misfielded value | a last name taken from another person |

## Sources

Hospital, Flights and Tax are standard data cleaning benchmarks, used here in the versions distributed with
the ZeroEC error-correction study [Y. Wu, C. Yang, M. Zhu, X. Miao, W. Ni, M. Xi, X. Zhao, and J. Yin, "A Zero-Training Error Correction System with Large Language Models," in 2025 IEEE 41st International Conference on Data Engineering (ICDE), 2025, doi: 10.1109/ICDE65448.2025.00221.]. The injected versions and the Tax clean-file corrections were made
for this project.
