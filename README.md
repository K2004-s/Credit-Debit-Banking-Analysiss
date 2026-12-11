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

### 2. 🗄️ SQL – Data Analysis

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

