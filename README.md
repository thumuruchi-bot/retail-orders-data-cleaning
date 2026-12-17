# Retail Orders Data Cleaning & Structural Validation

## Project Overview
This project focuses on cleaning and validating a raw retail orders dataset. The main objective is to transform messy data into a clean, consistent, and reliable dataset while maintaining a record of all changes.

## Dataset Information
- **Dataset:** `retail_orders_raw.csv`
- **Source:** Project files provided in the assignment.
- **Original Records:** 1,251 rows
- **Cleaned Records:** 1,214 rows
- **Exact Duplicate Rows Removed:** 37

## Tools Used
- Microsoft Excel / Google Sheets
- CSV files
- GitHub

## Dataset Columns
The dataset contains the following columns:

- order_id
- order_date
- customer_name
- city
- state
- category
- product
- quantity
- unit_price
- discount
- payment_method
- delivery_status
- rating

## Data Cleaning Steps

1. **Duplicate Removal:** Removed 37 exact duplicate rows.
2. **Missing Values:** Handled missing values using suitable rules. Missing or invalid ratings were left blank instead of adding incorrect values.
3. **Format Standardization:** Standardized dates, text case, city names, categories, payment methods, and delivery statuses.
4. **Data Type Correction:** Converted date and numeric fields into appropriate formats.
5. **Data Validation:** Checked order IDs, duplicate records, and rating values.
6. **Cleaning Log:** Recorded identified problems, applied rules, and affected row counts.

## Project Files

| File Name | Description |
|---|---|
| `retail_orders_raw.csv` | Original dataset |
| `retail_orders_cleaned.csv` | Cleaned dataset |
| `cleaning_log.csv` | Record of cleaning actions |

## Validation Summary

- Original dataset contained 1,251 rows.
- Removed 37 exact duplicate rows.
- Final cleaned dataset contains 1,214 rows.
- No exact duplicate rows remain.
- Missing or invalid ratings were not replaced with invented values.
- Duplicate order IDs on non-identical records were made unique.

## Conclusion

This project helped me understand practical data cleaning techniques, missing value handling, duplicate removal, data standardization, and structural validation.

It improved my knowledge of preparing reliable datasets for further analysis.

---
**Project:** Retail Orders Data Cleaning & Structural Validation  
**Author:** T. Ruchitha
