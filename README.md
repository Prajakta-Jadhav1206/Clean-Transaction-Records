# Data Analyst Internship
## Clean Transaction Records

### 1. Project Objective
The objective of this project is to clean retail transaction records and improve data quality.

### 2. Tools Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

### 3. Dataset
Input File: retail-sales-raw.csv

The dataset contains retail transaction information such as order ID, date, region, category, quantity, unit price, unit cost and return status.

### 4. Data Cleaning Steps
1. Loaded the original CSV file.
2. Inspected duplicate order IDs.
3. Removed duplicate order IDs, keeping the first occurrence.
4. Identified invalid dates.
5. Identified missing unit prices.
6. Standardized region and category names.
7. Removed records with invalid dates or missing prices.
8. Exported the cleaned dataset.

### 5. Assumptions
- Duplicate order IDs represent duplicate transactions.
- The first occurrence of each order ID was retained.
- Invalid dates were not guessed or corrected.
- Missing unit prices were not replaced with estimated values.
- Records with invalid dates or missing prices were excluded from the clean output.

### 6. Output Files
- clean_transactions.csv
- quality_log.csv
- validation_tests.csv

### 7. Validation
Three validation checks were performed:
- Duplicate order IDs
- Invalid dates
- Missing unit prices

Expected result for each validation check: Zero remaining issues.

### 8. Limitations
- Removed records are excluded from the final clean dataset.
- Missing prices were not estimated.
- Original data was preserved separately.

### 9. Conclusion
The project demonstrates transaction data cleaning, data quality checking and validation using Python.