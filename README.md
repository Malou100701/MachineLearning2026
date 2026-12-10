# Delta Air Lines – Flight Delay Prediction

## Project Overview

This project is part of the _Applied Machine Learning_ course at Copenhagen Business School (Fall 2026).

The objective is to investigate whether machine learning can predict arrival delays for Delta Air Lines flights using information available before departure.

## Dataset

The project uses the **Bureau of Transportation Statistics (BTS) Reporting Carrier On-Time Performance** dataset, covering Delta-operated flights from January to December 2025.

The target variable is `ARR_DEL15`, indicating whether a flight arrives at least 15 minutes late.

## Methodology

The analysis includes data cleaning, exploratory data analysis, feature selection, model training, and evaluation.

## Repository Structure

- `flight_delay_analysis.ipynb` – Main Jupyter notebook containing the analysis.
- `data/` – Monthly BTS datasets (`01-2025.csv` … `12-2025.csv`).
- `output/` – Saved results: the decision tree figure (`decision_tree_depth5.png`) and Random Forest outputs (`random_forest_*.csv`: feature importance, predictions, and test results). Created by the notebook when it runs. The `output/` folder is only available in the GitHub repository ([github.com/Malou100701/MachineLearning2026](https://github.com/Malou100701/MachineLearning2026)), so go there to see the full decision tree figure and the saved files.
- `README.md` – Project description.

## Group Members

- Josephine Holst-Christensen
- Malou Amalie Bjørnholt Lüthcke
- Thomas Studstrup Sejr
- Mads Pedersen
