# E-Commerce Fashion Data Cleaning Project

## Overview
This project cleans a **Fashion E-Commerce Dataset** from an online retail platform. The dataset presented complex formatting challenges including mixed currency symbols, percentage strings, inconsistent brand naming, and embedded newline characters requiring meticulous string processing.

## Dataset
- **Source**: [E-Commerce Fashion Dataset](https://www.kaggle.com/datasets/mukuldeshantri/ecommerce-fashion-dataset)
- **Original File**: `FashionDataset.csv`
- **Records**: 30,000+ fashion products
- **Features**: Brand, product details, sizes, pricing (MRP/Sale), discount percentages, and category

## Data Cleaning Pipeline

### 1. Column Selection & Dropping
- Retained 7 core columns: `BrandName`, `Deatils` (sic), `Sizes`, `MRP`, `SellPrice`, `Discount`, `Category`
- Dropped redundant columns for focused product analysis

### 2. Column Renaming
- Corrected typo: `Deatils` -> `Details`
- Added currency/unit indicators: `MRP(₹Rs)`, `SellPrice(₹Rs)`, `Discount(%)`
- Standardized all column names to Title_Case

### 3. Duplicate Removal
- Identified and removed duplicate product listings
- Verified clean dataset post-removal

### 4. Missing Value Treatment
- Applied `dropna()` to remove records with missing values
- Filtered out invalid `BrandName` entries equal to literal string `'Nan'`

### 5. Complex String Cleaning
- **Brand Names**: Applied `.str.title()` for consistent capitalization
- **Discount Field**: Multi-step cleaning
  - Removed `%`, spaces, `off` text, `Nan` strings
  - Stripped whitespace and converted to integer
- **MRP Field**: Intensive cleaning
  - Removed `Rs` prefix, spaces, newline characters (`\n`)
  - Stripped and converted to integer
- **Details Field**: Applied `.str.capitalize()` for presentation quality

### 6. Data Type Conversion
- Converted `SellPrice` from object to integer
- Verified data types post-conversion

### 7. Data Export
- Exported to CSV and Excel formats
- Verified data integrity upon re-import

## Skills Demonstrated
| Skill | Application |
|-------|-------------|
| **Complex String Parsing** | Multi-step cleaning of currency/percentage fields |
| **Data Validation** | Filtering literal 'Nan' string entries |
| **Text Normalization** | Title case, capitalization standardization |
| **Whitespace Handling** | Newline and space character removal |
| **E-Commerce Domain** | Product pricing structure expertise |

## Files
- `DataCleaning_E_Commerce.ipynb` - Complete cleaning workflow
- `CleanedFashionData.csv` - Cleaned dataset (CSV)
- `CleanedFashionData.xlsx` - Cleaned dataset (Excel)

## Key Metrics
- **Original Features**: ~9 columns
- **Final Features**: 7 columns
- **String Cleaning Steps**: 10+ transformations
- **Invalid Entries Removed**: 'Nan' brand entries filtered
- **Currency Fields Processed**: 2 (MRP, SellPrice)
