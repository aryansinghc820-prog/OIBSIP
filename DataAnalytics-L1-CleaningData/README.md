# Data Cleaning - Cafe Sales Dataset

## Internship Details
- Organization: Oasis Infobyte (OIBSIP)
- Domain: Data Analytics
- Level: 1
- Task: 3 - Cleaning Data

## Project Objective
To transform a messy cafe sales dataset into a clean,
consistent and analysis-ready dataset.

## Technologies Used
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Data Cleaning Process
- Initial data inspection
- Data quality assessment
- Missing value treatment
- Duplicate record detection
- Data standardisation
- Data type correction
- IQR-based outlier detection
- Transaction validation
- Cleaned dataset export

## Results

| Metric | Before | After |
|---|---:|---:|
| Records | 10000 | 9514 |
| Null Values | 6826 | 0 |
| Invalid ERROR/UNKNOWN Values | 3256 | 0 |
| Duplicate Rows | 0 | 0 |
| Columns Matching Target Types | 0/8 | 8/8 |

95.14% of the original records were retained.
259 valid statistical outliers were retained.

## Project Files
- Data_Cleaning.ipynb - Jupyter Notebook
- dirty_cafe_sales.csv - Original dataset
- cleaned_data.csv - Cleaned dataset

## How to Run
1. Install Python, Pandas, NumPy and Jupyter Notebook.
2. Keep the original CSV in the project folder.
3. Open Data_Cleaning.ipynb.
4. Run all cells in sequence.

## Limitations
Missing categorical values are labelled Not Recorded.
Removing incomplete records may introduce selection bias.

## Dataset Source
Cafe Sales - Dirty Data for Cleaning Training
Author: Ahmed Mohamed
Source: Kaggle
https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training
Dataset Licence: CC BY-SA 4.0

https://creativecommons.org/licenses/by-sa/4.0/

The cleaned dataset is a modified version of the original
dataset and is distributed under the same licence.

## Author
Singh Aryan Ajaykumar
