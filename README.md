# Online Retail Sales Analysis

## Project Overview

This project explores an online retail dataset to analyse sales performance and transaction patterns.

The aim of the project is to identify trends in revenue, understand which products and countries contribute most to sales, and investigate transaction patterns and data quality issues.

Python was used to clean, prepare and analyse the data, with visualisations created to communicate the main findings.

### Project Objectives

- Analyse monthly revenue trends over time
- Identify the highest-revenue products
- Compare revenue across different countries
- Examine the distribution of transaction values
- Investigate unusual transactions
- Identify data quality issues and limitations

## Dataset

The dataset used is the **Online Retail Dataset** from the UCI Machine Learning Repository.

It contains transactions from a UK-based online retailer between December 2010 and December 2011.

The dataset includes the following columns:

- `InvoiceNo` – Invoice number identifying each transaction
- `StockCode` – Product code
- `Description` – Product description
- `Quantity` – Number of units purchased
- `InvoiceDate` – Date and time of the transaction
- `UnitPrice` – Price per unit in GBP (£)
- `CustomerID` – Customer identification number
- `Country` – Country where the customer is based

Dataset source: [https://archive.ics.uci.edu/dataset/352/online+retail](https://archive.ics.uci.edu/dataset/352/online+retail)

## Tools and Technologies

- Python
- Pandas
- Matplotlib
- Jupyter Notebook
- Visual Studio Code

## Data Cleaning and Preparation

Before conducting the analysis, the dataset was inspected and prepared to improve its consistency and reliability.

The preparation process included:

- Checking for missing values
- Investigating duplicate records
- Reviewing negative and zero quantities and unit prices
- Investigating unusual transactions
- Separating non-product adjustments from ordinary product sales where appropriate
- Creating a revenue column by multiplying quantity by unit price

Some records were retained for investigation rather than automatically removed, as their meaning could not always be confirmed from the available information.

## Analysis and Visualisations

The project includes analysis of:

- Monthly revenue trends
- Top 10 countries by revenue
- Top 10 products by revenue
- Distribution of transaction revenue

Visualisations were used to identify patterns and communicate the results of the analysis.

## Key Findings

- The United Kingdom accounted for approximately 84.5% of total revenue, showing a strong reliance on the domestic market.
- The highest-revenue products included Regency Cakestand 3 Tier, White Hanging Heart T-Light Holder and Party Bunting.
- Most transactions generated relatively low revenue, while a smaller number of transactions had considerably higher values.
- Average transaction revenue was approximately £508.63.
- The average quantity per transaction was approximately 273 units.

## Limitations

- The dataset covers approximately one year, making it difficult to identify long-term trends or establish reliable seasonal patterns.
- December 2011 contains incomplete transaction records, so its revenue should not be directly compared with complete months.
- Missing customer IDs limit the ability to conduct complete customer-level analysis.
- Some unusual transactions and duplicate records could not be fully explained using the available information.

## How to Run the Project

1. Clone or download this repository.
2. Download the Online Retail dataset from the UCI Machine Learning Repository.
3. Place the dataset in the appropriate project folder.
4. Open the Jupyter Notebook in Visual Studio Code or Jupyter.
5. Install the required Python libraries if they are not already installed.
6. Run the notebook cells in order to reproduce the analysis.

---

**Author:** Kevin Nguyen
