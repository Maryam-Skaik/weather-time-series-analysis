# 🌦️ Weather Time Series Analysis with Pandas

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-red)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-pink)
![Time Series](https://img.shields.io/badge/Time%20Series-Analysis-%23be7feb)

## 📌 Project Overview

This project demonstrates practical time series data analysis using Python, Pandas, and Matplotlib.

The dataset contains historical weather observations including precipitation, temperature measurements, and snow depth. The analysis focuses on preparing datetime data, handling missing values, resampling observations at different frequencies, and creating informative visualizations to answer real-world climate questions.

The project highlights essential data science skills commonly used in environmental analytics, forecasting workflows, and temporal data exploration.

---

## 🎯 Objectives

* Convert raw date information into a proper datetime index.
* Clean and preprocess weather observations.
* Handle missing values using appropriate imputation strategies.
* Perform monthly and yearly resampling operations.
* Analyze precipitation and temperature trends over time.
* Create professional time series visualizations using Matplotlib.

---

## 📂 Dataset Features

The analysis uses the following weather variables:

| Feature       | Description                      |
| ------------- | -------------------------------- |
| precipitation | Daily precipitation measurements |
| mean_temp     | Average daily temperature        |
| min_temp      | Minimum daily temperature        |
| max_temp      | Maximum daily temperature        |
| snow_depth    | Recorded snow depth              |

Only records from the year **2000 onward** were included in the analysis.

---

## 🛠️ Data Preparation

Several preprocessing steps were performed before analysis:

### Datetime Processing

* Converted the `date` column to datetime format.
* Set the date column as the DataFrame index.
* Filtered records beginning from the year 2000.

### Missing Value Handling

Different variables required different imputation strategies:

| Feature Type          | Imputation Method        |
| --------------------- | ------------------------ |
| precipitation         | Filled with 0            |
| snow_depth            | Filled with 0            |
| temperature variables | Time-based interpolation |

This approach preserves realistic weather behavior while minimizing data loss.

---

## 📈 Analysis 1: Monthly Precipitation (2000–2010)

### Question

> Which month had the highest precipitation between 2000 and 2010?

### Method

* Resampled precipitation data to a monthly frequency.
* Used monthly sums as the aggregation method.
* Identified the month with the maximum accumulated precipitation.
* Highlighted the result on the visualization using a vertical reference line.

### Skills Demonstrated

* Datetime indexing
* Monthly resampling
* Aggregation with `.sum()`
* Time series visualization
* Event annotation

---

## 🌡️ Analysis 2: Coolest Year (2000–2020)

### Question

> Which year had the coolest average temperature between 2000 and 2020?

### Method

* Resampled mean temperature data to yearly frequency.
* Calculated annual average temperatures.
* Identified the year with the lowest average temperature.
* Highlighted the result on the visualization using a vertical reference line.

### Skills Demonstrated

* Yearly resampling
* Aggregation with `.mean()`
* Trend analysis
* Time series visualization
* Temporal comparison

---

## 📊 Visualization Techniques

The project includes several visualization best practices:

* Custom datetime tick formatting
* Major and minor tick locators
* Year-based axis formatting
* Annotation of significant events
* Wide-format analytical plots
* Professional labeling and legends

---

## 🚀 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Datetime Processing

---

## 📚 Key Concepts Demonstrated

* Time Series Analysis
* Datetime Indexing
* Data Cleaning
* Missing Value Imputation
* Resampling and Aggregation
* Exploratory Data Analysis (EDA)
* Data Visualization
* Climate Data Analytics

---

## 🔍 Results

The analysis successfully identified:

* The month with the highest accumulated precipitation between 2000 and 2010.
* The coolest average-temperature year between 2000 and 2020.

These findings were obtained through resampling techniques and visual exploration of temporal weather patterns.

---

## 👨‍💻 Author

Data Science and Machine Learning enthusiast focused on building practical analytics projects with Python, statistics, and machine learning workflows.
