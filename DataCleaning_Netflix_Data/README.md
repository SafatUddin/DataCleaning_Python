# Netflix Data Cleaning Project

## Overview
This project cleans a **Netflix Catalog Dataset** containing TV shows and movies available on the streaming platform. The dataset required prefix removal from identifiers, date standardization, and catalog ordering to create a clean, analysis-ready media dataset.

## Dataset
- **Source**: [Netflix Data Cleaning, Analysis and Visualization](https://www.kaggle.com/datasets/ariyoomotade/netflix-data-cleaning-analysis-and-visualization)
- **Original File**: `netflix1.csv`
- **Records**: 5,000+ titles
- **Features**: Show ID, type (Movie/TV Show), title, director, cast, country, date added, release year, rating, duration, listed_in

## Data Cleaning Pipeline

### 1. Column Dropping
- Removed the `rating` column as it was not required for the analysis scope
- Retained 10 core columns for catalog management

### 2. Column Renaming
- Standardized all column names to Title_Case
- Improved readability and consistency

### 3. Duplicate Removal
- Identified and removed duplicate title entries
- Verified unique records post-cleaning

### 4. Missing Value Treatment
- Assessed missing value distribution
- Applied `dropna()` to ensure complete dataset integrity

### 5. Identifier Cleaning
- **Show_Id Processing**:
  - Original format: `s1`, `s2`, `s3`, etc.
  - Removed `s`, `S`, and space characters
  - Converted to integer type for numerical operations
  - Result: Clean sequential integer IDs (1, 2, 3, ...)

### 6. Date Standardization
- Converted `Date_Added` from string to datetime format using `pd.to_datetime()`
- Enables time-series analysis and temporal filtering

### 7. Catalog Ordering
- Sorted dataset by `Show_Id` for logical presentation
- Reset index to maintain clean sequential numbering

### 8. Data Export
- Exported to CSV and Excel formats
- Verified data integrity on re-import

## Skills Demonstrated
| Skill | Application |
|-------|-------------|
| **ID Parsing** | Prefix removal from identifiers |
| **DateTime Handling** | String to datetime conversion |
| **Data Sorting** | Catalog ordering by ID |
| **Index Management** | Clean sequential reindexing |
| **Media Data** | Streaming catalog structure expertise |

## Files
- `DataCleaning_Netflix.ipynb` - Complete cleaning workflow
- `netflix_cleaned.csv` - Cleaned dataset (CSV)
- `netflix_cleaned.xlsx` - Cleaned dataset (Excel)

## Key Metrics
- **Original Features**: 11 columns
- **Final Features**: 10 columns
- **Date Field Converted**: Yes (String -> Datetime)
- **Show IDs Processed**: 5,000+ identifiers cleaned
- **Duplicates Removed**: Yes
