# Amazon Product Data Cleaning Project

## Overview
This project cleans and standardizes **Amazon Product Data** containing product listings, pricing, and seller information. The dataset required extensive formatting of currency fields, standardization of boolean indicators, and optimization for potential machine learning applications.

## Dataset
- **Source**: [Amazon Products Dataset](https://www.kaggle.com/datasets/spypsc07/amazon-products)
- **Original File**: `amazon_product.csv`
- **Records**: 10,000+ Amazon product listings
- **Features**: Product identifiers, pricing tiers, seller badges, and availability status

## Data Cleaning Pipeline

### 1. Column Selection & Dropping
- Retained 8 core columns: `asin`, `product_title`, `product_price`, `product_original_price`, `product_star_rating`, `is_best_seller`, `is_amazon_choice`, `is_prime`
- Dropped 8 columns with excessive missing values or low analytical value: `Unnamed: 0`, `product_availability`, `unit_price`, `unit_count`, and others

### 2. Column Renaming
- Renamed `asin` to `Amazon_Standard_ID` for clarity
- Appended currency indicators: `product_price($)`, `product_original_price($)`, `product_minimum_offer_price($)`
- Standardized all column names to Title_Case for professional presentation

### 3. Duplicate Removal
- Detected and removed duplicate product entries
- Verified clean dataset post-removal

### 4. Currency Field Cleaning
- Stripped `$` symbols and whitespace from all price columns
- Converted price fields from string objects to float data type
- Ensured numerical integrity for price comparison analysis

### 5. Boolean Standardization
- Verified unique values in boolean indicator columns (`Is_Best_Seller`, `Is_Amazon_Choice`, `Is_Prime`, `Has_Variations`)
- Confirmed binary True/False format ready for machine learning models

### 6. Missing Value Assessment
- Evaluated missing value patterns across columns
- Determined dataset integrity was acceptable without additional imputation

### 7. Data Export
- Exported to CSV and Excel with full data integrity verification

## Skills Demonstrated
| Skill | Application |
|-------|-------------|
| **Pandas** | Advanced DataFrame operations |
| **Currency Parsing** | Systematic removal of currency symbols |
| **Boolean Handling** | ML-ready boolean feature preparation |
| **Data Validation** | Post-cleaning integrity checks |
| **Naming Conventions** | Professional column naming standards |

## Files
- `DatacLeaning_AmazonDataset.ipynb` - Complete cleaning workflow
- `Cleaned_Amazon_Product_Data.csv` - Cleaned dataset (CSV)
- `Cleaned_Amazon_Product_Data.xlsx` - Cleaned dataset (Excel)

## Key Metrics
- **Original Features**: 16 columns
- **Final Features**: 8 columns
- **Boolean Features**: 4 (ML-ready)
- **Price Fields Cleaned**: 3
- **Duplicates Removed**: Yes
