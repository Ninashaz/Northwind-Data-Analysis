# Excel: Northwind Data Analysis

## 📁 Project Overview

This project involves analyzing the **Northwind Traders** dataset using Microsoft Excel. The goal is to perform data lookups, calculate sales metrics, and create pivot tables and charts to derive business insights.

---

## 🧾 Files Included

- `excel4.xlsx`: The main Excel file containing multiple sheets:
  - `Category`
  - `Product`
  - `OrderDetails`
  - Multiple pivot charts (`Chart 1` to `Chart 7`)

---

## 🧠 Tasks Performed

### 1. **Lookup Customer and Order Date**
- Used `XLOOKUP` to pull `CustomerID` and `OrderDate` from the `Orders` table into the `OrderDetails` table using the `OrderID` column.

### 2. **Calculate Sales per Row**
- Calculated the sales amount for each row in `OrderDetails` using:
  ```
  Sale = (UnitPrice * Quantity) * (1 - Discount)
  ```

### 3. **Add Category Name to Products**
- Used `XLOOKUP` to pull `CategoryName` from the `Categories` table into the `Products` table using the `CategoryID` column.

### 4. **Add Category Name to Order Details**
- Used `XLOOKUP` to pull `CategoryName` from the `Products` table into the `OrderDetails` table using the `ProductID` column.

### 5. **Pivot Table & Chart Analysis**
Created the following analyses using PivotTables and PivotCharts:

- **Seasonal Sales Trend**
- **Monthly Sales Trend**
- **Top-Selling Products**
- **Top-Selling Categories**
- **Top Customers by Purchase Volume**
- **Sales by Category per Season**
- **Monthly Sales Trend per Category**

### 6. **Price Difference Explanation**
- The unit prices in the `OrderDetails` table differ from those in the `Products` table because:
  - The `Products` table shows **current prices**.
  - The `OrderDetails` table reflects **historical prices** at the time of each order, which may have changed over time due to promotions, inflation, or other factors.

---

## 📊 Key Insights

- **Beverages** and **Dairy Products** are the top-selling categories.
- **Qtr1** (Quarter 1) had the highest sales.
- **QUICK**, **ERNSH**, and **SAVEA** are the top customers by total sales.
- Product prices vary over time, as reflected in the `OrderDetails` table.

---

## 🛠 Tools Used

- **Microsoft Excel**
- **XLOOKUP** for data integration
- **PivotTables** and **PivotCharts** for visualization
- Basic arithmetic for sales calculations

---

<img width="897" height="538" alt="Screenshot 2025-08-28 at 15 05 14" src="https://github.com/user-attachments/assets/2b96d471-bb73-4849-86b2-b86d8db725b7" />

## 📌 Note

This exercise demonstrates how to use Excel for data integration, calculation, and visualization—essential skills for data analysis.

---

## 📬 Contact

If you have any questions or suggestions, feel free to reach out!

--- 
