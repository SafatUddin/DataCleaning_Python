# Online Food Delivery Data Cleaning Project

## Overview
This project cleans an **Online Food Delivery Dataset** containing customer demographics, preferences, and feedback. The dataset required categorical standardization, income range normalization, and feature preparation for customer segmentation analysis.

## Dataset
- **Source**: [Online Food Dataset](https://www.kaggle.com/datasets/sudarshan24byte/online-food-dataset)
- **Original File**: `onlinefoods.csv`
- **Records**: 1,000+ customer records
- **Features**: Demographics, income, family size, education, occupation, and feedback ratings

## Data Cleaning Pipeline

### 1. Column Selection & Dropping
- Dropped `Output` and `Unnamed: 12` columns (index column and redundant target)
- Retained 11 core demographic and preference features

### 2. Column Renaming
- Standardized all column names to Title_Case
- Improved readability: `Marital_Status`, `Monthly_Income`, `Educational_Qualifications`, etc.

### 3. Duplicate Removal
- Identified and removed duplicate customer records
- Verified unique dataset post-cleaning

### 4. Missing Value Treatment
- Assessed missing value distribution with `isna().sum()`
- Applied `dropna()` to ensure complete cases

### 5. Categorical Standardization
- **Income Range Normalization**:
  - Standardized `Below Rs.10000` -> `< Rs.10,000`
  - Ensured consistent formatting across all income brackets
- Verified unique values across all categorical features:
  - `Gender`: Male, Female
  - `Marital_Status`: Single, Married, Prefer not to say
  - `Occupation`: Student, Employee, Self Employed, House wife
  - `Educational_Qualifications`: Graduate, Post Graduate, Ph.D, School, Uneducated
  - `Feedback`: Positive, Negative

### 6. Data Validation
- Confirmed categorical consistency
- Verified no anomalous entries in any feature

### 7. Data Export
- Exported cleaned dataset to CSV and Excel
- Verified data integrity upon re-import

## Skills Demonstrated
| Skill | Application |
|-------|-------------|
| **Categorical Standardization** | Income range formatting |
| **Demographic Data** | Customer profile cleaning |
| **Data Validation** | Category value verification |
| **Feature Selection** | Relevant attribute retention |
| **Customer Analytics** | Preparation for segmentation |

## Files
- `DataCleaning_OnlineFoodDataset.ipynb` - Complete cleaning workflow
- `Cleaned_OnlineFoodData.csv` - Cleaned dataset (CSV)
- `Cleaned_OnlineFoodData.xlsx` - Cleaned dataset (Excel)

## Key Metrics
- **Original Features**: 13 columns
- **Final Features**: 11 columns
- **Categorical Features**: 6 standardized
- **Income Categories**: 5 standardized ranges
- **Records**: 1,000+ customer profiles
