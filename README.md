# 🚢 Titanic Passenger Survival Analysis

## 📌 Project Overview
This project explores the Titanic passenger dataset using Python and Pandas to understand passenger survival patterns. Exploratory Data Analysis (EDA) was performed to inspect the dataset, handle missing values, visualize data, and identify survival trends.

## 🎯 Objectives
- Load and inspect the Titanic dataset using Pandas.
- Identify missing values and duplicate records.
- Clean the dataset using suitable techniques.
- Analyze survival rates by gender and passenger class.
- Create visualizations to understand passenger survival patterns.
- Summarize findings using real data.

## 🛠️ Tools and Technologies
- Python
- Pandas
- Matplotlib
- Seaborn
- Kaggle Notebook

## 📊 Dataset
The Titanic training dataset contains **891 passengers and 12 columns**.

Important columns include:
- `Survived` – Survival status (0 = No, 1 = Yes)
- `Pclass` – Passenger class
- `Sex` – Passenger gender
- `Age` – Passenger age
- `Embarked` – Port of embarkation

## 🧹 Data Cleaning
- Checked missing values and duplicate records.
- Filled missing `Age` values using the median.
- Filled missing `Embarked` values using the mode.
- Kept the `Cabin` column's missing values because many entries were unavailable and the column was not required for the main analysis.
- Checked duplicates before deciding whether to remove them.

## 📈 Visualizations
The project includes:
1. Overall passenger survival count.
2. Survival by gender.
3. Survival by passenger class.
4. Age distribution of passengers.

## 🔍 Key Findings
1. **Gender:** Female passengers had a survival rate of approximately **74.20%**, compared with **18.89%** for male passengers.
2. **Overall survival:** Out of 891 passengers, **342 survived** and **549 did not survive**.
3. **Passenger class:** Survival rates varied across first, second, and third class. The grouped analysis compares the survival rate for each class.

These findings describe patterns in the dataset and do not prove that any single factor caused survival outcomes.

## 🧠 What I Learned
- DataFrame inspection using `head()`, `info()`, and `describe()`.
- Identifying and handling missing values.
- Checking duplicate records.
- Grouping and aggregating data using Pandas.
- Creating charts using Matplotlib and Seaborn.
- Communicating data insights through a written summary.

## 🚀 Conclusion
This project provided practical experience in data cleaning, exploratory data analysis, data visualization, and extracting insights from a real-world dataset using Python.

## 👩‍💻 Project Details
- **Program:** InternCircle Internship
- **Project:** Project 1 – Titanic Passenger Survival Analysis
- **Domain:** Data Science and Analytics
- **Environment:** Kaggle Notebook
