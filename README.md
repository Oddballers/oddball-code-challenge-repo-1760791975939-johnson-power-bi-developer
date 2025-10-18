# oddball-code-challenge-repo-1760791975939-johnson-power-bi-developer

# Coding Challenge

## Problem Description
Hello Mike, for the Power BI Developer position, you are tasked with creating an interactive dashboard using Power BI. This challenge is designed to assess your skills in DAX, data modeling, and SQL, and it is categorized as an intermediate level challenge.

## Requirements
- Create a Power BI report that includes at least two interactive dashboards.
- Use the provided SQL data source to create the data model.
- Write DAX measures to calculate total sales and average sales per product.
- Optimize the performance of the report for better loading times.
- Ensure the dashboard is user-friendly and visually appealing.

## Technical Specifications  
- You must use Power BI Desktop for this challenge.
- You should connect to a SQL Server database using the provided connection string.
- Focus on creating a clean and efficient data model.

## Starter Files

### File 1: SalesData.sql
```sql
CREATE TABLE Sales (
    SaleID INT PRIMARY KEY,
    ProductName VARCHAR(100),
    QuantitySold INT,
    SaleAmount DECIMAL(10, 2),
    SaleDate DATE
);

INSERT INTO Sales (SaleID, ProductName, QuantitySold, SaleAmount, SaleDate) VALUES 
(1, 'Widget A', 10, 150.00, '2023-01-01'),
(2, 'Widget B', 5, 75.00, '2023-01-02'),
(3, 'Widget C', 8, 120.00, '2023-01-03'),
(4, 'Widget A', 12, 180.00, '2023-01-04'),
(5, 'Widget B', 7, 105.00, '2023-01-05');
```

### File 2: DataModel.pbix  
```plaintext
# Power BI Desktop file content
# This file includes a data model with the Sales table and relationships to other tables.
# Note: The model is incomplete and contains intentional issues with relationships.
```

### File 3: DAXMeasures.txt
```plaintext
TotalSales = SUM(Sales[SaleAmount])
AverageSalesPerProduct = AVERAGE(Sales[SaleAmount])
SalesCount = COUNTROWS(Sales)

# Note: There is an intentional error in the calculation of AverageSalesPerProduct.
```

## Sample Data (if applicable)
Here is the sample data in CSV format that you can use for testing:

```csv
SaleID,ProductName,QuantitySold,SaleAmount,SaleDate
1,Widget A,10,150.00,2023-01-01
2,Widget B,5,75.00,2023-01-02
3,Widget C,8,120.00,2023-01-03
4,Widget A,12,180.00,2023-01-04
5,Widget B,7,105.00,2023-01-05
```

## Evaluation Criteria
- Correctness of DAX formulas.
- Efficiency of data model.
- Quality and interactivity of dashboards.
- Overall presentation and usability of the report.

## Submission Instructions
Please submit your Power BI report (PBIX file) along with a document detailing your DAX measures and any assumptions made during the challenge. Ensure the files are named appropriately and submitted in a ZIP format.