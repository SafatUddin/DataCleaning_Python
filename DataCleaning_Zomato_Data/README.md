# Zomato Restaurant Data Cleaning Project

## Overview
This project cleans a **Zomato Restaurant Dataset** containing restaurant information from the Zomato food delivery platform. The dataset presented advanced challenges including malformed CSV lines, complex rating formats, comma-separated cost values, and required robust file parsing techniques.

## Dataset
- **Source**: [Zomato Dataset](https://www.kaggle.com/datasets/rishikeshkonapure/zomato)
- **Original File**: `zomato.csv`
- **Records**: 50,000+ restaurant listings
- **Features**: Name, online ordering, table booking, rating, restaurant type, cuisines, cost, and area

## Data Cleaning Pipeline

### 1. Robust File Import
- Used advanced CSV parsing to handle malformed lines:
  - `on_bad_lines='skip'` - Skipped corrupted rows
  - `encoding='latin-1'` - Handled special characters in restaurant names
  - `engine='python'` - Used Python engine for flexible parsing

### 2. Column Analysis & Selection
- Analyzed relationship between `location` and `listed_in(city)` columns
- Identified redundancy between geographic columns
- Retained 7 core columns: `name`, `online_order`, `book_table`, `rate`, `rest_type`, `cuisines`, `approx_cost(for two people)`, `dish_liked`
- Dropped redundant address/phone/location columns

### 3. Column Renaming
- Standardized all column names to Title_Case
- Improved readability and professional presentation

### 4. Duplicate Removal
- Identified and removed duplicate restaurant entries
- Verified unique dataset post-cleaning

### 5. Missing Value Treatment
- Assessed missing values across columns
- Applied `dropna()` to ensure complete dataset
- Reset index for clean sequential numbering

### 6. Complex Rating Cleaning
- **Original Format**: `"4.1/5"`, `"3.8/5"`, `"NEW"`, `"-"`
- Removed `/5` suffix and whitespace
- Handled non-numeric values using `pd.to_numeric(errors='coerce')`
- Converted successfully parsed values to float
- Result: Clean numerical rating scores (1.0 - 5.0 scale)

### 7. Cost Field Cleaning
- **Original Format**: `"1,200"`, `"2,500"`, `"-"`
- Removed comma separators, spaces, and dash characters
- Used `pd.to_numeric(errors='coerce')` to identify problematic entries
- Converted clean values to float for numerical analysis

### 8. Data Export
- Exported cleaned dataset to CSV and Excel
- Verified data integrity upon re-import

## Skills Demonstrated
| Skill | Application |
|-------|-------------|
| **Robust File Parsing** | Handling malformed CSV with skip/encoding options |
| **Complex String Parsing** | Multi-step rating and cost field cleaning |
| **Error Handling** | `errors='coerce'` for non-numeric values |
| **Data Validation** | Identifying problematic entries post-cleaning |
| **Restaurant Domain** | Food delivery platform data expertise |

## Files
- `DataCleaning_Zomato.ipynb` - Complete cleaning workflow
- `Cleaned_Zomato_Data.csv` - Cleaned dataset (CSV)
- `Cleaned_Zomato_Data.xlsx` - Cleaned dataset (Excel)

## Key Metrics
- **Original Features**: 17 columns
- **Final Features**: 9 columns
- **Records Processed**: 50,000+ restaurants
- **Complex Fields Cleaned**: 2 (Rating, Cost)
- **Bad Lines Handled**: Corrupted rows skipped gracefully
