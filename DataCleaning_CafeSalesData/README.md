# Cafe Sales Data Cleaning Project

## Overview
This project addresses a **Cafe Sales Transaction Dataset** contaminated with placeholder values ("ERROR", "UNKNOWN"), requiring sophisticated detection and cleaning strategies. The dataset simulates real-world data quality issues commonly found in POS (Point of Sale) systems.

## Dataset
- **Source**: [Sales Data](https://github.com/Onurbltc/SalesData)
- **Original File**: `sales.csv`
- **Records**: 10,000+ cafe transactions
- **Features**: Transaction ID, date, item details, quantity, pricing, payment method, and location

## Data Cleaning Pipeline

### 1. Anomaly Detection & Handling
- Identified placeholder contaminant values: `"ERROR"` and `"UNKNOWN"` scattered across multiple columns
- Used `df.isin(["UNKNOWN","ERROR"]).any(axis=1)` to locate contaminated rows
- Replaced `"ERROR"` and `"UNKNOWN"` in `Total_Spent` with `NaN` for proper handling

### 2. Missing Value Imputation (Smart)
- Calculated missing `Total_Spent` values using the formula: `Quantity * Price_Per_Unit`
- Calculated missing `Quantity` values using the formula: `Total_Spent / Price_Per_Unit`
- Calculated missing `Price_Per_Unit` values using the formula: `Total_Spent /Quantity`- 
- This domain-knowledge approach preserved data integrity rather than simple deletion
- Demonstrated understanding of business logic in data cleaning

### 3. Data Filtering
- Removed rows still containing `"UNKNOWN"` or `"ERROR"` values after imputation
- Verified zero contaminants remaining in the dataset

### 4. Column Validation
- Inspected unique values in categorical columns: `Item`, `Payment_Method`, `Location`
- Confirmed no hidden anomalies in categorical fields

### 5. Data Type Conversion
- Converted `Transaction_Date` to datetime format using `pd.to_datetime()`
- Converted `Quantity` to integer type for numerical integrity

### 6. Sorting & Indexing
- Sorted dataset by `Transaction_ID` for chronological ordering
- Reset index to maintain clean sequential numbering

### 7. Missing Value Final Check
- Applied `dropna()` to ensure complete data integrity
- Verified zero remaining missing values

### 8. Data Export
- Exported cleaned dataset to CSV and Excel formats

## Skills Demonstrated
| Skill | Application |
|-------|-------------|
| **Anomaly Detection** | Identifying "ERROR"/"UNKNOWN" placeholders |
| **Smart Imputation** | Formula-based calculation of missing values |
| **Datetime Parsing** | Transaction date standardization |
| **Data Filtering** | Contaminated row removal |
| **Business Logic** | Quantity x Price = Total calculation |

## Files
- `DataCleaning_CafeSalesData.ipynb` - Complete cleaning workflow
- `Cleaned_CafeSalesData.csv` - Cleaned dataset (CSV)
- `Cleaned_CafeSalesData.xlsx` - Cleaned dataset (Excel)

## Key Metrics
- **Placeholder Values Removed**: All "ERROR" and "UNKNOWN" entries
- **Smart Imputations**: Calculated missing totals using business logic
- **Data Types Fixed**: Datetime, Integer conversions
- **Final Dataset**: 100% clean, zero anomalies
