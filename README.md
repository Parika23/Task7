# Dataset Summary Report using Pandas

This project demonstrates basic dataset exploration and summary analysis using Python and Pandas.

## Objective

To load a CSV dataset into a Pandas DataFrame and understand its basic structure, characteristics, data types, descriptive statistics, and missing values.

## Tools Used

- Python
- Pandas
- Google Colab
- Jupyter Notebook

## Dataset

The project uses a student dataset stored in CSV format.

The dataset contains **25 rows and 7 columns** with the following features:

- Student_ID
- Name
- Age
- Course
- Marks
- Attendance_Percentage
- City

## Analysis Performed

The notebook demonstrates:

- Loading a CSV file using Pandas
- Viewing the first few rows using `head()`
- Viewing the last few rows using `tail()`
- Displaying random samples using `sample()`
- Checking the dataset shape using `shape`
- Viewing column names using `columns`
- Checking the DataFrame index using `index`
- Examining data types using `dtypes`
- Inspecting dataset information using `info()`
- Generating descriptive statistics using `describe()`
- Checking for missing values using `isnull()`
- Summarizing missing-value percentages
- Recording basic observations about the dataset

## Missing Values

The dataset contains **3 missing values**. The notebook identifies the columns containing missing data and calculates the corresponding missing-value percentages.

## Files

- `Dataset_Summary_Report_Student_Dataset.ipynb` — Main Google Colab notebook
- `Day7_Student_Dataset.csv` — Dataset used for analysis
- `README.md` — Project documentation

## Conclusion

This project demonstrates the basic Pandas techniques required for understanding and exploring a dataset before performing further data cleaning, visualization, or analysis.
