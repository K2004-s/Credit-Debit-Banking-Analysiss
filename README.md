<div align="center">

# 🏦 DEBIT & CREDIT BANKING ANALYTICS DASHBOARD

### Transforming Banking Transactions into Business Insights 📊

![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)

</div>

---

## 📌 About the Project

The Debit & Credit Banking Analytics Dashboard is a data analytics project developed to analyze banking transactions and understand customer transaction patterns.

This project focuses on analyzing **100,000 banking transactions** using Excel, SQL, Power BI and Tableau.

The main objective is to monitor credit and debit activities, evaluate transaction trends, compare bank-wise and branch-wise performance, and identify high-risk and suspicious transactions.

---

## 🎯 Project Objectives

- Analyze credit and debit transaction amounts.
- Calculate important banking KPIs.
- Compare credit and debit activities.
- Analyze monthly transaction growth.
- Identify bank-wise transaction performance.
- Compare branch-wise transaction activities.
- Analyze different transaction methods.
- Identify high-risk and suspicious transactions.

---

## 📊 Key Performance Indicators

| KPI | Description |
|---|---|
| 💰 Total Credit Amount | Total amount credited through transactions |
| 💸 Total Debit Amount | Total amount debited through transactions |
| ⚖️ Credit-to-Debit Ratio | Comparison of credit and debit amounts |
| 📈 Net Transaction Amount | Difference between total credit and debit amounts |
| 🔄 Transaction Volume | Total number of banking transactions |

---

## 🛠️ Tools & Technologies

| Technology | Application |
|---|---|
| Microsoft Excel | Data cleaning, Pivot Tables, KPI calculations and dashboard |
| SQL / MySQL | Transaction queries, aggregation and data analysis |
| Power BI | Interactive dashboard and data visualization |
| Tableau | KPI cards, charts and interactive dashboard |

---

## 🔄 Project Workflow

### 1. 📗 Excel – Data Cleaning & Dashboard

- Cleaned transaction data.
- Handled blank and incorrect values.
- Sorted and filtered transactions.
- Used filters for bank, branch, month, transaction type and transaction method.
- Created Pivot Tables to summarize credit amount, debit amount and transaction volume.
- Calculated important banking KPIs.
- Analyzed monthly, bank-wise and branch-wise transactions.
- Identified high-risk and suspicious transactions.

 # 📈 2. POWER BI – DEBIT & CREDIT DASHBOARD

![Power BI](https://img.shields.io/badge/Power_BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

### 🛠️ Activities Performed

**1. Data Import & Transformation**
- Imported banking transaction datasets into Power BI.
- Cleaned and transformed data using Power Query.
- Handled missing and null values.
- Prepared data for dashboard development.

**2. DAX & KPI Development**
Created DAX measures to calculate important banking metrics:

- Total Credit Amount
- Total Debit Amount
- Credit-to-Debit Ratio
- Net Transaction Amount

**3. Dashboard Visualizations**
- Created KPI cards to display important banking metrics.
- Developed charts for transaction analysis.
- Analyzed bank-wise transaction amounts.
- Compared branch-wise transaction activities.
- Visualized transaction trends and patterns.

**4. Interactive Features**
- Added slicers and filters.
- Enabled analysis based on different categories.
- Applied currency and percentage formatting.
- Improved dashboard layout and alignment.

**🎯 Final Outcome**

Developed an interactive Power BI dashboard to analyze credit and debit transactions, monitor banking activities, and identify important transaction patterns.

# 📊 3. TABLEAU – DEBIT & CREDIT DASHBOARD

![Tableau](https://img.shields.io/badge/Tableau-Dashboard-E97627?style=for-the-badge&logo=tableau&logoColor=white)

### 🛠️ Activities Performed

**1. Data Connection**
- Connected banking transaction data to Tableau.
- Prepared the dataset for analysis and visualization.

**2. Calculated Fields & KPIs**
Created calculated fields for important banking metrics:

- Total Credit Amount
- Total Debit Amount
- Credit-to-Debit Ratio
- Net Transaction Amount

**3. KPI Cards & Visualizations**
- Developed KPI cards to display key banking metrics.
- Created charts to analyze transaction activities.
- Visualized bank-wise transaction performance.
- Analyzed branch-wise transaction amounts.
- Created visualizations for transaction methods and trends.

**4. Filters & Interactivity**
- Added interactive filters.
- Enabled analysis across different transaction categories.
- Improved dashboard navigation and usability.

**5. Dashboard Formatting**
- Adjusted chart alignment and sizing.
- Improved the placement of KPI cards and visualizations.
- Applied consistent formatting.
- Designed a clean and professional dashboard.

**🎯 Final Outcome**

Developed an interactive Tableau dashboard to visualize banking transaction patterns, compare credit and debit activities, and understand bank-wise and branch-wise performance. 



### 4. 🗄️ SQL – Data Analysis

Used SQL queries to retrieve, filter, group and analyze banking transaction records.

**SQL concepts used:**

- SELECT
- WHERE
- SUM()
- COUNT()
- GROUP BY
- ORDER BY
- Data aggregation
- Data validation

**Example SQL Queries:**

```sql
-- Total Credit Amount
SELECT SUM(Amount) AS Total_Credit
FROM banking_data
WHERE Transaction_Type = 'Credit';

-- Total Debit Amount
SELECT SUM(Amount) AS Total_Debit
FROM banking_data
WHERE Transaction_Type = 'Debit';

-- Bank-wise Transaction Analysis
SELECT Bank_Name, SUM(Amount) AS Total_Transaction
FROM banking_data
GROUP BY Bank_Name;

-- Branch-wise Transaction Analysis
SELECT Branch_Name, SUM(Amount) AS Total_Transaction
FROM banking_data
GROUP BY Branch_Name;

-- Transaction Method Analysis
SELECT Transaction_Method, COUNT(*) AS Total_Transactions
FROM banking_data
GROUP BY Transaction_Method;


