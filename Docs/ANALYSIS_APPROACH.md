# Analysis Approach - Superstore Data

**Author:** Hazefah Irfan 

**Project:** Superstore Sales Data

**Dataset:** Sample - Superstore (1).csv

---

## 1. Objective

The goal of this anaylsis was to perform a sophisticated exploritory data analysisi (EDA) on the sales data for  Superstore out in USA, alaysisng the different organisational factors such as revenue, profit, discount rate across different customer segments ( corporate/consumer) and how impactful such factors are on profitability and overall benefit for the oraganisation.

---
## 2. Dataset Overview

- **Source file:** Sample - Superstore (1).csv
- **Records:** 9994 observations 
- **Key variables:**
  - Date
  - City
  - Segment
  - Sales
  - Quantity
  - Discount 
  - Profit

---

## 3. Analysis Workflow

### Step 1: Environment setup and Imports
Required libraries were imported
- `Pandas` and `Numpy` - data handling
- `matplotlib` and `seaborn` - data visualization
- `scipy.stats` - hypothethis testing
- `sklearn.linear_module` - linear regression 
- `statsmodel` - time-series decomposition 

### Step 2: Data Loading
Dataset was loading using `pd.read_csv()`

### Step 3: Initial Data Exploration 
- Examined the first few rows with `.head()`
- Checked data types and basic statistics with `.info()` and `.describe()`
- Identified the shape and structure of the data

### Step 4: Handling Missing/Null Values
- Checked for missing and null vaues acorss the dataset and handled appropriately where needed

### Step 5: Data Type Conversion
- Converted the `Date` column to appropriate datetime format to ensure correct analysis and formatting for future

### Step 6: Descriptive statistics - Total Sles
- Calculated the total sales for each city across the dataset to ensure a baseline for further analysis 

**Key Observations**
- New York City occured the highest volume of total sales ranked by city 

### Step 7: Ranking of city by total sales and profit 
Grouped the data by `city` and calculated the total profit along side the sales to portray a more reasonable estimate for the performance of the city

**Key Observations**
- New York City still ranked highest in total sales and total profit
- Philadelphia was in the top 5 ranking for total sales but occured a total net loss in Profit

### Step 8: Visualization of total sales/profit via bar chart
Created a stacked bar chart of total sales with profit to ensure a clear and concise visual for stakeholders to understand the aggregated findings

### Step 9: Time-series Analysis 
Plotted total sales over time to show a visual format over the course of `2014 - 2018` sales to identify trends or seasonal performances

### Step 10: Hypothethis Testing 
Performed an independent two-sample t-test (Welch’s t-test) to determine whether the difference in average order profit between the Consumer and Corporate customer segments is statistically significant.

**Results:**
- T-statistics = -0.8556
- Conclusion: The small T-statistic (-0.8556) and large P-value (0.3923) indicate that there is no statistically significant difference in profit per order between Consumer (25.84) and Corporate (30.46) customers.

### Step 11: Linear Regression Analysis
Fitted a simple linear regression model to examine the relationship between `Discount` and `profit`

**results:**
- Regression Coefficient (-249.051): Indicates a negative linear association, meaning that as discount levels increase, profit amounts tend to decrease correspondingly.

### Step 12: Conclusion and Interpretation
Synthesized all findings into clear insights:
- Confirmed differences in total sales across all cities
- Highlighted the need for optimization for discount rates which eat into profitability

---

### 4. Tools and Techniques Used

| Technique                        | Purpose                                           |
|----------------------------------|---------------------------------------------------|
| Descriptive Statistics           | Baseline understanding of sales per city          |
| GroupBy Aggregation              | Compare Total sales of cities                     |
| Bar Charts & Line Graphs         | Visual communication of findings                  |
| Independent Two-Sample T-Test    | Test for significant differences                  |
| Linear Regression                | Explore relationship between Discount and Profit  |
| Datetime Conversion              | Enable temporal analysis                          |

---

### 5. Key Takeaways
1. **Data Quality First** – Cleaning and handling missing values was performed early to ensure reliable results.
2. **Progressive Analysis** – Started with global averages → moved to system-level comparisons → applied statistical tests.
3. **Visualization + Statistics** – Combined visual storytelling with rigorous statistical testing.
4. **Actionable Insights** – Focused on findings that support real-world environmental decision-making.

---

### 6. Related Files
-Full interactive analysis: `Notebook/SuperstoreSales (1).ipynb`

-PDF report: `Docs/SuperstoreSales (1).pdf`

-Visualization screenshots: `Assets/`
