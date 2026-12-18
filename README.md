# Operation Paris: The Ghost Taxi

End-to-end Machine Learning solution for Coding Club IIT Guwahati's recruitment task.

## Structure
- `ghost_taxi.ipynb`: Self-contained end-to-end notebook (Data Cleaning -> EDA & Lying Column -> Network Detection -> Modelling -> Bonus).
- `data/raw/`: Raw `train.csv`, `test.csv`, `sample_submission.csv`.
- `outputs/cleaning_log.csv`: Structured log of all 13 data problems found and fixed.
- `outputs/figures/`: All EDA, network timeline, and model comparison plots.
- `submission.csv`: Final predictions for the 1,334 `to_predict = 1` rows.
- `bonus.md`: Test-period network meetings and next-hour `row_id` predictions.
- `report/report.md` (and `report/report.pdf`): Concise <=5-page mission report.

## How to Run
```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace ghost_taxi.ipynb
```
