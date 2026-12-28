# SWYNEX Task 2 – Analyze Sales and Margins

## Project Overview
This project analyzes a fictional retail sales dataset to evaluate sales performance, costs, gross profit, profit margins, and return rates using Python.

## Dataset Information
- Original Dataset: `retail-sales-raw.csv`
- Original Records: 525
- Number of Columns: 8
- Cleaned Dataset: `SWYNEX_Task1_Cleaned_Retail_Sales(2).csv`
- Cleaned Records: 500

The cleaned dataset was prepared during SWYNEX Task 1 and reused for Task 2 analysis.

## Data Cleaning Summary
- Removed 25 duplicate records.
- Identified and documented 8 missing unit prices.
- Identified and documented 10 invalid dates.
- Standardized category values.
- Preserved missing and invalid values for documentation.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Microsoft Excel
- VS Code

## Business Metrics
- Net Sales = Quantity × Unit Price
- Cost = Quantity × Unit Cost
- Gross Profit = Net Sales − Cost
- Margin Percentage = (Gross Profit / Net Sales) × 100
- Return Rate = (Returned Transactions / Total Transactions) × 100

Returned transactions (`returned = 1`) are excluded from financial calculations.

## Analysis Performed
- Monthly sales and gross profit analysis
- Category-wise profitability analysis
- Region-wise sales analysis
- Detailed month, region, and category analysis
- Return-rate analysis
- Data visualizations

## Validation
The project includes validation checks for:
- Normal calculation case
- Empty dataset case
- Returned transaction exclusion

Expected results and observed results are recorded in the Validation sheet of the Excel workbook.

## Project Deliverables
- `retail-sales-raw.csv` – Original dataset
- `SWYNEX_Task1_Cleaned_Retail_Sales(2).csv` – Cleaned dataset
- `Task2_Sales_Analysis.ipynb` – Python analysis notebook
- `SWYNEX_Task2_Analysis_Workbook.xlsx` – Analysis workbook
- `SWYNEX_Task2_Findings_Report.txt` – Findings report
- `monthly_sales.png` – Monthly sales chart
- `category_profit.png` – Category profit chart
- `region_sales.png` – Regional sales chart
- `category_margin.png` – Category margin chart

## How to Run
1. Install Python and VS Code.
2. Install the required libraries:

   `pip install pandas numpy matplotlib seaborn openpyxl jupyter`

3. Keep both CSV datasets in the project folder.
4. Open `Task2_Sales_Analysis.ipynb` in VS Code.
5. Select the Python kernel.
6. Run all notebook cells from top to bottom.

## Assumptions
- Returned transactions are excluded from net sales and cost.
- Only valid-date records are included in financial analysis.
- Records with missing financial values are excluded from financial calculations.
- Margin percentage is calculated using net sales.

## Limitations
- Missing unit prices may affect the completeness of financial totals.
- Invalid dates are excluded from monthly analysis.
- Results are based on a fictional practice dataset and should not be interpreted as real business performance.

## Project Purpose
To demonstrate practical data cleaning, exploratory data analysis, profitability calculations, validation, and business reporting skills.
