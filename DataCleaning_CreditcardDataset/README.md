# Credit Card Customer Data Cleaning Project

## Overview
This project cleans a **Credit Risk Customer Dataset** containing demographic and financial attributes used for credit risk assessment. The dataset required categorical encoding, financial standardization, and feature engineering to prepare it for predictive modeling.

## Dataset
- **Source**: [Credit Risk Customers](https://www.kaggle.com/datasets/ppb00x/credit-risk-customers)
- **Original File**: `credit_customers.csv`
- **Records**: 1,000+ credit applicants
- **Features**: 21 attributes including credit history, employment status, savings, and personal status

## Data Cleaning Pipeline

### 1. Column Selection & Dropping
- Retained 13 core features most relevant to credit risk assessment
- Dropped 8 columns with low predictive value or redundancy: `purpose`, `personal_status`, `other_parties`, `other_payment_plans`, `property_magnitude`, `existing_credits`, `num_dependents`, `own_telephone`

### 2. Column Renaming
- Added unit clarity: `duration(month)`, `installment_rate(%)`, `residence_since(year)`
- Renamed `employment` to `employment_years` for semantic clarity
- Standardized all column names to Title_Case

### 3. Duplicate Removal
- Identified and removed duplicate customer records
- Verified dataset uniqueness post-cleaning

### 4. Missing Value Treatment
- Assessed missing value distribution
- Applied `dropna()` to ensure complete cases for modeling

### 5. Categorical Mapping & Encoding
- **Employment Status**: Mapped ordinal values to proper descriptive ranges
  - `unemployed` -> `Unemployed`, `<1` -> `< 1 Year`, `1<=X<4` -> `1-3 Years`, `4<=X<7` -> `4-6 Years`, `>=7` -> `7+ Years`
- **Savings Status**: Mapped savings ranges to proper descriptive ranges
  - `no known savings` -> `No Savings`, `<100` -> `< $100`, `100<=X<500` -> `$100-$499`, `500<=X<1000` -> `$500-$999`, `>=1000` -> `$1000+`
- **Checking Status**: Mapped checking account ranges to proper descriptive ranges
  - `no checking` -> `No Checking Account`, `<0` -> `Negetive Balance`, `0<=X<200` -> `< $200`, `>=200` -> `$200+`

### 6. String Standardization
- Applied `.str.title()` to `Housing` column for consistent casing
- Cleaned `Job` category: replaced `High Qualif/Self Emp/Mgmt` with `Highly Qualified/Self Employed`

### 7. Data Type Conversion
- Converted `Credit_Amount` to integer for financial precision

### 8. Data Export
- Exported cleaned and encoded dataset to CSV and Excel
- Verified data integrity on re-import

## Skills Demonstrated
| Skill | Application |
|-------|-------------|
| **Ordinal Encoding** | Financial range mapping for ML readiness |
| **Categorical Cleaning** | Standardizing text categories |
| **Feature Selection** | Domain-relevant column retention |
| **Data Type Management** | Financial amount precision |
| **ML Preparation** | Credit risk modeling readiness |

## Files
- `DataCleaning_CreditcardDataset.ipynb` - Complete cleaning workflow
- `Cleaned_Creditcard_Customers.csv` - Cleaned dataset (CSV)
- `Cleaned_Creditcard_Customers.xlsx` - Cleaned dataset (Excel)

## Key Metrics
- **Original Features**: 21 columns
- **Final Features**: 13 columns
- **Categorical Encodings**: 3 ordinal mappings
- **ML Ready**: Yes - All features numerical or encoded
