# Can weather improve hourly bike-rental estimates in Seoul?
DBMS71008 Data Analytics – CA2 (CRISP-DM project) · Albin Kastrati · T00255642

## Question
Does adding observed weather (temperature, humidity, rainfall, solar radiation) to a
weekday/hour calendar baseline reduce mean absolute error on later operating hours?

## Data
UCI Machine Learning Repository – Seoul Bike Sharing Demand.
DOI: https://doi.org/10.24432/C5F62R · Licence: CC BY 4.0 · Accessed: 20-Oct-2026.
One row = one citywide hour (Dec 2017 – Nov 2018, 8,760 rows).
The data dictionary is in the notebook (Section 2).

## How to run (Google Colab)
1. Download `Seoul_Bike_Demand.ipynb` and `data/SeoulBikeData.csv` from this repository.
2. Open https://colab.research.google.com and choose File → Upload notebook → `Seoul_Bike_Demand.ipynb`.
3. In Colab, open the Files panel (folder icon on the left) and upload `SeoulBikeData.csv`.
4. Choose Runtime → Run all.

Colab already includes pandas, NumPy, Matplotlib and scikit-learn. 

## Files
- `Seoul_Bike_Demand.ipynb` – main CRISP-DM notebook
- `data/SeoulBikeData.csv` – raw data (unchanged)
- `paper/` – final paper PDF

## Development history
The analysis was developed in Google Colab and set up in this repository near the end of the project.
