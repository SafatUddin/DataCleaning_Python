# HR Analytics Data Cleaning Project

## Overview
This project cleans an **HR Employee Attrition Dataset** designed for predicting employee turnover. The dataset required careful feature selection, unit clarification, and categorical standardization to prepare it for machine learning-based attrition prediction.

## Dataset
- **Source**: [HR Analytics Prediction](https://www.kaggle.com/datasets/rishikeshkonapure/hr-analytics-prediction)
- **Original File**: `HR-Employee-Attrition.csv`
- **Records**: 1,470 employee records
- **Features**: 35 original attributes covering demographics, job characteristics, satisfaction metrics, and attrition status

## Data Cleaning Pipeline

### 1. Column Selection & Dropping
- Retained 21 features including: `Age`, `Attrition`, `BusinessTravel`, `Department`, `DistanceFromHome`, `Education`, `EducationField`, `Gender`, `JobRole`, `HourlyRate`, `DailyRate`, `MonthlyRate`, `MonthlyIncome`, `OverTime`,  `PercentSalaryHike`, `PerformanceRating`, `StockOptionLevel`,  `TotalWorkingYears`, `YearsAtCompany`, `YearsInCurrentRole`,  `YearsSinceLastPromotion`, `YearsWithCurrManager` which are most relevant to attrition analysis
- Dropped 14 columns including: `TrainingTimesLastYear`, `EmployeeCount`, `EmployeeNumber`, `EnvironmentSatisfaction`, `JobInvolvement`, `JobLevel`, `JobSatisfaction`, `MaritalStatus`, `NumCompaniesWorked`, `Over18`, `RelationshipSatisfaction`,  `WorkLifeBalance`, `StandardHours` with low variance or high redundancy
- Rationale: Focused on actionable HR metrics while removing identifiers and constants

### 2. Column Renaming
- Added unit clarity: `DistanceFromHome` -> `DistanceFromHome(Km)`
- Corrected abbreviation: `YearsWithCurrManager` -> `YearsWithCurrentManager`
- Improved semantic understanding of features

### 3. Duplicate Removal
- Checked for duplicate employee records
- Removed any duplicates found

### 4. Missing Value Treatment
- Assessed missing value patterns
- Applied `dropna()` to ensure complete dataset

### 5. Categorical Standardization
- **BusinessTravel**: Replaced underscores with spaces (`Travel_Rarely` -> `Travel Rarely`)
- Verified unique values across categorical features:
  - `Department`: Research & Development, Sales, Human Resources
  - `EducationField`: Life Sciences, Medical, Marketing, Technical Degree, Human Resources, Other
  - `JobRole`: 9 distinct roles
  - `Attrition`: Yes/No (target variable)

### 6. Data Validation
- Confirmed categorical consistency across all nominal features
- Verified numerical ranges for continuous variables

### 7. Data Export
- Exported cleaned dataset to CSV and Excel
- Verified data integrity upon re-import

## Skills Demonstrated
| Skill | Application |
|-------|-------------|
| **Feature Engineering** | Strategic column selection for attrition modeling |
| **Unit Standardization** | Clear metric labeling (Km) |
| **Categorical Cleaning** | Text formatting for readability |
| **ML Preparation** | Dataset ready for classification models |
| **HR Domain Knowledge** | Understanding of attrition drivers |

## Files
- `DataCleaning_HR_Analytics.ipynb` - Complete cleaning workflow
- `Cleaned_HR-Employee_Attrition.csv` - Cleaned dataset (CSV)
- `Cleaned_HR-Employee_Attrition.xlsx` - Cleaned dataset (Excel)

## Key Metrics
- **Original Features**: 35 columns
- **Final Features**: 21 columns
- **Target Variable**: `Attrition` (Yes/No)
- **ML Ready**: Yes - Suitable for binary classification
- **Records**: 1,470 employee profiles
