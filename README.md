# Walmart Sales Data Analysis Project

This project is an end-to-end data analysis solution designed to extract meaningful business insights from Walmart sales data. It leverages **Python** for data processing, **MySQL** for database operations, and structured analytical approaches to solve real-world business problems.

This project is ideal for aspiring data analysts who want hands-on experience with **data cleaning, transformation, SQL querying, and building a simple data pipeline**.

---

## Project Steps

### 1. Set Up the Environment

**Tools Used:** Visual Studio Code (VS Code), Python, MySQL  
**Goal:** Create a well-structured workspace in VS Code and organize project directories for efficient development and data handling.

---

### 2. Download Walmart Sales Data

- **Dataset Source:** Kaggle  
- Store the dataset in the `data/` folder for easy access.

---

### 3. Install Required Libraries and Load Data

Install dependencies:

```bash
pip install pandas numpy sqlalchemy pymysql
```

Load the dataset into a Pandas DataFrame for preprocessing and analysis.

---

### 4. Explore the Data

**Goal:** Understand the dataset structure and identify potential issues.

**Key methods used:**

- `.info()`  
- `.describe()`  
- `.head()`  

---

### 5. Data Cleaning

Performed essential preprocessing steps:

- Removed duplicate records  
- Handled missing values (dropped or filled where necessary)  
- Corrected data types (e.g., dates, numeric fields)  
- Cleaned and formatted currency columns  
- Validated the dataset for consistency  

---

### 6. Feature Engineering

Created new features to enhance analysis:

- Added **Total Amount** column:

```python
total_amount = unit_price * quantity
```

This simplifies aggregation and SQL-based analysis.

---

### 7. Load Data into MySQL

- Established connection using **SQLAlchemy + PyMySQL**  
- Created tables and inserted cleaned data  
- Verified data using SQL queries  

---

### 8. SQL Analysis: Business Problem Solving

Used **MySQL queries** to answer key business questions:

- Revenue trends across branches and product categories  
- Best-selling product categories  
- Sales performance by city, time, and payment method  
- Peak shopping hours and customer buying behavior  
- Profit margin analysis by branch and category  

All queries are documented in the `sql_queries/` folder.

---
