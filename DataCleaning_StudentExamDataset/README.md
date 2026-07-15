# Student Exam Scores Data Cleaning Project

## Overview
This project cleans a **Student Exam Scores Dataset** containing academic performance data with demographic and behavioral features. The dataset required index column removal, categorical text cleaning, education level standardization, and data type corrections.

## Dataset
- **Source**: [Students Exam Scores](https://www.kaggle.com/datasets/desalegngeb/students-exam-scores)
- **Original File**: `Expanded_data_with_more_features.csv`
- **Records**: 30,000+ student records
- **Features**: Demographics, study habits, parental information, and Math/Reading/Writing scores

## Data Cleaning Pipeline

### 1. Index Column Removal
- Dropped `Unnamed: 0` column (artifact from data export)
- Clean dataset structure with meaningful columns only

### 2. Column Renaming
- Standardized all column names to Title_Case
- Improved readability: `Parent_Education`, `Lunch_Type`, `Test_Prep`, etc.

### 3. Duplicate Removal
- Identified and removed duplicate student records
- Verified unique dataset post-cleaning

### 4. Missing Value Treatment
- Assessed missing values across all columns
- Total missing values identified and quantified
- Applied `dropna()` to ensure complete dataset
- Verified zero remaining missing values

### 5. Data Type Conversion
- Converted `No_of_Siblings` from float to integer
- Ensured numerical integrity for count data

### 6. Categorical Text Cleaning
- **Transport_Means**: Replaced underscores with spaces (`School_Bus` -> `School Bus`)
- **Parent_Education**: Cleaned education levels
  - Removed "Some" prefix from education levels
  - Standardized: `Some College` -> `College`, `Some High School` -> `High School`

### 7. Categorical Validation
- Verified unique values across all categorical features:
  - `Gender`: Male, Female
  - `Ethnic_Group`: Groups A through E
  - `Lunch_Type`: Standard, Free/Reduced
  - `Test_Prep`: None, Completed
  - `Parent_Marital_Status`: Married, Single, Widowed, Divorced
  - `Practice_Sport`: Regularly, Sometimes, Never
  - `Is_First_Child`: Yes, No
  - `Transport_Means`: School Bus, Private
  - `Parent_Education`: High School, College, Associate, Bachelor, Master
  - `Weekly_Study_Hours`: 0-20 hours

### 8. Data Export
- Exported cleaned dataset to CSV and Excel
- Verified data integrity upon re-import

## Skills Demonstrated
| Skill | Application |
|-------|-------------|
| **Education Data** | Academic dataset expertise |
| **Text Normalization** | Prefix removal, underscore replacement |
| **Categorical Cleaning** | Education level standardization |
| **Data Type Correction** | Count variable integer conversion |
| **Demographic Handling** | Multi-category validation |

## Files
- `DataCleaning_StudentExamScoreDataset.ipynb` - Complete cleaning workflow
- `Cleaned_StudentExamScoreDataset.csv` - Cleaned dataset (CSV)
- `Cleaned_StudentExamScoreDataset.xlsx` - Cleaned dataset (Excel)

## Key Metrics
- **Original Features**: 15 columns
- **Final Features**: 14 columns
- **Students**: 30,000+ records
- **Categorical Features**: 10 validated
- **Missing Values**: 100% resolved
