# Operation Paris: The Ghost Taxi

End-to-end Machine Learning solution for Coding Club IIT Guwahati's recruitment task.

## Structure
- `260103040_analysis.ipynb`: Self-contained end-to-end notebook (Data Cleaning -> EDA & Lying Column -> Network Detection -> Modelling -> Bonus).
- `260103040_report.pdf` (source: `report/report.md`): Concise 4-page mission report.
- `260103040_submissions.csv`: Final predictions for the 1,334 `to_predict = 1` rows.
- `260103040_bonus.md`: Test-period network meetings and next-hour `row_id` predictions.
- `data/raw/`: Raw `train.csv`, `test.csv`, `sample_submission.csv`.
- `outputs/cleaning_log.csv` & `outputs/figures/`: Cleaning log and generated plots.

## How to Run
```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace 260103040_analysis.ipynb
```
