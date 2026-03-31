# Arab_Data_Leaders_Competition
Interactive Sales Dashboard built with Power BI, delivering actionable insights on revenue, profit, customer segments, and product performance. The project also implements Row-Level Security (RLS) to provide dynamic data access based on user roles, enhancing real-world business applicability.

## 1-Key Features

1. Sales Overview:
   - Total Sales: Displays overall revenue generated.
   - Total Cost: Tracks total cost associated with sales.
   - Profit: Highlights total net profit.
   - Total Quantity Sold: Shows the volume of products sold.

2. Multi-Page Dashboard Structure:
   - Page 1: High-level KPIs and quarterly performance trends.
   - Page 2: Store-level performance with targets, monthly trends, and top products.
   - Page 3: Customer segmentation, demographic insights, and product-level analysis.

3. Time-Based Analysis:
   - Quarterly trends for average sales and total sales.
   - Monthly performance tracking with variance against targets.
   - Identifies seasonality and performance fluctuations.

4. Store & Target Performance:
   - Store Revenue vs Target comparison.
   - Monthly variance analysis.
   - Helps evaluate store efficiency and goal achievement.

5. Product Performance:
   - Top 10 products based on profit.
   - Product-level breakdown of revenue, profit, quantity sold, and returned.
   - Identifies best and worst performing products.

6. Customer & Category Insights:
   - Category segmentation (e.g., Soft Drinks, Sports Drinks, Tea).
   - Profit distribution by gender.
   - Sales and profit analysis across different age groups.

7. Sales Behavior Analysis:
   - Weekday vs Weekend revenue comparison.
   - Quantity sold vs returned analysis.

8. Row-Level Security (RLS):
   - Manager Role:
     - Full access to all dashboard pages.
     - Can view data across all regions and stores.
   - Salesperson Role:
     - Restricted access based on assigned region.
     - Dashboard dynamically filters data to show only relevant region.
   - Enhances data security and simulates real-world business scenarios.

---

## 2-Tools & Technologies

- Power BI for data modeling and dashboard creation  
- DAX for KPIs and calculated measures  
- Data Modeling (Relationships & Star Schema)  
- Row-Level Security (RLS) for role-based access control  
- Data Visualization techniques for storytelling  

---

## 3-Questions (KPI'S)

- What is the total sales, cost, and profit?
- How does performance vary across quarters and months?
- Which stores are achieving their targets?
- What is the monthly variance between actual and target?
- Which products generate the highest profit?
- What are the top and bottom performing products?
- How do sales differ between weekdays and weekends?
- What is the customer distribution across categories?
- How does profit vary by gender and age groups?
- What is the quantity sold vs returned?
- How does performance differ by region (RLS-based view)?

---

## 4-Purpose

The dashboard aims to simulate a real-world sales analytics solution by combining business performance tracking with secure data access. It helps stakeholders such as managers and sales representatives gain relevant insights based on their roles, enabling better decision-making and performance evaluation.

---

## 5-Dashboard

### Page 1
![Dashboard](https://github.com/NEXMK/Arab_Data_Leaders_Competition/blob/main/Screenshot%202026-03-31%20111617.png)

### Page 2
![Dashboard](https://github.com/NEXMK/Arab_Data_Leaders_Competition/blob/main/Screenshot%202026-03-31%20111702.png)

### Page 3
![Dashboard](https://github.com/NEXMK/Arab_Data_Leaders_Competition/blob/main/Screenshot%202026-03-31%20111733.png)

### Navigation Pane 
![Dashboard](https://github.com/NEXMK/Arab_Data_Leaders_Competition/blob/main/Screenshot%202026-03-31%20113332.png)

### Data Modeling
![Dashboard](https://github.com/NEXMK/Arab_Data_Leaders_Competition/blob/main/Screenshot%202026-03-31%20113405.png)
