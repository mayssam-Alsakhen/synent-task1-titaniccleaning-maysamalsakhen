# Titanic Data Cleaning - Task 1

## Problem Statement
The goal of this project is to clean and preprocess the Titanic dataset to make it suitable for data analysis and machine learning tasks.

## Dataset Description
The dataset contains information about passengers on the Titanic, including:
- Passenger details
- Survival status
- Ticket information
- Demographic data

## Approach
The project followed a structured data cleaning process:
1. Loaded the dataset using Pandas
2. Explored missing values in each column
3. Handled missing values:
   - Filled missing `Age` values using median
   - Filled missing `Embarked` values using mode
   - Removed `Cabin` column due to excessive missing data
4. Removed duplicate rows
5. Standardized column names to lowercase for consistency
6. Verified and reviewed data types

## Results
After cleaning, the dataset is:
- Free of missing values in important columns
- Free of duplicate rows
- Structurally consistent with standardized column names
- Ready for exploratory data analysis or machine learning tasks
Final dataset was exported as `titanic_cleaned.csv`

## Tools Used
- Python
- Pandas
- Google Colab
