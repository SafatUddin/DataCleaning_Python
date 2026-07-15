# Python Data Cleaning Portfolio

> **This repository is a collection of 10 production-grade data cleaning projects spanning e-commerce, finance, HR, hospitality, entertainment, and education domains. Every project transforms raw, messy real-world datasets into analysis-ready, ML-compatible clean data.**

---

## Summary

This repository demonstrates end-to-end data cleaning expertise using **Python** and **Pandas** across diverse industries and data formats. Each project tackles unique data quality challenges including currency parsing, categorical encoding, datetime standardization, anomaly detection, and feature engineering - all essential skills for any data-driven organization.

**Total Datasets Cleaned**: 10 | **Total Records Processed**: 200,000+ | **Industries Covered**: 6

---

## Technical Skills Demonstrated

| Category | Skills |
|----------|--------|
| **Data Manipulation** | Pandas, NumPy, DataFrame operations, filtering, aggregation |
| **String Processing** | Regex-like operations, currency parsing, text normalization, whitespace handling |
| **Data Quality** | Missing value imputation, duplicate detection, outlier handling, anomaly detection |
| **Type Conversion** | Safe casting, datetime parsing, categorical encoding, numeric standardization |
| **Feature Engineering** | Column selection, renaming, ordinal mapping, unit standardization |
| **File I/O** | CSV/Excel import-export, encoding handling, malformed file parsing |
| **ML Preparation** | Boolean encoding, categorical mapping, feature selection for modeling |

---

## Projects Overview

### 1. Airbnb Data Cleaning
**Domain**: Hospitality & Real Estate | **Records**: 100,000+ listings
- Column selection from 26 to 18 relevant features
- Currency symbol removal ($) and price standardization
- String case standardization and duplicate removal
- **Key Challenge**: Handling formatted currency strings with commas and spaces

[View Project](./DataCleaning_Airbnb_Data/)

---

### 2. Amazon Product Data Cleaning
**Domain**: E-Commerce | **Records**: 10,000+ products
- Price field parsing with $ symbol removal and float conversion
- Boolean feature standardization for ML readiness
- Descriptive column naming with unit indicators
- **Key Challenge**: Preparing product data for recommendation systems

[View Project](./DataCleaning_AmazonDataset/)

---

### 3. Cafe Sales Data Cleaning
**Domain**: Retail & POS Systems | **Records**: 10,000+ transactions
- Detection and handling of "ERROR"/"UNKNOWN" placeholder values
- Smart imputation using business logic (Quantity x Price = Total)
- Datetime parsing for transaction timestamps
- **Key Challenge**: Real-world contaminated data with formula-based imputation

[View Project](./DataCleaning_CafeSalesData/)

---

### 4. Credit Card Customer Data Cleaning
**Domain**: Financial Services | **Records**: 1,000+ applicants
- Ordinal encoding of financial ranges (employment, savings, checking status)
- Categorical mapping for credit risk modeling
- String standardization for demographic consistency
- **Key Challenge**: Financial categorical encoding for ML classification

[View Project](./DataCleaning_CreditcardDataset/)

---

### 5. E-Commerce Fashion Data Cleaning
**Domain**: Fashion Retail | **Records**: 30,000+ products
- Complex multi-step string cleaning (Rs, %, off, whitespace, newlines)
- Invalid entry filtering (literal 'Nan' string detection)
- Currency and percentage field standardization
- **Key Challenge**: Intensive text parsing with multiple formatting artifacts

[View Project](./DataCleaning_E-Commerce/)

---

### 6. HR Analytics Data Cleaning
**Domain**: Human Resources | **Records**: 1,470 employees
- Strategic feature selection for attrition prediction (35 -> 21 features)
- Unit clarification (DistanceFromHome in Km)
- Categorical text formatting (underscore to space conversion)
- **Key Challenge**: HR domain feature engineering for employee turnover modeling

[View Project](./DataCleaning_HR-Analytics/)

---

### 7. Netflix Data Cleaning
**Domain**: Entertainment & Streaming | **Records**: 5,000+ titles
- Prefix removal from identifiers (Show_Id: s1 -> 1)
- Datetime standardization for content catalog analysis
- Catalog sorting and sequential indexing
- **Key Challenge**: Media catalog ID standardization and date parsing

[View Project](./DataCleaning_Netflix_Data/)

---

### 8. Online Food Delivery Data Cleaning
**Domain**: Food Tech | **Records**: 1,000+ customers
- Income range standardization and formatting
- Demographic categorical validation
- Customer profile feature preparation
- **Key Challenge**: Income category normalization for customer segmentation

[View Project](./DataCleaning_OnlineFoodDataset/)

---

### 9. Student Exam Scores Data Cleaning
**Domain**: Education | **Records**: 30,000+ students
- Education level text normalization (removing "Some" prefix)
- Multi-category validation across 10 categorical features
- Count variable type correction (float to integer)
- **Key Challenge**: Academic demographic standardization

[View Project](./DataCleaning_StudentExamDataset/)

---

### 10. Zomato Restaurant Data Cleaning
**Domain**: Food Delivery | **Records**: 50,000+ restaurants
- Robust CSV parsing with malformed line handling
- Complex rating format cleaning ("4.1/5" -> 4.1)
- Comma-separated cost field processing
- **Key Challenge**: Large-scale restaurant data with complex formatted fields

[View Project](./DataCleaning_Zomato_Data/)

---

## Repository Structure

```
DataCleaning_Python/
|
|-- DataCleaning_Airbnb_Data/
|   |-- DataCleaning_Airbnb.ipynb
|   |-- README.md
|   |-- Cleaned_Airbnb_Data.zip
|
|-- DataCleaning_AmazonDataset/
|   |-- DatacLeaning_AmazonDataset.ipynb
|   |-- README.md
|   |-- Cleaned_Amazon_Product_Data.zip
|
|-- DataCleaning_CafeSalesData/
|   |-- DataCleaning_CafeSalesData.ipynb
|   |-- README.md
|   |-- Cleaned_CafeSalesData.zip
|
|-- DataCleaning_CreditcardDataset/
|   |-- DataCleaning_CreditcardDataset.ipynb
|   |-- README.md
|   |-- Cleaned_Creditcard_Customers.zip
|
|-- DataCleaning_E-Commerce/
|   |-- DataCleaning_E_Commerce.ipynb
|   |-- README.md
|   |-- CleanedFashionData.zip
|
|-- DataCleaning_HR-Analytics/
|   |-- DataCleaning_HR_Analytics.ipynb
|   |-- README.md
|   |-- Cleaned_HR-Employee_Attrition.zip
|
|-- DataCleaning_Netflix_Data/
|   |-- DataCleaning_Netflix.ipynb
|   |-- README.md
|   |-- netflix_cleaned.zip
|
|-- DataCleaning_OnlineFoodDataset/
|   |-- DataCleaning_OnlineFoodDataset.ipynb
|   |-- README.md
|   |-- Cleaned_OnlineFoodData.zip
|
|-- DataCleaning_StudentExamDataset/
|   |-- DataCleaning_StudentExamScoreDataset.ipynb
|   |-- README.md
|   |-- Cleaned_StudentExamScoreDataset.zip
|
|-- DataCleaning_Zomato_Data/
|   |-- DataCleaning_Zomato.ipynb
|   |-- README.md
|   |-- Cleaned_Zomato_Data.zip
|
|-- README.md (This file)
```

---

## Standard Cleaning Methodology

Every project in this portfolio follows a consistent, professional data cleaning pipeline:

1. **Import & Inspection** - Load data, examine structure, identify issues
2. **Column Selection** - Retain relevant features, drop redundant/identifier columns
3. **Column Renaming** - Standardize names with proper casing and unit indicators
4. **Duplicate Removal** - Detect and eliminate duplicate records
5. **Missing Value Treatment** - Assess and resolve null values (drop or impute)
6. **Data Type Conversion** - Standardize types (datetime, numeric, categorical)
7. **String Cleaning** - Remove formatting artifacts, normalize text
8. **Categorical Encoding** - Map categories for analysis/ML readiness
9. **Validation** - Verify data integrity post-cleaning
10. **Export** - Save to CSV and Excel formats with verification

---

## Tools & Technologies

- **Python 3**
- **Pandas** - Primary data manipulation library
- **NumPy** - Numerical operations
- **Jupyter Notebook** - Interactive development environment

---

## Key Achievements

- **200,000+ records** cleaned across 10 diverse datasets
- **6 industry domains** covered: Hospitality, E-Commerce, Finance, HR, Entertainment, Education
- **100% data quality** achieved in all projects (zero missing values, zero duplicates)
- **ML-ready outputs**: All datasets suitable for machine learning pipelines
- **Production-grade code**: Clean, commented, reproducible notebooks

---

## About the Author

This portfolio represents a systematic approach to data quality management - a critical foundation for any data analytics, business intelligence, or machine learning initiative. The diversity of datasets and cleaning challenges demonstrates adaptability and thoroughness in handling real-world data scenarios.

---

*All datasets sourced from Kaggle and public repositories. Cleaned datasets available in both CSV and Excel formats within each project folder.*
