# Canada Trade & GDP Analysis  

### Business Intelligence Case Study with Statistical Modeling

## Overview

This project analyzes the relationship between Canada’s trade activity with the United States and Canada’s GDP across key industries. The objective is to quantify how imports and exports influence economic performance, particularly in the context of increasing trade friction between the two countries.

The analysis combines business intelligence practices with statistical modeling to transform raw economic data into actionable insights.

---

## Business Context

Canada’s economy is highly dependent on trade with the United States, especially in sectors such as manufacturing, wholesale trade, and natural resources. Recent geopolitical and economic tensions introduce uncertainty in trade flows, making it critical to understand how changes in imports and exports impact overall economic performance.

This project approaches the problem from a data-driven perspective, focusing on identifying which trade sectors have the strongest statistical relationship with GDP and how shocks in trade variables propagate through the economy.

---

## Objective

To evaluate how trade variables (imports and exports across industries) relate to Canada’s GDP and to identify:

- Which sectors have the strongest relationship with economic performance  
- Whether trade variables help predict GDP movements  
- How shocks in trade activity affect GDP over time  

---

## Hypotheses

- H1: Trade activity between Canada and the United States has a statistically significant relationship with GDP  
- H2: Manufacturing-related trade variables have a stronger impact on GDP than wholesale trade  
- H3: Changes in trade variables can help predict short-term GDP movements  
- H4: Shocks in key trade sectors generate measurable short-term effects on GDP  

---

## Data

- Source: Statistics Canada  
- Frequency: Monthly  
- Time range: ~2002 – 2024  
- Variables:
  - GDP (target variable)
  - Exports:
    - Manufacturing  
    - Total (all industries)  
    - Wholesale trade  
  - Imports:
    - Manufacturing  
    - Total (all industries)  
    - Wholesale trade  

---

## Methodology

### 1. Data Preparation
- Time series indexing using date column  
- Log transformation to stabilize variance  
- Differencing to ensure stationarity  

### 2. Regression Modeling
- Ordinary Least Squares (OLS)
- Robust standard errors (HC3)
- Multicollinearity reduction using VIF  

### 3. Statistical Validation
- Normality test (Shapiro-Wilk)
- Heteroskedasticity test (Breusch-Pagan)

### 4. Time Series Analysis
- Stationarity validation (ADF test)
- ARIMAX model (GDP with exogenous trade variables)
- VAR (Vector Autoregression)

### 5. Causality & Dynamics
- Granger causality tests  
- Impulse Response Functions (IRF) to analyze shock effects  

---

## Key Findings

### 1. Strong relationship between trade and GDP
- The regression model shows high explanatory power (R² ≈ 0.94)
- Trade variables are strongly associated with GDP performance

### 2. Manufacturing plays a critical role
- Manufacturing imports and exports show statistically significant relationships with GDP
- Indicates high sensitivity of GDP to industrial trade activity

### 3. Predictive relationships exist (Granger causality)
- Several trade variables show statistically significant predictive power over GDP
- Suggests trade activity can act as an early indicator of economic performance

### 4. Short-term impact of trade shocks
- Impulse response analysis shows that shocks in trade variables create measurable fluctuations in GDP
- Effects tend to stabilize over time, indicating short-term sensitivity

### 5. Not all sectors behave equally
- Some variables (e.g., wholesale trade imports) show weak or insignificant effects
- Highlights the importance of sector-level analysis instead of aggregate assumptions

---

## Key Takeaways

- Canada’s GDP is highly sensitive to trade dynamics with the United States  
- Manufacturing trade is a primary driver of economic performance  
- Trade variables can provide predictive signals for GDP movements  
- Economic exposure to external trade increases vulnerability to geopolitical risk  

---

## Important Note

Granger causality indicates **predictive relationships**, not true economic causation. Results should be interpreted as statistical associations rather than definitive causal effects.

---

## Tools & Technologies

- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Statsmodels  
- Jupyter Notebook  

---

## Skills Demonstrated

- Data cleaning and transformation  
- Exploratory data analysis (EDA)  
- Statistical modeling (OLS, ARIMAX, VAR)  
- Time series analysis  
- Data validation and diagnostics  
- Business interpretation of data  
- Data storytelling  


---

## Author

Leonardo Flores  
Business Intelligence & Operations Analyst  
Ontario, Canada  