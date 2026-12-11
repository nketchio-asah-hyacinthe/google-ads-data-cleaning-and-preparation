# Google Ads Campaign Data Cleaning

## Overview

This project cleans and prepares a simulated Google Ads campaign dataset for further analysis. The notebook demonstrates practical data preparation using Python, pandas, NumPy, and scikit-learn.

## Project Objectives

- Inspect the dataset and identify data-quality issues.
- Correct inconsistent categories, dates, and money formats.
- Handle missing values and remove rows without a sale amount.
- Encode selected categories and scale numeric features.
- Validate and export the prepared dataset.

## Dataset

The dataset is from [Google Ads Sales Dataset for Data Analytics Campaigns on Kaggle](https://www.kaggle.com/datasets/nayakganesh007/google-ads-sales-dataset). It is identified as CC0 1.0 Public Domain.

The dataset represents a simulated advertising campaign promoting data analytics courses and services.

## Work Completed

The notebook starts with **2,600 records and 13 columns**. It standardizes campaign, location, keyword, and device labels; converts date and monetary fields; fills missing numerical values with medians; and removes records without a sale amount.

It then converts device and keyword categories into indicator columns, scales `Impressions` and `Clicks`, and groups conversion rates into three categories.

The exported dataset contains **2,461 records and 20 columns**, with no missing values or exact duplicate rows.

## Repository Contents

- `notebooks/` — the data-cleaning notebook.
- `data/` — the original and cleaned datasets.
- `requirements.txt` — Python libraries needed to run the notebook.

## How to Run

1. Download or clone this repository.
2. Install the libraries listed in `requirements.txt`.
3. Open the notebook in Jupyter.
4. Make sure the input CSV is in the location expected by the notebook.
5. Run the notebook cells from top to bottom.

## Tools

- Python
- pandas
- NumPy
- scikit-learn
- Jupyter Notebook

## Notes and Limitations

This project focuses on cleaning and preparing data; it does not train or evaluate a machine-learning model. Before evaluating a model, split the data into training and test sets and fit preprocessing steps using the training data only.

## Dataset License

The dataset is identified on Kaggle as CC0 1.0. The license for the dataset is separate from the license for this project's notebook and other materials.
