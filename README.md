# Retail Sales Data Analysis

## Project Overview
This project explores retail transaction data to understand sales performance, product contribution, customer purchasing behavior, cancellations, and geographic patterns. It includes a documented data-cleaning workflow, exploratory data analysis (EDA), and RFM customer segmentation.

## Project Objectives
- Investigate data quality and document cleaning decisions.
- Analyze gross and net sales, invoice values, and temporal sales patterns.
- Identify high-performing products and cancellation patterns.
- Evaluate customer value using revenue, invoice frequency, and average order value.
- Segment identifiable customers using Recency, Frequency, and Monetary (RFM).
- Compare revenue and customer metrics across countries.

## Dataset
- Initial size: **525,461 rows × 8 columns**
- Final cleaned size: **515,668 rows × 9 columns**
- Analysis period: **1 December 2009 – 9 December 2010**
- The dataset contains invoice-level transaction records, product identifiers and descriptions, quantities, prices, customer IDs, and countries.

> The raw dataset is not included in this repository. Add the source file locally if you want to rerun the notebooks, and update the loading path accordingly.

## Repository Structure
```text
Retail-Sales-Analysis/
├── README.md
├── notebooks/
│   ├── 01_Cleaning_Exploration.ipynb
│   └── 02_EDA.ipynb
├── reports/
│   └── Retail_Sales_Analysis_Report.pdf
└── images/
    └── charts/
```

## Workflow
### 1. Data Cleaning & Exploration
- Removed **6,865 exact duplicate rows**.
- Retained non-identical repeated `Invoice`–`StockCode` combinations because they may represent valid repeated product lines.
- Removed **2,928 rows** where both `Customer ID` and `Description` were missing. These records had zero `Price` and zero calculated revenue; the decision is an analytical assumption because their exact nature cannot be confirmed from the available columns.
- Retained **104,905 rows** with missing `Customer ID`; these are excluded only from customer-specific analysis.
- Retained cancellation/return transactions for separate analysis.
- Created `TotalPrice = Quantity × Price`.
- Validated the final dataset: no exact duplicates and no calculation mismatches.

### 2. Exploratory Data Analysis
- Overall sales and invoice value distribution.
- Monthly, weekday, hourly, and weekday-hour sales patterns.
- Product quantity and revenue rankings.
- Cancellation and returned-quantity analysis.
- Customer revenue, invoice frequency, and average order value.
- RFM customer segmentation.
- Country-level revenue, customer counts, and revenue per customer.

## Key Findings
| Metric | Result |
|---|---:|
| Gross positive line-item sales | 10,272,136.23 |
| Net sales, including negative transactions | 9,505,775.56 |
| Positive-value invoices | 20,952 |
| Average positive invoice value | 490.27 |
| Distinct invoices | 25,888 |
| Units sold on positive-quantity rows | 5,842,503 |
| Identifiable customers in RFM | 4,314 |

- **November 2010** was the strongest month, with net sales of approximately **1.42 million**. December 2010 is incomplete and ends on 9 December.
- **Thursday** recorded the highest total positive invoice sales (approximately **2.10 million**).
- **12 PM** was the strongest sales hour (approximately **1.46 million**).
- **REGENCY CAKESTAND 3 TIER** generated the highest product revenue (**162,885.71**).
- **WHITE HANGING HEART T-LIGHT HOLDER** ranked first by quantity sold (**57,327 units**).
- **BAKING SET 9 PIECE RETROSPOT** appeared in the most distinct cancellation invoices (**184**).
- The **Champions** RFM segment included **912 customers** and generated approximately **64.2%** of RFM Monetary value.
- The **Netherlands** had the highest revenue per customer among countries with at least 10 identified customers (**12,217.47**).

## Tools & Libraries
- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## How to Run
1. Clone this repository.
2. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Place the source dataset in the expected local data path and update the notebook loading cell if needed.
4. Run the notebooks in order:
   - `01_Cleaning_Exploration.ipynb`
   - `02_EDA.ipynb`

## Limitations
- The dataset ends on **9 December 2010**, so findings are historical and should not be treated as current market behavior.
- December 2010 is a partial month.
- Customer-level analysis excludes rows with missing `Customer ID` (20.34% of cleaned rows).
- Removing rows with both `Customer ID` and `Description` missing is an analytical assumption.
- The dataset does not explicitly document the currency label in the notebooks; figures are reported in the recorded currency units.

## Report
See [`reports/Retail_Sales_Analysis_Report.pdf`](reports/Retail_Sales_Analysis_Report.pdf) for the full report and selected visualizations.

---
**Portfolio Project — Retail Sales Data Analysis**
