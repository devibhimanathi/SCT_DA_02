# Task 02: Data Cleaning and Preparation

**SkillCraft Technology | Data Analyst Internship**

## Objective
Load the Global Superstore dataset using Pandas, identify and handle missing values, remove duplicate rows, convert data types (string to date) and export the cleaned data to a new CSV file.

## Dataset
- Global Superstore dataset
- 51,290 rows and 24 columns (orders, customers, products, sales, profit, shipping)

## Tools Used
- Python
- Pandas, NumPy
- Google Colab

## Cleaning Steps
1. Loaded the dataset into a Pandas DataFrame
2. Inspected shape, data types and summary statistics
3. Identified missing values (Postal Code had 41,296 missing values, 80.5%)
4. Dropped columns with more than 50% missing values; filled numeric columns with the median and text columns with the mode
5. Checked for duplicate rows (none found)
6. Standardized column names (lowercase, underscores) and trimmed extra spaces in text
7. Converted date columns to datetime and low-cardinality text columns to category type
8. Created new columns: order_year, order_month, order_month_name, shipping_days
9. Validated the data (no negative sales, no ship date before order date)
10. Exported the cleaned data to cleaned_superstore.csv

## Before vs After
| Metric | Before | After |
|---|---|---|
| Rows | 51,290 | 51,290 |
| Columns | 24 | 27 |
| Missing values | 41,296 | 0 |
| Duplicate rows | 0 | 0 |

## Files
- `SCT_DA_02_Data_Cleaning.ipynb`: Google Colab notebook with full code and outputs
- `Global_Superstore.xlsx`: raw dataset
- `cleaned_superstore.csv`: cleaned dataset

## Author
B. Devi
- LinkedIn: https://www.linkedin.com/in/devi-bhimanathi-484341382/
- GitHub: https://github.com/devibhimanathi
