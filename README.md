# Efficient Frontier Portfolio Optimization

## Overview
This project applies **Modern Portfolio Theory (MPT)** to build and analyze an **efficient frontier** using historical return data for a selected set of equities. The analysis compares portfolio return and risk across different target return levels and identifies how asset weights shift as the portfolio moves along the frontier.

The project was built in Excel using:
- return calculations
- correlation analysis
- variance/covariance matrix construction
- portfolio variance and expected return formulas
- Solver-based optimization
- efficient frontier visualization

---

## Objective
The goal of this project was to:

- calculate historical returns and risk metrics for multiple stocks
- construct a variance/covariance matrix
- optimize portfolio weights for different target returns
- generate an efficient frontier
- analyze the trade-off between **portfolio mean return** and **standard deviation**

---

## Assets Used
The portfolio includes the following securities:

- NFLX
- GOOG
- TSLA
- AMZN
- AAPL
- META
- HDB
- IBN
- INFY
- TCS.NS
- S&P 500 (benchmark reference in input data)

---

## Methodology

### 1. Data Preparation
Historical price data was collected and converted into **monthly returns**. From these returns, I calculated:

- annualized mean returns
- standard deviations
- beta / covariance relationships
- excess returns
- correlation coefficients

### 2. Risk Model Construction
Using the monthly return series, I built:

- a **correlation matrix**
- a **variance/covariance matrix**

These matrices formed the foundation for portfolio risk estimation.

### 3. Portfolio Optimization
Using Excel Solver, I optimized portfolio weights for different **target portfolio returns** while minimizing portfolio variance.

This created a set of optimal portfolios across multiple return levels, which were then used to construct the efficient frontier.

### 4. Visualization
The final output was plotted as an **Efficient Frontier** chart, showing how expected portfolio return increases as portfolio risk rises.

---

## Project Screenshots

### Data Preparation, Correlation Matrix, and Variance/Covariance Matrix
This sheet shows the raw analytical setup, including correlation coefficients, annualized return metrics, monthly returns, and the variance/covariance matrix used in optimization.

![Efficient Frontier Data](images/efficient-frontier-data.png)

---

### Portfolio Optimization Table and Solver Output
This sheet shows the optimized weights for each target portfolio mean, along with the corresponding portfolio sigma and return values.

![Efficient Frontier Optimization Table](images/efficient-frontier-optimization.png)

---

### Final Efficient Frontier Chart
This chart visualizes the optimized portfolios and the return-risk trade-off across the frontier.

![Efficient Frontier Chart](images/efficient-frontier-chart.png)

---

## Key Insights
- Higher target returns required larger allocations to high-return, high-volatility stocks such as **TSLA**, **AAPL**, and **NFLX**
- Lower-risk portfolios showed more diversification and lower standard deviation
- The efficient frontier clearly demonstrates the **risk-return trade-off**
- Portfolio construction is highly sensitive to covariance and correlation structure, not just individual stock returns

---

## Skills Demonstrated
- Portfolio optimization
- Modern Portfolio Theory
- Risk-return analysis
- Correlation and covariance analysis
- Financial modeling in Excel
- Solver optimization
- Data visualization
- Investment analysis

---

## Tools Used
- Microsoft Excel
- Excel Solver
- Financial modeling techniques
- Portfolio theory / optimization methods

---

## Files in This Repository
- Excel workbook with calculations and Solver outputs
- Screenshots of the data setup, optimization process, and final efficient frontier
- README documentation

---

## How to Use
1. Open the Excel workbook
2. Review the input return data and covariance matrix
3. Inspect the optimized weights for each target return
4. View the efficient frontier chart
5. Adjust assumptions or securities to test different portfolio outcomes

---

## Conclusion
This project demonstrates how portfolio optimization can be used to identify efficient allocations for a given return target. It highlights the practical application of financial modeling, risk measurement, and optimization techniques in investment decision-making.
