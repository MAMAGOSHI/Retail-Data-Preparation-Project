# Retail-Data-Preparation-Project
# Retail Data Preparation Project

## 1. Project Overview

This project focuses on preparing and cleaning retail sales data using Python. The aim is to demonstrate how raw business data can be explored, cleaned, transformed and prepared for accurate analysis and reporting.

The project uses the Online Retail dataset obtained from Kaggle. It contains information about retail transactions, including invoice numbers, product descriptions, quantities, unit prices, customer IDs and countries.

## 2. Project Objectives

- Explore and understand raw retail datasets.
- Identify missing values, duplicate records and data quality issues.
- Clean and transform data using Python.
- Prepare structured datasets for further analysis.
- Calculate key business performance indicators (KPIs).

## 3. Tools and Technologies

The following tools and libraries were used:

- **Python:** Main programming language.
- **Google Colab:** Development environment.
- **Pandas:** Data manipulation and cleaning.
- **NumPy:** Numerical operations.
- **Matplotlib:** Data visualisation library.
- **GitHub:** Project version control and submission.

## 4. Data Sources

The primary dataset was the Online Retail dataset obtained from Kaggle.

A supporting product reference dataset was created in Excel by extracting product IDs and descriptions from the original sales dataset.

**Note:** The original Online Retail dataset represents UK retail transactions. The supporting product dataset was derived from the original CSV and is not an independent data source.

## 5. Data Cleaning and Preparation

The following activities were performed:

- Removed 5,231 duplicate sales records.
- Removed 3 exact duplicate product records.
- Replaced missing product descriptions with "Unknown Product".
- Replaced missing customer IDs with "Unknown".
- Standardised the invoice number column name.
- Converted invoice dates into datetime format.
- Converted identifier columns into text format.
- Removed unnecessary leading and trailing spaces.
- Investigated and retained zero-price records because they could represent free, promotional or administrative transactions.
- Exported the cleaned datasets into CSV and Excel formats.

## 6. Key Performance Indicators (KPIs)

The following KPIs were calculated using the cleaned sales dataset:

| KPI | Result |
|---|---:|
| Total Revenue | £10,642,110.80 |
| Total Units Sold | 5,645,017 |
| Number of Transactions | 20,726 |
| Average Order Value | £513.47 |
| Unique Customers | 4,339 |

## 7. Project Files

| File | Description |
|---|---|
| Retail_Data_Preparation.ipynb | Jupyter Notebook containing the Python code and analysis. |
| cleaned_sales_data.zip | Compressed cleaned sales dataset in CSV format. |
| cleaned_product_data.xlsx | Cleaned product reference dataset in Excel format. |

## 8. How to Use the Project

1. Download or clone this repository.
2. Extract `cleaned_sales_data.zip` to access the cleaned sales CSV file.
3. Open `Retail_Data_Preparation.ipynb` using Google Colab or Jupyter Notebook.
4. Upload the required datasets into the notebook environment before running the relevant code cells.

## 9. Limitations

The project uses an existing UK retail dataset rather than live data collected from South African business systems. Some customer records do not contain customer IDs, and these were labelled as unknown. Zero-price records were retained after investigation rather than automatically removed.

## 10. Conclusion

This project demonstrates the use of Python for data exploration, data cleaning and preparation. The cleaned datasets and calculated KPIs provide a foundation for further data analysis and business reporting.

**Project:** CAPACITI Data Engineering Practical Project 1  
**Topic:** Python Data Preparation and Data Sources
