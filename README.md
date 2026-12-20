# Adult Census Income – Data Cleaning and Preprocessing

A Python project focused on cleaning, exploring and preprocessing the Adult Census Income Dataset using Pandas, NumPy and data visualisation libraries.

## Project Overview

The quality of data plays an important role in data analysis and machine learning. Real-world datasets may contain missing values, duplicate records, inconsistent formatting and potential outliers.

In this project, I performed data cleaning and preprocessing on the Adult Census Income Dataset to improve its quality and prepare it for further analysis and machine learning applications.

## Dataset Information

- **Dataset:** Adult Census Income Dataset
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/2/adult)
- **Original Records:** 48,842
- **Original Features:** 15
- **Final Records:** 48,813
- **Final Features:** 86

The dataset contains information about individuals, including age, workclass, education, occupation, marital status, working hours and income.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Project Workflow

The following data cleaning and preprocessing steps were performed:

1. Imported the required Python libraries.
2. Loaded the Adult Census Income Dataset.
3. Performed initial data exploration.
4. Assessed data quality.
5. Identified and removed exact duplicate records.
6. Analysed missing values.
7. Treated missing categorical values using the `Unknown` category.
8. Corrected inconsistent data formatting.
9. Detected potential outliers using the Interquartile Range (IQR) method.
10. Analysed outliers and decided to retain potentially genuine observations.
11. Converted categorical variables into numerical representations using One-Hot Encoding and binary mapping.
12. Performed final data validation.
13. Compared the original and cleaned datasets.
14. Exported the cleaned dataset as a CSV file.

## Data Visualisations and Results

### 1. Outlier Detection

I used box plots to visualise potential outliers in the numerical columns of the dataset. The IQR method was used to identify observations outside the calculated limits.

![Outlier Detection Box Plots](images/outlier_boxplots.png)

### 2. Original Dataset Preview

A preview of the original dataset before performing the cleaning operations.

![Original Dataset Preview](images/dataset_preview.png)

### 3. Missing Value Analysis

I examined the missing values in each column and used the `Unknown` category to handle missing categorical information.

![Missing Value Analysis](images/missing_values.png)

### 4. Before-and-After Comparison

I compared the original and processed datasets based on their dimensions, missing values and duplicate records.

![Before and After Comparison](images/before_after_comparison.png)

### 5. Final Processed Dataset

After cleaning and encoding, the dataset was converted into numerical features and validated.

![Final Dataset Preview](images/final_dataset_preview.png)

## Final Results

| Description | Result |
|---|---:|
| Original records | 48,842 |
| Records after duplicate removal | 48,813 |
| Original features | 15 |
| Final features after encoding | 86 |
| Missing values after treatment | 0 |
| Exact duplicates removed initially | 29 |
| Duplicate rows remaining after encoding | 23 |

The 23 identical rows remaining after encoding were retained because they may represent different individuals with the same processed attributes.

## Project Files

- `Adult_Census_Income_Data_Cleaning.ipynb` – Complete Jupyter Notebook containing the code, explanations and outputs.
- `adult_census_income_cleaned.csv` – Final cleaned and preprocessed dataset.
- `images/` – Visualisations and screenshots of important project outputs.

## Conclusion

Through this project, I gained practical experience in data cleaning and preprocessing using Python. I worked with missing values, duplicate records, inconsistent formatting, outlier detection and categorical encoding.

This project helped me strengthen my understanding of data quality assessment and prepare datasets for further data analysis and machine learning tasks.

---

**Project developed using Python and Google Colab.**
