# AI usage log

Everybody logs their own AI usage from day one. This log is the basis for the
"Reflection on AI usage" slide (minimum requirement 8).

| Date | Person | Tool | Task / prompt (short) | What worked | What did not work |
| --- | --- | --- | --- | --- | --- |
| 2026-11-14 | Ricardo | Claude | Checked the project plan against the Moodle requirements, created the to-do list and this repository structure | Found missing tasks (appendix with proof of points, complete data in the zip) | Could not test the API from its own environment, we have to test it in the Codespace |
| 2026-11-25 | Diako | Claude Code | 02_collect_parties: explained the project and my task; created the notebook (party strengths 2019/2023 via opendata.swiss CKAN API, Mitte = CVP + BDP, long/wide tables, quality checks) and ran it; checked my Git branch; updated the research question text; explained the notebook cell by cell with possible lecturer questions | Found the right files through the CKAN API and the notebook ran without errors; the quality checks caught a bug (185 municipalities with empty cells) that was then fixed; simple explanations for beginners helped me understand and present the notebook; Git help (checked my branch, nothing committed without asking) | Hard to follow alone: some steps (e.g. pivot/melt, file encoding) I still need to study myself to explain them confidently |

| 2026-11-29 | Dan | ChatGPT | Cleaned and translated the FSO municipality dataset: selected seven relevant columns, replaced classification codes with English labels and prepared the Excel file. | Produced a structured dataset with 2,110 municipalities; verified missing values and duplicate FSO IDs. | Classification years differ from the 2026 municipality reference date; historical municipality mergers still need to be addressed. |
| 2026-11-29 | Dan | ChatGPT | Guided the creation of the municipality Jupyter notebook, Excel import, data quality checks, CSV export and GitHub workflow. | Successfully created and verified municipalities_2026.csv and pushed the notebook and CSV to GitHub. | Initially encountered an invalid notebook and a missing openpyxl dependency; both issues were resolved. |
  