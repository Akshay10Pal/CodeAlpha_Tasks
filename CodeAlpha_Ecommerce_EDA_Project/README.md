# E-commerce Sales Analysis (EDA Project)

## Project Overview
This project is a detailed **Exploratory Data Analysis (EDA)** on a sample E-commerce dataset with 100 orders.  
The goal is to analyze sales patterns, product performance, discounts, profit margins, payment methods, and generate actionable business insights.

**Tools & Libraries Used:**
- Python (Pandas, NumPy)
- Matplotlib & Seaborn (Visualization)
- Jupyter Notebook

---

## Dataset Description
The dataset contains 100 orders with the following columns:

| Column Name       | Description |
|------------------|-------------|
| Order_ID          | Unique ID of each order |
| Order_Date        | Date of the order |
| Customer_Name     | Name of the customer |
| City              | Customer city |
| Product           | Product name |
| Category          | Product category |
| Quantity          | Number of units ordered |
| Price             | Price per unit |
| Discount(%)       | Discount applied |
| Total_Sales       | Total sales value (Quantity * Price - Discount) |
| Profit            | Profit earned on the order |
| Payment_Method    | Payment method used |

---

## EDA Steps
1. Loaded dataset and checked structure, missing values, and descriptive statistics.
2. Explored **sales trends over time** (daily/monthly analysis).
3. Analyzed **category-wise and city-wise sales performance**.
4. Identified **best-selling and most profitable products**.
5. Studied **discount impact on profit**.
6. Created **correlation heatmaps** to understand numeric relationships.

---

## Key Insights
- Electronics is the highest revenue-generating category.  
- Kolkata , Mumbai and Delhi are top cities contributing maximum sales.  
- Headphones and Router are the top-selling products by quantity ; Smartphones & T-Shirts are most profitable items.  
- Orders with discounts above 10% have lower average profit.   
- Total Sales positively correlate with Quantity and Price; Discount negatively correlates with Profit.

---

## Business Recommendations
1. Focus on high-profit products like Electronics.  
2. Target marketing and inventory to top cities: Mumbai & Delhi.  
3. Optimize discount strategy for profitability.  
4. Encourage digital payments over COD.  
5. Monitor high-price outliers for accuracy.

---

## Visualizations
All charts and graphs are available in the **images/** folder of this repository.  
Examples:
- Category-wise sales ![Category Sales](Images/category_sales.png)
- Most Profitable Product ![Most Profitable Product](Images/most_profitable_product.png) 
- Correlation heatmap ![Correlation Heatmap](Images/correlation.png)
- Sales vs Profit ![Sales vs Profit](Images/sales_vs_profit.png)

---

## Future Work
- Include more orders/months for better seasonality analysis.  
- Add customer behavior, returns, and marketing channel data.  
- Build an interactive dashboard (Tableau / Power BI) for dynamic insights.  

---

## Author
**Akshay Pal**  
- EDA & Predictive Analysis  
- GitHub: (https://github.com/Akshay10Pal) 
- LinkedIn: (http://www.linkedin.com/in/akshay-pal-10165730a)
