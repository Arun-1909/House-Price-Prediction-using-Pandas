# 🏠 House Price Analysis using Pandas

## 📌 Overview

This project focuses on exploring and analyzing a house price dataset using **Python and Pandas**.

The project follows a practical data analysis workflow, starting from loading and understanding the dataset and progressing through data cleaning, duplicate handling, filtering, aggregation, exploratory data analysis (EDA), and data visualization.

The objective is to understand the characteristics of the housing data, identify patterns in house prices, and extract useful insights from different property attributes.

---

## 🎯 Objectives

* Understand the structure and characteristics of the dataset
* Perform an initial inspection of the available data
* Identify and handle data quality issues
* Detect and remove duplicate records
* Remove irrelevant columns where appropriate
* Filter data based on different conditions
* Perform aggregations using Pandas
* Analyze house prices across different property characteristics
* Perform exploratory data analysis
* Create visualizations to identify patterns and trends
* Save the cleaned dataset for further use

---

## 🛠️ Technologies Used

* **Python**
* **Pandas**
* **Matplotlib**
* **Seaborn**
* **Jupyter Notebook**
* **Google Colab**

---

## 📂 Dataset

The project uses a house price dataset containing property-related information used to explore differences and relationships in housing prices.

The analysis considers attributes such as:

* City
* House price
* Number of bedrooms
* Furnishing type
* Locality rating
* Property-related characteristics

---

## 🔄 Project Workflow

The project follows these main stages:

```text
Dataset
   ↓
Data Loading
   ↓
Initial Data Exploration
   ↓
Data Quality Checks
   ↓
Data Cleaning
   ↓
Duplicate Removal
   ↓
Irrelevant Column Removal
   ↓
Data Filtering
   ↓
Data Aggregation
   ↓
Exploratory Data Analysis
   ↓
Data Visualization
   ↓
Key Findings
   ↓
Cleaned Dataset
```

---

## 🔍 1. Initial Data Exploration

The dataset was initially inspected to understand its structure and characteristics.

The analysis included:

* Viewing the first records
* Viewing the last records
* Examining random samples
* Checking the dataset dimensions
* Inspecting column information
* Generating statistical summaries
* Checking for missing values
* Checking for duplicate records

These steps helped establish an understanding of the dataset before performing transformations.

---

## 🧹 2. Data Cleaning and Preprocessing

The dataset was examined for potential data quality issues before analysis.

The cleaning process included:

* Checking for missing values
* Identifying duplicate records
* Reviewing duplicate rows
* Removing duplicate records
* Identifying irrelevant columns
* Verifying the cleaned dataset
* Rechecking missing values after cleaning

The purpose of this stage was to improve the consistency and quality of the data before performing analysis.

---

## 🔎 3. Data Filtering

Different filtering operations were performed to analyze specific subsets of the dataset.

Examples include examining properties based on:

* City
* Price
* Number of bedrooms
* Other relevant property conditions

The analysis also included identifying:

* Top 5 most expensive houses
* Top 5 cheapest houses

---

## 📊 4. Data Aggregation

Pandas aggregation and `groupby()` operations were used to compare housing characteristics across different groups.

The analysis included:

* Average house price by city
* Average price by number of bedrooms
* Average price by furnishing type
* Average price by locality rating
* Number of houses by city
* Number of houses by furnishing type
* Number of houses by bedrooms
* Maximum house price by city
* Minimum house price by city

These aggregations helped compare housing prices and property distributions across different categories.

---

## 📈 5. Exploratory Data Analysis

Exploratory Data Analysis was performed to investigate relationships and patterns within the dataset.

The analysis focused on understanding how house prices vary across different property characteristics and categories.

A correlation analysis was also performed to examine relationships between numerical variables.

---

## 📉 6. Data Visualization

Visualizations were created using **Matplotlib and Seaborn** to make patterns in the dataset easier to understand.

The project includes visual analysis of:

* House price distribution
* Average house price by locality rating
* House price by furnishing type
* Relationships between numerical variables through correlation analysis

---

## 🔎 Key Findings

The analysis highlights differences in house prices across cities, bedroom counts, furnishing types, and locality ratings.

The aggregation and visualization stages make it easier to compare different property groups and identify patterns within the dataset.

The project also demonstrates the importance of data cleaning and preprocessing before performing exploratory analysis.

---

## 📁 Project Structure

```text
House-Price-Analysis-using-Pandas/
│
├── house_price_analysis.ipynb
├── enhanced_house_price_dataset.csv
└── README.md
```

---

## ▶️ How to Run

### Option 1 — Google Colab

Open the `house_price_analysis.ipynb` notebook in Google Colab and run the cells sequentially.

### Option 2 — Local Environment

Clone the repository:

```bash
git clone https://github.com/Arun-1909/House-Price-Analysis-using-Pandas.git
```

Navigate to the project directory:

```bash
cd House-Price-Analysis-using-Pandas
```

Install the required libraries:

```bash
pip install pandas matplotlib seaborn jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
house_price_analysis.ipynb
```

---

## 🚀 Future Improvements

Possible extensions to this project include:

* Building a machine learning model for house price prediction
* Performing more advanced statistical analysis
* Creating an interactive dashboard using Power BI
* Connecting the analysis to a PostgreSQL database
* Building an ETL pipeline for automated data processing
* Applying feature engineering for predictive modeling

---

## 📚 What I Learned

Through this project, I gained practical experience in:

* Working with structured datasets
* Data inspection and profiling
* Data cleaning and preprocessing
* Duplicate detection and removal
* Data filtering
* Grouping and aggregation
* Exploratory Data Analysis
* Data visualization
* Using Pandas for practical data analysis

This project strengthened my foundation in Python-based data analysis and provides a starting point for further learning in **SQL, databases, ETL pipelines, and Data Engineering**.

---

## 👤 Author

**Arun Thomas Jacob**

B.Tech Computer Science and Engineering

Interested in **AI Engineering, Data Engineering, Machine Learning, and Data Analytics**.

### 🔗 GitHub

https://github.com/Arun-1909

---

⭐ If you found this project useful, feel free to explore the repository and check out the notebook.
