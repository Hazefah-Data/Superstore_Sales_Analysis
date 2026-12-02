# Superstore Sales Analysis

**Author:** Hazefah Irfan 

**License:** MIT  

---

An In-depth exploratory data analysis (EDA) of superstore sales data in USA.
This project uses Python and Jupyter Notebook to explore Sales data and profitability in various states across the USA and compares how discount rates effect profitability.

---

## Project Overview
The analysis investigates the sales data collected from **Sample - Superstore (1)**. The exploratory data analysis (EDA) covers **9,994 records**

---

### What this project covers
- Loading and cleaning of superstore sales data
- Conversion of Date data into correct format for further analysis
- Calculation of total sales and profit from each city
- Identification of the most profitable city 
- Time-series visualization of total sales from 2014 to 2018
- Statistical hypothesis testing (independent two-sample t-test)
- Linear regression analysis exploring the relationship between discount and profit concentrations
- Clear visual summaries (bar charts, line graphs) stored in the `Assets` folder
- A full PDF report of the analysis available in the `Docs` folder
- Detailed documentation of the full analysis approach and methodology

---

## Repository Structure

```
Superstore_sales_Analysis/
│
├── Assets/                          # Screenshots and visual outputs from the analysis
│   ├── ClusteredBarChart.png
│   ├── CorrelationHeatmap.png
│   └── SalesOverTime.png
│
├── Dataset/
│   ├── Clean/                       # Cleaned version of the dataset
│   │   └── Superstore.xlsx
│   └── Raw/                         # Original / raw version of the dataset
│       └── Sample - Superstore (1).csv
│
├── Docs/                            # Project documentation and reports
│   ├── ANALYSIS_APPROACH.md         # Detailed step-by-step analysis methodology
│   └── SuperstoreSales (1).pdf
│
├── Notebooks/                       # Jupyter Notebook containing the full analysis
│   └── SuperstoreSales (1).ipynb
│
├── LICENSE                          # MIT License
├── requirements.txt                 # Python dependencies
└── README.md                        # Project overview and documentation
```

---

## Analysis Approach
A complete step-by-step breakdown of the analytical methodology used in this project is available here:

**→ [Docs/ANALYSIS_APPROACH.md](Docs/ANALYSIS_APPROACH.md)**
This document covers:
- Data loading and cleaning process
- Date time format handling
- Descriptive statistics and ranking of most performative cities
- Time-series visualization approach
- Hypothesis testing (t-test) methodology and results
- Linear regression analysis between discount and profit
- Key takeaways and interpretation of findings

---

## Dataset Information

**File:** Sample - Superstore (1).csv

| Column              | Description                                      |
|---------------------|--------------------------------------------------|
| Date                | Order date and ship date                         |
| segment             | Customer / corporate                             |
| country             | United states                                    |
| state               | List of all the states                           |
| sales               | Sales in $                                       |
| quantity            | Amount purchased                                 |
| discount            | discount rate                                    |
| profit              | profit in $                                      |

---

## Key Findings from the Analysis

### Overall Total sales
- **New York City** 256368 shows the highest overall total sales

### Most Profitable cities 
- **New York City** Leads in profit 62036 along with sales
- **Philadelphia** Ranks in top 5 cities for sales 109077, however occurs a loss of -13837 in profit

### Statistical Insights
-  The small T-statistic (-0.8556) and large P-value (0.3923) indicate that there is no statistically significant difference in profit per order between Consumer (25.84) and Corporate (30.46) customers
-  This confirms that variations in order profitability across these customer segments are driven by random chance rather than structural segment differences, suggesting that profit optimization efforts should focus on factors like discount levels or product categories rather than segment-specific pricing strategies.

---

## How to Run the Analysis

1. Clone the repository:
```bash
https://github.com/Hazefah-Data/Superstore_Sales_Analysis.git
cd Superstore_Sales_Analysis
```

2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Open the Jupyter Notebook:
   ```bash
   jupyter notebook "Notebooks/SuperstoreSales (1).ipynb"
   ```

---

## Technologies Used

- **Python**
- **Pandas** – data loading and manipulation
- **NumPy** – numerical operations
- **Matplotlib & Seaborn** – data visualization
- **SciPy** – statistical tests (t-test)
- **Scikit-learn** – linear regression
- **Statsmodels** – time-series seasonal decomposition
- **Jupyter Notebook** – interactive analysis and documentation

---

## Visual Outputs

Graph screenshots and key visualizations from the notebook are stored in the `Assets/` folder.  
A complete written report (including both code explanations and visuals) is available as a PDF in the `Docs/` folder.  
A detailed explanation of the full analysis methodology can be found in [`Docs/ANALYSIS_APPROACH.md`](Docs/ANALYSIS_APPROACH.md).

---

## License

This project is released under the **MIT License**. See the [LICENSE](LICENSE) file for full details.

---

## Author

**Hazefah Irfan** [Click Here](https://github.com/Hazefah-Data) 



