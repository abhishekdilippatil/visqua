# Data provenance and licensing

This repository contains the VisQuA dashboard code and a **synthetic demo
dataset**. It does **not** contain the original survey data.

## Original dataset

| | |
|---|---|
| Title | Survey on cybersecurity education and awareness |
| Institution | Jönköping University, Sweden |
| Authors | Kävrestad, Fallatah et al. (2023) |
| Respondents | 2,252 |
| Contents | Multiple-choice, Likert-scale, ranking and free-text answers |
| Rights | Owned by the original authors / Jönköping University |

The dataset was used during the VisQuA university project at
Bauhaus-Universität Weimar (Winter Semester 2025/26), under the terms agreed
with the dataset provider. Those terms — not this repository's Apache-2.0
license — govern the data.

**The original data is not redistributed here.** All raw and intermediate files
(`raw_data.*`, `Cleaned_data.xlsx`, `analysis_data.xlsx`, `survey_outline.docx`,
metadata files, etc.) have been removed. If you want to run the dashboard on the
real data, obtain it from the original authors under their terms and place it at
the path the app loads. Do not commit it to a public repository.

## Demo data (what is published)

`src/data/Cleaned_data_trimmed.csv` is **fully synthetic**. The filename is kept
the same as the original so that no application code changes are required.

- Included directly in the repository as a static sample file.
- Same column schema and value domains as the dashboard expects.
- Contains no real respondents, no real answers and no derived personal data.
- Clearly labelled as synthetic on the dashboard itself.

## Using the real dataset locally

The dashboard reads a CSV whose **first row is the column header** and whose
**second row is a human-readable label row** (used for tooltips), followed by
the responses. To use the original data locally, place it at:

```
src/data/Cleaned_data_trimmed.csv
```

and make sure it is not committed (see `.gitignore`).

## Trademarks / attribution

The dashboard cites the dataset authors in the README. No endorsement by
Jönköping University or the dataset authors is implied.
