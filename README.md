# How often do searches within the same job category miss earlier AI-related job postings?

This repository contains the analysis of U.S. federal agencies’ USAJOBS postings for AI development, evaluation, and governance. It follows the same responsibility within an agency even when the agency advertised it under a different job category (occupational series).

## Study design

One case is one agency advertising one AI responsibility in a calendar year. For each case from 2022 through 2025, the analysis searches the two preceding calendar years. It first searches all occupational series, then checks whether any earlier match appeared in a series the agency used for that responsibility in the focal year. For a 2025 case, for example, both searches cover 2023 and 2024.

Stage 01 draws on 84 monthly files covering January 2019 through December 2025. [USAJOBS source archive, pinned revision](https://huggingface.co/datasets/abigailhaddad/usajobs-scraping/tree/f12796ba036d6a44573330fbc8d2057203370ef3)

## Findings

After source review, 359 of 636 cases (56.4%) had earlier recruitment in at least one occupational series. A search limited to the focal-year series found 303 of the 636 cases (47.6%). In the remaining 56 repeat cases, every earlier posting for that responsibility appeared in another series. The restricted search therefore missed **56 of 359 repeat cases (15.6%)**. Adding the seven series used by Wirtschafter (2026) recovered 38 of those 56 cases. [Wirtschafter’s report](https://www.brookings.edu/articles/assessing-the-state-of-ai-adoption-across-the-federal-government/)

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
