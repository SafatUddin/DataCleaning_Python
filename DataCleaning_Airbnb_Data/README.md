# Airbnb Data Cleaning Project

## Overview
This project focuses on cleaning and preprocessing the **Airbnb Open Data** containing listing information from Airbnb properties. The raw dataset contains inconsistent formatting, redundant columns, missing values, and improperly formatted data types that need to be addressed before analysis or modeling.

## Dataset
- **Source**: [Airbnb Open Data](https://www.kaggle.com/datasets/arianazmoudeh/airbnbopendata)
- **Original File**: `Airbnb_Open_Data.csv`
- **Records**: 100,000+ property listings
- **Features**: 26 original columns including property details, host information, pricing, and availability

## Data Cleaning Pipeline

### 1. Column Selection & Dropping
- Identified 19 relevant columns for analysis
- Dropped 7 redundant columns: `id`, `reviews per month`, `review rate number`, `calculated host listings count`, `availability 365`, `house_rules`, `license`
- Rationale: Focused on core property and pricing attributes while removing identifiers and less relevant fields

### 2. Column Renaming
- Standardized all column names using `.capitalize()` for consistency
- Improved readability and professional presentation

### 3. Duplicate Removal
- Identified duplicate records using `df.duplicated()`
- Removed duplicates with `drop_duplicates(inplace=True)`
- Verified removal through value counts

### 4. Missing Value Treatment
- Assessed missing values across all columns with `isna().sum()`
- Dropped the `last review` column due to high missing value percentage
- Applied `dropna(inplace=True)` to remove remaining rows with missing values
- Achieved a complete case dataset with zero missing values

### 5. Data Type Conversion & Formatting
- Standardized `host_identity_verified` to uppercase for consistency
- Removed `$`, `,`, and whitespace characters from `price` and `service_fee` columns
- Converted price columns from string to integer type
- Reset index to maintain sequential ordering

### 6. Data Export
- Exported cleaned data to both CSV and Excel formats
- Verified data integrity upon re-import

## Skills Demonstrated
| Skill | Application |
|-------|-------------|
| **Pandas** | Data manipulation, filtering, transformation |
| **String Cleaning** | Regex-like operations for currency formatting |
| **Data Integrity** | Duplicate detection, missing value handling |
| **Type Conversion** | Safe conversion of formatted strings to numeric |
| **Feature Selection** | Domain-driven column selection |

## Files
- `DataCleaning_Airbnb.ipynb` - Complete Jupyter notebook with step-by-step cleaning process
- `Cleaned_Airbnb_Data.csv` - Final cleaned dataset (CSV format)
- `Cleaned_Airbnb_Data.xlsx` - Final cleaned dataset (Excel format)

## Key Metrics
- **Original Features**: 26 columns
- **Final Features**: 18 columns
- **Duplicates Removed**: Multiple duplicate records
- **Missing Values**: 100% resolved
- **Output Formats**: CSV, Excel
