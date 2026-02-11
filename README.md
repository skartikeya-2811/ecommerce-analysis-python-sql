  # 🛒 E-commerce Sales & Customer Analytics | Business Intelligence & Growth Insights

Analyzing customer demand, sales performance, seller contribution, and retention trends to support strategic decision-making using SQL, Python, and MySQL.

---

## Table of Contents
- One-Line Summary  
- Overview  
- Problem Statement  
- Dataset  
- Tools and Technologies  
- Methods  
- Key Insights  
- Project Structure   
- How to Run This Project  
- Final Recommendations  
- Author  
- Contact  

---

## One-Line Summary
A comprehensive e-commerce analytics project leveraging SQL-based business queries, Python ETL pipelines, and KPI reporting to evaluate sales growth, seller performance, and customer retention.

---

## Overview
In today’s highly competitive e-commerce landscape, marketplaces must continuously monitor customer behavior, category performance, payment trends, and seller efficiency to remain profitable.

This project analyzes transactional, customer, product, and payment data to deliver actionable insights across key business dimensions such as:

- Revenue contribution by category  
- Geographic demand distribution  
- Seller benchmarking  
- Customer loyalty and repeat purchases  
- Growth trends over time  

The project integrates data ingestion, SQL-driven analysis, KPI reporting, and business interpretation to support executive-level decision-making.

---

## Problem Statement
Large e-commerce organizations often struggle with limited visibility into:

- Customer purchasing patterns  
- Product category revenue drivers  
- Seller contribution and ranking  
- Payment behavior such as installment usage  
- Customer retention and repeat purchase activity  
- Year-over-year growth performance  

Without a centralized analytics framework, business decisions in marketing, inventory planning, and strategic growth remain reactive rather than data-driven.

This project aims to:

- Identify demand hotspots across customer regions  
- Evaluate category-level sales contribution  
- Rank sellers based on revenue generation  
- Measure retention and high-value customer behavior  
- Track cumulative and YoY sales growth trends  

---

## Dataset
The dataset consists of multiple structured CSV files loaded into a MySQL database, including:

- Customer demographic and location data  
- Order transaction history  
- Product category details  
- Sales and revenue information  
- Delivery and logistics records  
- Payment and installment transaction data  

⚠️ Due to dataset size, raw CSV files are not included in this repository.

---

## Tools and Technologies
- **Programming Language:** Python  
- **Libraries:** Pandas, NumPy, MySQL Connector  
- **Database:** MySQL  
- **Query Language:** SQL  
- **Environment:** Jupyter Notebook, VS Code  
- **Version Control:** Git & GitHub  
- **Reporting:** PDF Business Report  

---

## Methods
- Data ingestion from CSV files into MySQL using Python automation  
- Data cleaning (null handling, schema formatting, type conversion)  
- SQL-based analysis across customer, order, seller, and revenue dimensions  
- KPI development for growth, retention, and seller performance  
- Advanced analytics including moving averages and retention measurement  
- Business-focused reporting aligned with real corporate use cases  

---

## Key Insights
Key analytical outcomes from this project include:

- Identification of high-demand customer regions by city and state  
- Product categories contributing the highest share of total revenue  
- Installment payment trends reflecting affordability-driven purchasing  
- Top-performing sellers ranked by total revenue contribution  
- Monthly and yearly order growth trends, including cumulative performance  
- Customer retention rate based on repeat purchases within six months  
- High-value customers driving significant annual spending  

---

## Project Structure
```text
ecommerce-analytics-project/
│
├── data/                                # Raw data (not included)
│
├── notebooks/
|   ├── data_ingestion(csv_to_mysql).ipynb
│   ├── ecommerce_analysis.ipynb
│
├── scripts/
│   ├── ingestion_mysql.py
|
|
├── README.md
├── Ecommerce_Business_Problem_Statement.pdf


```

---


## How to Run This Project
1. Clone the repository:

```bash
git clone <repository-url>
```

2. Place raw CSV files inside the `data/` directory  

3. Run the MySQL ingestion script:

```bash
python scripts/ingestion_mysql.py
```

4. Execute SQL queries inside MySQL Workbench or via notebook  

5. Open the Jupyter notebooks for analysis:

```bash
jupyter notebook
```

6. Review the final business report for insights and recommendations  

⚠️ Note: A `requirements.txt` file is not included. Ensure required Python libraries are installed.

---

## Final Recommendations
Based on the analysis, the following actionable recommendations support business growth:

- Strengthen marketing focus on high-demand geographic regions  
- Optimize inventory allocation based on category revenue contribution  
- Enhance partnerships with top-performing sellers driving major revenue  
- Monitor installment payment behavior for pricing and affordability strategy  
- Invest in loyalty initiatives targeting high-value repeat customers  
- Use retention insights to reduce churn and improve long-term profitability  

---

## Author
**Kartikeya Sharma**  
Data Analyst | E-commerce Analytics Portfolio Project  

---

## Contact
📧 Email: *skartikeya142@gmail.com*    
💻 GitHub: *https://github.com/skartikeya-2811?tab=repositories*  

---


