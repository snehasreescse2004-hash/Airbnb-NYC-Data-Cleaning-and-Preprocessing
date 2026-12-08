# Airbnb-NYC-Data-Cleaning-and-Preprocessing
Airbnb NYC Data Cleaning using Python, Pandas, and NumPy. Includes missing value handling, duplicate checks, outlier detection, categorical encoding, and data preprocessing. Add project outcomes and key findingsClarify the data cleaning workflow

Project Overview

This project focuses on cleaning and preprocessing the Airbnb NYC Listings dataset using Python and Pandas.

The main objective was to identify and handle missing values, check duplicate records, detect outliers, and convert categorical data into numerical format to prepare the dataset for further analysis.

Dataset Information

Dataset: Airbnb NYC Listings

Original Shape: 29,918 rows × 90 columns

Cleaned Shape: 29,918 rows × 155 columns

Tools and Technologies

Python

Pandas

NumPy

Matplotlib

Seaborn

Google Colab

Tasks Performed

1. Data Inspection

Loaded and explored the dataset.

Checked dataset dimensions, data types, and statistical summaries.

Identified missing values and duplicate records.

2. Missing Value Treatment

Analysed missing values column by column.

Removed columns with high missing-value percentages when they were not essential.

Used median imputation for selected numerical columns.

Replaced missing text values with "Not provided".

Retained unavailable pricing, review, and availability information where filling values could introduce incorrect assumptions.

3. Duplicate Detection

Checked for duplicate records.

Verified that the dataset contained no duplicate rows.

4. Outlier Detection

Used the Interquartile Range (IQR) method and practical thresholds to identify potential outliers in:

Price

Accommodates

Bedrooms

Beds

Minimum Nights

Number of Reviews

Potential outliers were flagged using additional indicator columns rather than automatically deleted, because some extreme values could represent genuine Airbnb listings.

5. Categorical Encoding

Applied Binary Encoding to selected True/False categorical columns.

Applied One-Hot Encoding to room type, property type, and neighbourhood group.

6. Before-and-After Comparison

Metric

Before Cleaning

After Cleaning

Rows

29,918

29,918

Columns

90

155

Missing Values

602,229

146,726

Duplicate Rows

0

0

Missing values reduced by approximately 75.64%.

Project Outcome

The dataset was successfully cleaned and transformed while preserving the original number of records. Missing values were handled based on their meaning, potential outliers were flagged, and categorical variables were encoded into numerical format.

The final cleaned dataset was exported as cleaned_airbnb_data.csv.

Files Included

Task3_Data_Cleaning.ipynb – Jupyter/Google Colab notebook containing the complete workflow.

cleaned_airbnb_data.csv – Final cleaned dataset.

Key Learnings

Handling missing and inconsistent data.

Applying appropriate imputation techniques.

Detecting and analysing outliers.

Performing categorical encoding.

Comparing datasets before and after preprocessing.
