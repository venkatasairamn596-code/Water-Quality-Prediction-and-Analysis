# Water Quality Prediction and Analysis

VOIS AICTE Batch 2 (2026–2027) – AI/ML Internship Project.

## Objective
Train and compare Logistic Regression, Decision Tree, and Random Forest classifiers to predict the `Potability` label from the supplied water-quality measurements.

## Dataset
`data/water_potability.csv` — supplied project dataset. Target: `Potability` (0 = non-potable label, 1 = potable label).

## Run
1. Install dependencies: `pip install -r requirements.txt`
2. Open `notebooks/Water_Quality_Prediction.ipynb` in Jupyter.
3. Run all cells from top to bottom.

## Project contents
- `data/`: supplied CSV
- `notebooks/`: documented Jupyter notebook
- `models/`: fitted scikit-learn pipelines
- `results/`: model metrics, sample prediction, and charts

## Important limitation
This model is for educational data analysis only. It cannot establish that a water sample is safe to drink and does not replace accredited laboratory testing or official water-quality standards.
