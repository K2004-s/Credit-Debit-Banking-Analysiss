# 💳 Debit & Credit Analytics Dashboard

<p align="center">
  <img src="https://img.shields.io/badge/PROJECT-DEBIT%20%26%20CREDIT-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/DOMAIN-BANKING-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/STATUS-COMPLETED-brightgreen?style=for-the-badge">
</p>

---

## 📌 Project Overview

The Debit & Credit Analytics Dashboard is a banking data analytics project designed to analyze financial transactions, credit amounts, debit amounts, transaction methods, bank performance and branch-wise transaction activities.

The project uses **Microsoft Excel, SQL, Power BI and Tableau** to transform raw banking transaction data into meaningful business insights and interactive dashboards.

### Project Highlights

- Monitor total credit and debit transactions.
- Analyze bank-wise and branch-wise transactions.
- Compare credit and debit performance.
- Analyze monthly transaction trends.
- Identify different transaction methods.
- Identify high-risk and suspicious transactions.
- Support data-driven financial decisions.

---

## 🎯 Project Objectives

1. Analyze total credit amounts.
2. Monitor total debit amounts.
3. Compare credit and debit transactions.
4. Analyze bank-wise transaction performance.
5. Compare branch-wise transaction activities.
6. Identify monthly transaction trends.
7. Analyze high-risk and suspicious transactions.

---

## 🛠️ Tools & Technologies

| Tools | Purpose |
|---|---|
| Microsoft Excel | Data cleaning, Pivot Tables and analysis |
| SQL | Data querying and KPI calculations |
| Power BI | Interactive dashboard development |
| Tableau | Data visualization and dashboard creation |

---

## 📊 Key Performance Indicators (KPIs)

| KPI | Description |
|---|---|
| Total Credit Amount | Total amount credited through transactions |
| Total Debit Amount | Total amount debited through transactions |
| Credit-to-Debit Ratio | Comparison of credit and debit amounts |
| Net Transaction Amount | Difference between credit and debit amounts |

---

## 📈 Dashboard Analysis

### 1. Excel Dashboard

- Data cleaning and handling missing values.
- Sorting and filtering transactions.
- Pivot Tables for credit and debit analysis.
- KPI calculations.
- Monthly transaction analysis.
- Bank-wise and branch-wise analysis.

### 2. Power BI Dashboard

- Data import and cleaning using Power Query.
- DAX measures for important KPIs.
- Interactive charts and visualizations.
- Bank-wise and branch-wise analysis.
- Slicers and interactive filters.
- Professional dashboard formatting.

### 3. Tableau Dashboard

- Banking data connection.
- Calculated fields for important KPIs.
- KPI cards.
- Charts for banks and branches.
- Transaction method analysis.
- Interactive filters and visualizations.

---

## 🗄️ SQL Analysis

SQL was used to retrieve, filter, group and analyze banking transaction data.

### 1. Total Credit Amount

```sql
SELECT SUM(Amount) AS Total_Credit_Amount
FROM banking_data
WHERE Transaction_Type = 'Credit';
