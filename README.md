# How often do searches within the same job category miss earlier AI-related job postings?

This repository contains the analysis of U.S. federal agencies’ USAJOBS postings for AI development, evaluation, and governance. It follows the same responsibility within an agency even when the agency advertised it under a different job category (occupational series).

## Study design

One case is one agency advertising one AI responsibility in a calendar year. For each case from 2022 through 2025, the analysis searches the two preceding calendar years. It first searches all occupational series, then checks whether any earlier match appeared in a series the agency used for that responsibility in the focal year. For a 2025 case, for example, both searches cover 2023 and 2024.

Stage 01 draws on 84 monthly files covering January 2019 through December 2025. [USAJOBS source archive, pinned revision](https://huggingface.co/datasets/abigailhaddad/usajobs-scraping/tree/f12796ba036d6a44573330fbc8d2057203370ef3)

## Findings

After source review, 359 of 636 cases (56.4%) had earlier recruitment in at least one occupational series. A search limited to the focal-year series found 303 of the 636 cases (47.6%). In the remaining 56 repeat cases, every earlier posting for that responsibility appeared in another series. The restricted search therefore missed **56 of 359 repeat cases (15.6%)**. Adding the seven series used by Wirtschafter (2026) recovered 38 of those 56 cases. [Wirtschafter’s report](https://www.brookings.edu/articles/assessing-the-state-of-ai-adoption-across-the-federal-government/)

## Running the notebooks

Download or clone the repository and keep the numbered folders together. In **each notebook you run**, find `ROOT_DIR` near the top and replace the example path with the absolute path to your repository folder. It is the folder containing `01_USAJOBS_Raw_Data_Construct/` through `06_Announcement_Review_and_Results/`.

```python
ROOT_DIR = Path("/path/to/federal-ai-recruitment-history")
```

If you use Google Colab with Google Drive, mount Drive first. You can keep the path already in the notebooks if the repository is directly under `MyDrive` with the same folder name.

**To check the human ratings**, open the [human-rating notebook](06_Announcement_Review_and_Results/Code/06_Human_Rating_Agreement.ipynb), set `ROOT_DIR`, and run all cells. It reads the two Excel workbooks in Stage 06’s `Input/` folder and writes `AI_Duties_Human_Agreement.xlsx` to `Output/`. This check runs independently with `pandas` and `openpyxl`. After excluding the worked example (S001), the expected matches are 47 of 59 for development and 54 of 59 each for evaluation and governance.

**To reproduce the before-review counts**, run [Stage 04](04_Prior_Recruitment_Analysis/Code/04_Prior_Recruitment_Analysis.ipynb) followed by [Stage 05](05_Occupational_Series_Comparison/Code/05_Occupational_Series_Comparison.ipynb), using `pandas` and `pyarrow`. Both use the case data already included in Stage 03’s `Output/` folder. The pooled result is 438 cases with earlier recruitment, of which 118 were found only in other series. The [after-review estimates](06_Announcement_Review_and_Results/Output/USAJOBS_Audit_Adjusted_Panels.csv) are provided separately.

**To rebuild from the raw announcements**, follow Stages 01–06 in order. A fresh checkout needs the following setup and inputs:

- **Stage 01:** Create `Input/` and `Output/` inside `01_USAJOBS_Raw_Data_Construct/` before running the download cells. The notebook uses `pandas`, `pyarrow`, `huggingface_hub`, and `tqdm`.
- **Stage 02:** The live classification cells use the `openai` package and the Colab secret `OPENAI_API_KEY`. Wait for each batch to finish before running the cells that process its results.
- **Stages 03 and 06:** Two required review inputs are absent from the current public repository. Stage 03 reads `03_Agency_Responsibility_Cases/Input/USAJOBS_Missing_Occupational_Series_Lookup.csv`. Stage 06 reads `06_Announcement_Review_and_Results/Input/USAJOBS_Cross_Series_Duty_Audit.parquet`. A full rebuild requires these files at those paths.
- **Stage 06:** The AI evaluation robustness cell in the [main results notebook](06_Announcement_Review_and_Results/Code/06_Announcement_Review_and_Results.ipynb) has a separate fallback path. Change its `drive_root = Path(...)` line to `drive_root = ROOT_DIR` so it uses your configured location.

## Analysis stages

| Stage | Purpose |
| --- | --- |
| [01 · USAJOBS Raw Data Construct](01_USAJOBS_Raw_Data_Construct/) | Assemble the monthly USAJOBS announcements. |
| [02 · AI Responsibility Classification](02_AI_Responsibility_Classification/) | Screen the advertised duties and classify development, evaluation, and governance. |
| [03 · Agency Responsibility Cases](03_Agency_Responsibility_Cases/) | Group postings by agency, responsibility, and year, retaining the job series and announcement identifiers. |
| [04 · Prior Recruitment Analysis](04_Prior_Recruitment_Analysis/) | Find earlier postings for the same responsibility across all occupational series. |
| [05 · Occupational Series Comparison](05_Occupational_Series_Comparison/) | Identify repeat cases that a search of the focal-year series would miss. |
| [06 · Announcement Review and Results](06_Announcement_Review_and_Results/) | Review the advertised duties, recalculate the estimates, and run the sensitivity checks. |

Each stage uses `Code/` for notebooks, `Input/` for source or review materials, and `Output/` for generated files.

## Results and audit files

- [Source-reviewed recruitment estimates](06_Announcement_Review_and_Results/Output/USAJOBS_Audit_Adjusted_Panels.csv) — annual and pooled counts for the all-series and focal-year-series searches.
- [Case-level audit](06_Announcement_Review_and_Results/Output/USAJOBS_Cross_Series_Case_Audit.csv) — agency, responsibility, year, and match status before and after review.
- [Posting-level audit](06_Announcement_Review_and_Results/Output/USAJOBS_Cross_Series_Posting_Audit.csv) — announcement identifiers, review decisions, reasons, and supporting duty passages.
- [Human-rating comparison notebook](06_Announcement_Review_and_Results/Code/06_Human_Rating_Agreement.ipynb) — compares the reviewer’s and model’s ratings for each duty text and responsibility.
