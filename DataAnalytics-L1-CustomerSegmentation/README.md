# Customer Segmentation Analysis

## Internship Details
- Organization: Oasis Infobyte (OIBSIP)
- Domain: Data Analytics
- Level: 1
- Task: 2 - Customer Segmentation Analysis

## Project Objective

To segment customers based on purchasing behaviour
using RFM analysis and K-Means clustering to enable
targeted marketing strategies.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- OpenPyXL

## Project Methodology

1. Data inspection and cleaning.
2. Transaction value calculation.
3. RFM feature engineering.
4. Descriptive statistics.
5. Log transformation and StandardScaler.
6. Elbow Method for cluster selection.
7. K-Means clustering.
8. Customer segmentation visualisation.
9. Cluster profiling and marketing recommendations.

## Dataset Overview

- Original Records: 541,909
- Cleaned Records: 392,692
- Customers Segmented: 4,338
- Number of Clusters: 3

## Segmentation Results

| Segment | Customers | Spending Share |
|---|---:|---:|
| High-Value Customers | 775 | 68.72% |
| At-Risk Customers | 1866 | 7.61% |
| Regular Customers | 1697 | 23.67% |

## Key Insight

17.87% of customers contribute 68.72% of total
recorded positive purchase value.

## Marketing Recommendations

- High-Value: VIP benefits and loyalty rewards.
- At-Risk: Reactivation campaigns and targeted offers.
- Regular: Personalised recommendations and promotions.

## Project Files

- Customer_Segmentation.ipynb - Jupyter Notebook
- Online Retail.xlsx - Original dataset
- customer_segments.csv - Customer segmentation results
- segment_summary.csv - Customer segment summary

## How to Run

1. Install the required Python libraries.
2. Open Customer_Segmentation.ipynb.
3. Keep Online Retail.xlsx in the project folder.
4. Run all notebook cells sequentially.

## Limitations

Historical customer spending does not predict future
lifetime value. Customer segments describe observed
purchasing behaviour, not confirmed future churn.

## Dataset Source and Licence

Chen, D. (2015). Online Retail.
UCI Machine Learning Repository.

https://doi.org/10.24432/C5BW33

Licence: Creative Commons Attribution 4.0

https://creativecommons.org/licenses/by/4.0/

The exported CSV files contain transformed data and
customer segmentation results derived from this dataset.

## Author

Singh Aryan Ajaykumar
