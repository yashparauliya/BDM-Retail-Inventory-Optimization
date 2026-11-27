# 📊 Retail Inventory & Sales Optimization

### Business Data Management Capstone Project — IIT Madras

> **Optimizing Retail Inventory and Sales Performance for a Gifting & Accessories Store**

This project analyzes retail sales and inventory data to identify **high-value products, dead stock, seasonal demand patterns, festival-driven sales spikes, and near-term demand trends**.

The objective is to convert raw business data into practical inventory and procurement decisions that can help reduce **capital tied up in slow-moving inventory** while minimizing **stockouts during high-demand festival periods**.

---

## 📌 Project Overview

Retail businesses face a difficult inventory-management problem:

- Overstocking leads to capital being locked in slow-moving or dead stock.
- Understocking can cause stockouts and lost sales.
- Seasonal and festival-driven demand makes procurement planning more difficult.
- Not every SKU requires the same level of inventory monitoring.

This project addresses these challenges using sales and inventory data from a gifting and accessories retail store.

The analysis combines:

**Data Cleaning → Exploratory Analysis → ABC Analysis → Category Analysis → Trend Analysis → Correlation Analysis → Demand Forecasting → Business Recommendations**

---

## 🎯 Objectives

The project focuses on three major objectives:

1. **Identify factors affecting product demand**
   - Festivals
   - Product categories
   - Seasonal patterns
   - SKU-level sales trends

2. **Optimize inventory and procurement**
   - Identify high-value SKUs
   - Detect dead stock
   - Reduce unnecessary capital tied up in inventory
   - Prepare inventory for festival-driven demand

3. **Forecast near-term demand**
   - Forecast demand for the highest-revenue Category A SKUs
   - Support data-driven reorder decisions
   - Provide an inventory buffer based on forecast uncertainty

---

## 🗂️ Dataset

The analysis uses two linked datasets:

### `Sales_Transactions.csv`

Contains transaction-level sales information including:

- SKU ID
- Transaction date
- Category
- Units sold
- Selling price
- Revenue
- Profit
- Discount
- Seasonal/festival information

### `Inventory_Master.csv`

Contains SKU-level inventory information including:

- SKU ID
- Product name
- Category
- Inventory quantity
- Cost information
- Last sold date
- Stock-related attributes

The two datasets are linked using:

```text
SKU_ID
```

### Dataset Summary

| Metric | Value |
|---|---:|
| Sales transactions | 4,222 |
| Unique SKUs | 64 |
| Analysis period | 1 Feb – 30 Jul 2026 |
| Analysis duration | 180 days |
| Units sold | 9,926 |
| Gross revenue | ₹33,82,592 |
| Gross profit | ₹19,97,392 |
| Product categories | 4 |

---

## 🛠️ Tools & Technologies

- **Python**
- **Pandas** — data cleaning, aggregation and analysis
- **Matplotlib** — data visualization
- **Jupyter Notebook** — analysis workflow
- **CSV** — structured business data

---

# 🔍 Analysis Performed

## 1. Data Preprocessing

The first stage involved validating and preparing the datasets for analysis.

Steps included:

- Loading both CSV files
- Checking missing values
- Checking duplicate records
- Converting date columns to proper date format
- Validating numerical fields
- Validating SKU relationships
- Joining sales and inventory data using `SKU_ID`

No missing values or fully duplicated rows were identified, and all sales records successfully mapped to the inventory master.

---

## 2. ABC Analysis

ABC analysis was used to classify SKUs according to their contribution to total revenue.

The process was:

```text
SKU Revenue
     ↓
Sort SKUs by Revenue
     ↓
Calculate Revenue %
     ↓
Calculate Cumulative Revenue %
     ↓
Classify A / B / C
```

### Results

| Category | SKUs | Revenue Contribution |
|---|---:|---:|
| A | 22 | 69.3% |
| B | 22 | 25.1% |
| C | 20 | 5.6% |

### Business Insight

Category A SKUs generate the majority of revenue and therefore require:

- Close inventory monitoring
- Frequent stock review
- Timely reorder decisions
- Higher priority during festival preparation

Category B and C SKUs can be managed using relatively lighter review cycles.

---

## 3. Category Analysis

Sales were aggregated by product category to identify which categories contribute most to business revenue.

The major categories were:

- Gifts
- Jewelry
- Accessories
- Cosmetics

### Key Finding

**Gifts contributed 55.6% of total revenue**, making it the most important category for SKU-level inventory monitoring.

Cosmetics contributed a much smaller share of revenue and showed lower variability, making it more suitable for simpler periodic or bulk ordering.

---

## 4. Dead Stock Analysis

Dead stock was identified using a **120-day no-sale threshold**.

### Result

- **10 of 64 SKUs** were classified as dead stock.
- This represents **15.6% of the catalogue**.
- Approximately **₹41,525** of capital was tied up in these SKUs.

### Business Recommendation

Dead stock can be addressed through:

- Clearance sales
- Bundling with faster-moving products
- Promotional offers
- Reduced future procurement
- Periodic dead-stock reviews

---

## 5. Sales Trend Analysis

The top five Category A SKUs were selected for detailed monthly sales analysis.

A **2-month moving average** was used to smooth short-term fluctuations and highlight the underlying trend.

The five SKUs analyzed were:

| SKU | Product |
|---|---|
| GFT-006-V2 | Personalized LED Lamp V2 |
| ACC-001-V1 | Kundan Choker Set V1 |
| GFT-003-V3 | Brass Ganesha Idol V3 |
| GFT-003-V2 | Brass Ganesha Idol V2 |
| ACC-001-V2 | Kundan Choker Set V2 |

---

## 6. Festival vs Sales Analysis

Festival periods were compared against regular and off-peak periods to understand demand spikes.

Festival windows included:

- Valentine's/Wedding Peak
- Holi Surge
- Eid-ul-Fitr Peak
- Late July Festive Surge

### Key Findings

Regular-period average daily revenue:

**₹8,793/day**

Festival-period revenue increased substantially:

| Period | Avg. Daily Revenue |
|---|---:|
| Regular | ₹8,793 |
| Valentine's/Wedding | ₹77,662 |
| Holi | ₹56,155 |
| Eid-ul-Fitr | ₹80,154 |
| Late July Surge | ₹79,595 |

A total of **328 stockout events** were recorded across the four festival windows.

The strongest daily-level relationship between the festival indicator and sales was:

**r = 0.70**

This indicates a strong positive association between festival periods and sales.

> Correlation indicates association and should not be interpreted as proof of causation.

---

## 7. Seasonal Analysis

Monthly sales patterns showed that the top Category A SKUs generally:

- Increased during February–March
- Declined during April–June
- Partially recovered in July

This pattern provides a useful planning signal for inventory procurement.

---

# 🔮 Demand Forecasting

A near-term demand forecast was developed for the top five Category A SKUs.

Because the available dataset covered only **six months**, a complex forecasting model such as ARIMA was avoided.

Instead, the project used a:

### Seasonal-Naive + Trend Approach

The process was:

```text
Monthly Unit Sales
        ↓
Compare first 3 vs last 3 months
        ↓
Estimate trend
        ↓
Repeat observed seasonal pattern
        ↓
Apply trend adjustment
        ↓
Generate 6-month forecast
        ↓
Add uncertainty bands
```

The forecast period was:

**August 2026 – January 2027**

### Key Forecast Insights

| SKU | Approx. Forecast Trend |
|---|---:|
| GFT-006-V2 | ~13% decline |
| ACC-001-V1 | ~16% decline |
| GFT-003-V3 | ~15% decline |
| GFT-003-V2 | ~9% decline |
| ACC-001-V2 | ~20% decline |

The strongest expected decline was observed for **ACC-001-V2 – Kundan Choker Set V2**.

Rather than simply reordering this SKU at the same rate, the analysis recommends considering a **design refresh or combo-pack strategy**.

---

# 💡 Business Recommendations

Based on the analysis, the project recommends:

### 1. Prioritize Category A SKUs

Maintain tighter inventory control for the 22 Category A SKUs that contribute 69.3% of revenue.

### 2. Maintain an Inventory Buffer

Keep inventory close to forecasted requirements with an additional **15–20% buffer** to account for forecast uncertainty.

### 3. Prepare Before Festivals

Place pre-festival stock top-up orders approximately **two weeks before major festival windows**.

### 4. Focus on Gifts

Gifts contribute **55.6% of total revenue**, so this category should receive the closest SKU-level monitoring.

### 5. Reduce Dead Stock

Use clearance strategies and product bundling to release capital tied up in slow-moving products.

### 6. Adjust Ordering by Season

Increase inventory ahead of February–March and late-July demand peaks, while reducing unnecessary inventory during lower-demand months.

### 7. Review Declining SKUs

For products showing significant forecast declines, consider:

- Design refresh
- Bundling
- Promotional offers
- Reduced reorder quantities

---

# 📈 Key Business Insights

The analysis produced several important insights:

**64 SKUs → 22 Category A SKUs → 69.3% of revenue**

**Gifts → 55.6% of total revenue**

**10 SKUs → Dead stock → ₹41,525 capital tied up**

**Festival periods → Strong increase in daily revenue**

**328 → Festival-period stockout events**

**Top Category A SKU → Personalized LED Lamp V2**

These findings demonstrate how business data can be converted into practical inventory-management decisions.

---

# ⚠️ Limitations

The analysis has several limitations:

- The dataset covers only six months.
- A complete annual seasonal cycle is not available.
- Major festivals outside the analysis period, such as Diwali and Raksha Bandhan, are not included.
- Detailed forecasting was performed only for the top five Category A SKUs.
- Stockout data records the occurrence of a stockout but does not quantify the exact number of units lost.
- More historical data would allow comparison with more advanced forecasting methods.

---

# 🚀 Future Improvements

With additional data, the project can be extended by:

- Collecting 12–24 months of sales data
- Including all major festival periods
- Forecasting all Category A SKUs
- Comparing seasonal-naive forecasting with exponential smoothing and ARIMA
- Measuring actual lost-sales quantity during stockouts
- Incorporating price and discount effects
- Developing automated reorder-point recommendations
- Building an interactive Power BI dashboard
- Creating an automated inventory monitoring system

---

# 📂 Repository Structure

```text
retail-inventory-sales-optimization/
│
├── data/
│   ├── Sales_Transactions.csv
│   └── Inventory_Master.csv
│
├── notebooks/
│   ├── 01_Data_Preprocessing.ipynb
│   ├── 02_ABC_Analysis.ipynb
│   ├── 03_Category_Analysis.ipynb
│   ├── 04_Sales_Trend_Analysis.ipynb
│   ├── 05_Festival_Correlation.ipynb
│   └── 06_Demand_Forecasting.ipynb
│
├── src/
│   ├── data_preprocessing.py
│   ├── abc_analysis.py
│   ├── category_analysis.py
│   ├── correlation_analysis.py
│   └── forecasting.py
│
├── outputs/
│   ├── figures/
│   └── tables/
│
├── report/
│   └── BDM_Final_Report.pdf
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

# 📚 Project Context

**Course:** Business Data Management  
**Institution:** Indian Institute of Technology Madras  
**Project:** Optimizing Retail Inventory and Sales Performance for a Gifting & Accessories Store  
**Author:** Yash Parauliya  
**Academic Year:** 2026

---

## ⭐ Key Takeaway

This project demonstrates how **business data management can move beyond descriptive reporting and support real operational decisions**.

By combining SKU-level revenue analysis, inventory classification, seasonal analysis, festival correlation, and demand forecasting, the project provides a structured approach to answering three practical questions:

> **What should the business prioritize?**

> **When should it stock more?**

> **Which inventory should it reduce or monitor closely?**

---

## 🔐 Data Privacy

The underlying dataset was obtained from a real retail business and may contain commercially sensitive information.

If this repository is made public, raw business data and supporting evidence should only be published with appropriate authorization. A sanitized or sample dataset can be used for reproducibility instead.# 📊 Retail Inventory & Sales Optimization

### Business Data Management Capstone Project — IIT Madras

> **Optimizing Retail Inventory and Sales Performance for a Gifting & Accessories Store**

This project analyzes retail sales and inventory data to identify **high-value products, dead stock, seasonal demand patterns, festival-driven sales spikes, and near-term demand trends**.

The objective is to convert raw business data into practical inventory and procurement decisions that can help reduce **capital tied up in slow-moving inventory** while minimizing **stockouts during high-demand festival periods**.

---

## 📌 Project Overview

Retail businesses face a difficult inventory-management problem:

- Overstocking leads to capital being locked in slow-moving or dead stock.
- Understocking can cause stockouts and lost sales.
- Seasonal and festival-driven demand makes procurement planning more difficult.
- Not every SKU requires the same level of inventory monitoring.

This project addresses these challenges using sales and inventory data from a gifting and accessories retail store.

The analysis combines:

**Data Cleaning → Exploratory Analysis → ABC Analysis → Category Analysis → Trend Analysis → Correlation Analysis → Demand Forecasting → Business Recommendations**

---

## 🎯 Objectives

The project focuses on three major objectives:

1. **Identify factors affecting product demand**
   - Festivals
   - Product categories
   - Seasonal patterns
   - SKU-level sales trends

2. **Optimize inventory and procurement**
   - Identify high-value SKUs
   - Detect dead stock
   - Reduce unnecessary capital tied up in inventory
   - Prepare inventory for festival-driven demand

3. **Forecast near-term demand**
   - Forecast demand for the highest-revenue Category A SKUs
   - Support data-driven reorder decisions
   - Provide an inventory buffer based on forecast uncertainty

---

## 🗂️ Dataset

The analysis uses two linked datasets:

### `Sales_Transactions.csv`

Contains transaction-level sales information including:

- SKU ID
- Transaction date
- Category
- Units sold
- Selling price
- Revenue
- Profit
- Discount
- Seasonal/festival information

### `Inventory_Master.csv`

Contains SKU-level inventory information including:

- SKU ID
- Product name
- Category
- Inventory quantity
- Cost information
- Last sold date
- Stock-related attributes

The two datasets are linked using:

```text
SKU_ID
```

### Dataset Summary

| Metric | Value |
|---|---:|
| Sales transactions | 4,222 |
| Unique SKUs | 64 |
| Analysis period | 1 Feb – 30 Jul 2026 |
| Analysis duration | 180 days |
| Units sold | 9,926 |
| Gross revenue | ₹33,82,592 |
| Gross profit | ₹19,97,392 |
| Product categories | 4 |

---

## 🛠️ Tools & Technologies

- **Python**
- **Pandas** — data cleaning, aggregation and analysis
- **Matplotlib** — data visualization
- **Jupyter Notebook** — analysis workflow
- **CSV** — structured business data

---

# 🔍 Analysis Performed

## 1. Data Preprocessing

The first stage involved validating and preparing the datasets for analysis.

Steps included:

- Loading both CSV files
- Checking missing values
- Checking duplicate records
- Converting date columns to proper date format
- Validating numerical fields
- Validating SKU relationships
- Joining sales and inventory data using `SKU_ID`

No missing values or fully duplicated rows were identified, and all sales records successfully mapped to the inventory master.

---

## 2. ABC Analysis

ABC analysis was used to classify SKUs according to their contribution to total revenue.

The process was:

```text
SKU Revenue
     ↓
Sort SKUs by Revenue
     ↓
Calculate Revenue %
     ↓
Calculate Cumulative Revenue %
     ↓
Classify A / B / C
```

### Results

| Category | SKUs | Revenue Contribution |
|---|---:|---:|
| A | 22 | 69.3% |
| B | 22 | 25.1% |
| C | 20 | 5.6% |

### Business Insight

Category A SKUs generate the majority of revenue and therefore require:

- Close inventory monitoring
- Frequent stock review
- Timely reorder decisions
- Higher priority during festival preparation

Category B and C SKUs can be managed using relatively lighter review cycles.

---

## 3. Category Analysis

Sales were aggregated by product category to identify which categories contribute most to business revenue.

The major categories were:

- Gifts
- Jewelry
- Accessories
- Cosmetics

### Key Finding

**Gifts contributed 55.6% of total revenue**, making it the most important category for SKU-level inventory monitoring.

Cosmetics contributed a much smaller share of revenue and showed lower variability, making it more suitable for simpler periodic or bulk ordering.

---

## 4. Dead Stock Analysis

Dead stock was identified using a **120-day no-sale threshold**.

### Result

- **10 of 64 SKUs** were classified as dead stock.
- This represents **15.6% of the catalogue**.
- Approximately **₹41,525** of capital was tied up in these SKUs.

### Business Recommendation

Dead stock can be addressed through:

- Clearance sales
- Bundling with faster-moving products
- Promotional offers
- Reduced future procurement
- Periodic dead-stock reviews

---

## 5. Sales Trend Analysis

The top five Category A SKUs were selected for detailed monthly sales analysis.

A **2-month moving average** was used to smooth short-term fluctuations and highlight the underlying trend.

The five SKUs analyzed were:

| SKU | Product |
|---|---|
| GFT-006-V2 | Personalized LED Lamp V2 |
| ACC-001-V1 | Kundan Choker Set V1 |
| GFT-003-V3 | Brass Ganesha Idol V3 |
| GFT-003-V2 | Brass Ganesha Idol V2 |
| ACC-001-V2 | Kundan Choker Set V2 |

---

## 6. Festival vs Sales Analysis

Festival periods were compared against regular and off-peak periods to understand demand spikes.

Festival windows included:

- Valentine's/Wedding Peak
- Holi Surge
- Eid-ul-Fitr Peak
- Late July Festive Surge

### Key Findings

Regular-period average daily revenue:

**₹8,793/day**

Festival-period revenue increased substantially:

| Period | Avg. Daily Revenue |
|---|---:|
| Regular | ₹8,793 |
| Valentine's/Wedding | ₹77,662 |
| Holi | ₹56,155 |
| Eid-ul-Fitr | ₹80,154 |
| Late July Surge | ₹79,595 |

A total of **328 stockout events** were recorded across the four festival windows.

The strongest daily-level relationship between the festival indicator and sales was:

**r = 0.70**

This indicates a strong positive association between festival periods and sales.

> Correlation indicates association and should not be interpreted as proof of causation.

---

## 7. Seasonal Analysis

Monthly sales patterns showed that the top Category A SKUs generally:

- Increased during February–March
- Declined during April–June
- Partially recovered in July

This pattern provides a useful planning signal for inventory procurement.

---

# 🔮 Demand Forecasting

A near-term demand forecast was developed for the top five Category A SKUs.

Because the available dataset covered only **six months**, a complex forecasting model such as ARIMA was avoided.

Instead, the project used a:

### Seasonal-Naive + Trend Approach

The process was:

```text
Monthly Unit Sales
        ↓
Compare first 3 vs last 3 months
        ↓
Estimate trend
        ↓
Repeat observed seasonal pattern
        ↓
Apply trend adjustment
        ↓
Generate 6-month forecast
        ↓
Add uncertainty bands
```

The forecast period was:

**August 2026 – January 2027**

### Key Forecast Insights

| SKU | Approx. Forecast Trend |
|---|---:|
| GFT-006-V2 | ~13% decline |
| ACC-001-V1 | ~16% decline |
| GFT-003-V3 | ~15% decline |
| GFT-003-V2 | ~9% decline |
| ACC-001-V2 | ~20% decline |

The strongest expected decline was observed for **ACC-001-V2 – Kundan Choker Set V2**.

Rather than simply reordering this SKU at the same rate, the analysis recommends considering a **design refresh or combo-pack strategy**.

---

# 💡 Business Recommendations

Based on the analysis, the project recommends:

### 1. Prioritize Category A SKUs

Maintain tighter inventory control for the 22 Category A SKUs that contribute 69.3% of revenue.

### 2. Maintain an Inventory Buffer

Keep inventory close to forecasted requirements with an additional **15–20% buffer** to account for forecast uncertainty.

### 3. Prepare Before Festivals

Place pre-festival stock top-up orders approximately **two weeks before major festival windows**.

### 4. Focus on Gifts

Gifts contribute **55.6% of total revenue**, so this category should receive the closest SKU-level monitoring.

### 5. Reduce Dead Stock

Use clearance strategies and product bundling to release capital tied up in slow-moving products.

### 6. Adjust Ordering by Season

Increase inventory ahead of February–March and late-July demand peaks, while reducing unnecessary inventory during lower-demand months.

### 7. Review Declining SKUs

For products showing significant forecast declines, consider:

- Design refresh
- Bundling
- Promotional offers
- Reduced reorder quantities

---

# 📈 Key Business Insights

The analysis produced several important insights:

**64 SKUs → 22 Category A SKUs → 69.3% of revenue**

**Gifts → 55.6% of total revenue**

**10 SKUs → Dead stock → ₹41,525 capital tied up**

**Festival periods → Strong increase in daily revenue**

**328 → Festival-period stockout events**

**Top Category A SKU → Personalized LED Lamp V2**

These findings demonstrate how business data can be converted into practical inventory-management decisions.

---

# ⚠️ Limitations

The analysis has several limitations:

- The dataset covers only six months.
- A complete annual seasonal cycle is not available.
- Major festivals outside the analysis period, such as Diwali and Raksha Bandhan, are not included.
- Detailed forecasting was performed only for the top five Category A SKUs.
- Stockout data records the occurrence of a stockout but does not quantify the exact number of units lost.
- More historical data would allow comparison with more advanced forecasting methods.

---

# 🚀 Future Improvements

With additional data, the project can be extended by:

- Collecting 12–24 months of sales data
- Including all major festival periods
- Forecasting all Category A SKUs
- Comparing seasonal-naive forecasting with exponential smoothing and ARIMA
- Measuring actual lost-sales quantity during stockouts
- Incorporating price and discount effects
- Developing automated reorder-point recommendations
- Building an interactive Power BI dashboard
- Creating an automated inventory monitoring system

---

# 📂 Repository Structure

```text
retail-inventory-sales-optimization/
│
├── data/
│   ├── Sales_Transactions.csv
│   └── Inventory_Master.csv
│
├── notebooks/
│   ├── 01_Data_Preprocessing.ipynb
│   ├── 02_ABC_Analysis.ipynb
│   ├── 03_Category_Analysis.ipynb
│   ├── 04_Sales_Trend_Analysis.ipynb
│   ├── 05_Festival_Correlation.ipynb
│   └── 06_Demand_Forecasting.ipynb
│
├── src/
│   ├── data_preprocessing.py
│   ├── abc_analysis.py
│   ├── category_analysis.py
│   ├── correlation_analysis.py
│   └── forecasting.py
│
├── outputs/
│   ├── figures/
│   └── tables/
│
├── report/
│   └── BDM_Final_Report.pdf
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

# 📚 Project Context

**Course:** Business Data Management  
**Institution:** Indian Institute of Technology Madras  
**Project:** Optimizing Retail Inventory and Sales Performance for a Gifting & Accessories Store  
**Author:** Yash Parauliya  
**Academic Year:** 2026

---

## ⭐ Key Takeaway

This project demonstrates how **business data management can move beyond descriptive reporting and support real operational decisions**.

By combining SKU-level revenue analysis, inventory classification, seasonal analysis, festival correlation, and demand forecasting, the project provides a structured approach to answering three practical questions:

> **What should the business prioritize?**

> **When should it stock more?**

> **Which inventory should it reduce or monitor closely?**

---

## 🔐 Data Privacy

The underlying dataset was obtained from a real retail business and may contain commercially sensitive information.

If this repository is made public, raw business data and supporting evidence should only be published with appropriate authorization. A sanitized or sample dataset can be used for reproducibility instead.
