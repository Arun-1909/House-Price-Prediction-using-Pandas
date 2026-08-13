House Price Data Analysis Using Pandas

Project Overview

This project performs an end-to-end exploratory data analysis (EDA) of a
house price dataset using Python and Pandas in Google Colab.

The analysis covers loading the dataset, understanding its structure,
preprocessing and cleaning the data, removing duplicate records,
identifying irrelevant columns, filtering records, performing
aggregations, exploring relationships between variables, and creating
visualizations.

Dataset

Dataset: enhanced_house_price_dataset.csv

The dataset contains house-related information such as:

Area

Bedrooms

Bathrooms

Stories

Parking

Age

City

Furnishing

Main Road

Guest Room

Basement

Water Supply

Air Conditioning

Preferred Tenant

Locality Rating

Price

The notebook is designed to work with the dataset mounted through Google
Drive in Google Colab.

Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Google Colab

Google Drive

Project Workflow

1. Import Required Libraries

The required Python libraries are imported for data manipulation,
numerical operations, and visualization.

2. Mount Google Drive

Google Drive is mounted in Google Colab so that the dataset can be
accessed.

3. Load the Dataset

The CSV file is loaded into a Pandas DataFrame using pd.read_csv().

4. Initial Data Overview

The dataset is explored using:

head()

tail()

sample()

shape

columns

info()

describe()

These operations help understand the size, structure, columns, data
types, and statistical characteristics of the dataset.

5. Data Preprocessing and Cleaning

The dataset is checked for:

Missing values

Duplicate records

Unique values

Data types

Potentially invalid values

Potentially irrelevant columns

Categorical values can also be standardized where appropriate.

6. Duplicate Removal

Duplicate records are identified using duplicated() and removed using
drop_duplicates().

7. Irrelevant Column Identification

Columns that do not contribute to the analysis are identified and
removed when appropriate.

8. Data Filtering

Pandas filtering is used to answer questions such as:

Which houses have more than a certain number of bedrooms?

Which houses have prices above a selected value?

Which houses belong to a particular city?

Which are the most expensive houses?

Which are the largest houses?

Which are the least expensive houses?

9. Data Aggregation

groupby() and agg() are used to generate summaries such as:

Average price by city

Average area by city

Number of houses by city

Detailed city-level statistics

Price by furnishing type

Price by number of bedrooms

10. Exploratory Data Analysis

EDA is performed to investigate relationships between important
variables, including:

Area and price

Bedrooms and price

City and price

Locality rating and price

Furnishing type and price

11. Data Visualization

The project includes visualizations such as:

House price distribution

Area vs. house price scatter plot

Average house price by city

House price by number of bedrooms

Average price by locality rating

House price by furnishing type

Correlation heatmap

These visualizations make patterns and relationships in the dataset
easier to understand.

Project Structure

House Price Data Analysis/
│
├── enhanced_house_price_dataset.csv
├── pandaproj_with_titles.ipynb
└── README.md

How to Run

Open pandaproj_with_titles.ipynb in Google Colab.

Upload or mount the dataset through Google Drive.

Update the dataset path in the dataset-loading cell if required.

Run the notebook cells sequentially.

Review the outputs, aggregation tables, EDA results, and
visualizations.

The cleaned dataset can be saved as a new CSV file from the final
notebook section.

Learning Objectives

This project demonstrates practical use of Pandas for:

Reading CSV datasets

Inspecting datasets

Understanding data types

Detecting missing values

Detecting and removing duplicates

Selecting and filtering data

Sorting data

Grouping data

Performing aggregations

Conducting exploratory data analysis

Creating data visualizations

Exporting cleaned data

Conclusion

The project demonstrates a complete basic data-analysis workflow using
Pandas. Starting from a raw house price dataset, the data is inspected
and cleaned before being filtered, aggregated, analyzed, and visualized.

The resulting analysis helps identify patterns in house prices based on
factors such as area, bedrooms, city, furnishing type, and locality
rating.
