# supermarket-sales-analysis-dashboard
Supermarket sales analysis using Python (pandas) and an interactive Excel dashboard with pivot tables, charts and slicers.
# Supermarket Sales Analysis Dashboard

## Project Overview
Analysis of supermarket sales data to understand product category performance, outlet comparison and sales patterns. The data was cleaned and analysed in Python (pandas), and the interactive dashboard was built in Excel using pivot tables, charts and slicers.

## Tools Used
- Python (pandas, numpy), Jupyter Notebook
- Microsoft Excel (Pivot Tables, Charts, Slicers)

## Dashboard
![Dashboard](dashboard.png)

## Data Cleaning
- Standardised Item Fat Content values (LF, low fat, reg) into Low Fat and Regular
- Replaced zero Item Visibility values with the average visibility of the same item
- Item Weight (1,463 missing values) was not needed for the analysis

## Key Insights
- Total sales: 12,01,681.49 | Average sales per record: 140.99 | Average item visibility: 0.0707
- The top 4 categories (Fruits and Vegetables, Snack Foods, Household, Frozen Foods) contribute 50.6% of total sales
- Fruits and Vegetables is the highest-selling category and Seafood is the lowest
- Supermarket Type1 generates the highest total sales
- Low Fat products sell about twice as much as Regular products in every outlet
- There is no meaningful relationship between item visibility and sales (correlation about -0.006)
- No outliers were found in sales using the IQR method

## Files
- `supermarket_sales_analysis.ipynb` : Python analysis
- `Supermarket_Sales_Dashboard.xlsx` : Excel dashboard
- `dashboard.png` : Dashboard screenshot
