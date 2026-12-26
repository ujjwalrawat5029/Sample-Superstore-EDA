# Sample Superstore - Exploratory Data Analysis (EDA)

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Sample Superstore dataset to understand sales performance, profitability, customer behaviour and business trends.

## Project Objectives

- Analyse sales and profit across different regions.
- Identify profitable and loss-making products.
- Understand customer purchasing patterns.
- Evaluate the impact of discounts on profitability.
- Analyse shipping performance.
- Identify business opportunities through data-driven insights.

## Tools and Technologies

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Analysis Performed

- Data understanding and exploration
- Data cleaning and preprocessing
- Exploratory Data Analysis
- Regional sales and profitability analysis
- Customer segment and customer profitability analysis
- Product category and sub-category analysis
- Shipping mode performance analysis
- Discount impact on profitability
 
## Key Business Insights

- **Strong Yearly Growth:** Total revenue reached **$2.30M** with **$286.4K** in profit. Annual sales grew **51.5%** from 2014 ($484K) to 2017 ($733K), while annual profit nearly doubled. Q4 is consistently the peak quarter, led by November in sales ($352.5K) and December in profit ($43.4K). 
- **High discounts causing losses:** Discounts are the primary cause for losses. Orders with **0% discount** generated **$321K** in profit (29.5% margin). Once discounts hit **30%**, profitability turns negative (-10.1% margin), and at **45% or higher**, 100% of transactions lose money.
- **Furniture has lowest profit margin%:** While Technology ($836K sales, 17.4% profit margin) and Office Supplies ($719K sales, 17.0% profit margin) drive profitability, **Furniture** generates 32.3% of revenue ($742K) but only a **2.5% profit margin**.
- **Regional Efficiency:** The **West** region leads in both revenue ($725.5K) and profit ($108.4K, 14.9% margin) while maintaining the lowest average discount (10.9%). Conversely, the **Central** region has the lowest margin (7.9%) and highest average discount (24.0%).
- **High Sales doesn't mean high Profits:** Top-selling products and customers are not always profitable—for example, the *Cubify CubeX 3D Printer Double Head Printer* lost **$8,880** across just 3 orders, and top-spending customer `SM-20320` ($25K sales) generated a net loss of **$1,981**.

## Business Recommendations

1. **Cap Discounts at 20%:** Restrict discounts of 30% and above, especially in the Central region and Furniture category, where aggressive discounting consistently reduces margins.
2. **Audit Loss-Making Products & Sub-Categories:** Review pricing, supplier costs, and shipping expenses for **Tables**, **Bookcases**, and high-loss products (e.g., *Cubify CubeX* 3D printers).
3. **Prioritize High-Margin Growth:** Expand marketing toward the **Home Office** segment and **West** region, and stock up ahead of the **September–December** peak demand window.
4. **Focus on the West region and review Central:** The West region brings in the highest sales and profit, so it is a good place to keep growing. Meanwhile, the Central region has the highest average discount (24%) and lowest profit margin, so its pricing needs a closer look.

## Project Files

- `Sample_Superstore_EDA.ipynb` – Complete Jupyter notebook with analysis, code, tables and visualisations.
- `Sample_Superstore.csv` – Original raw dataset.
- `superstore_cleaned.csv` – Cleaned dataset used for analysis.

## Conclusion

This project demonstrates the practical application of Python, Pandas, and Matplotlib to analyze real-world sales data and uncover profitability gaps. By identifying the impact of heavy discounting and loss-making sub-categories, it highlights the ability to turn raw data into clear, data-driven business recommendations.
