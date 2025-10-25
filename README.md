# Portfolio Optimization with Heuristic, Simulated Annealing, and QUBO Methods

## Overview
This project explores multiple portfolio optimization techniques, including:

1. **Heuristic Optimization** – Uses momentum-adjusted returns with convex programming.
2. **Simulated Annealing** – Stochastic search for optimal portfolio weights.
3. **QUBO Optimization** – Quadratic Unconstrained Binary Optimization to select subsets of assets and optimize weights.

The objective is to maximize the **Sharpe Ratio** while respecting minimum and maximum weight constraints per asset.

---

## Data
- Historical daily price data of selected ETFs and stocks over the past 2 years.
- Tickers used: `VOO, VTI, VXUS, AAPL, MSFT, KO, JNJ, O, XLE, GLD`.
- Data is downloaded automatically via `yfinance`.

---

## Features
- Computes **expected return, volatility, Sharpe ratio, and maximum drawdown** for each portfolio.
- Compares **Heuristic, Simulated Annealing, and QUBO portfolios**.
- Visualizes:
  - Portfolio **cumulative returns**.
  - **Efficient frontier**.
  - Portfolio **weights comparison**.
- Constraints ensure realistic weight allocations and subset selection.

---

## Requirements
- Python 3.9+
- Packages:
  - `numpy`
  - `pandas`
  - `matplotlib`
  - `seaborn`
  - `yfinance`
  - `cvxpy`
  - `itertools`

Install dependencies using:

```bash
pip install -r requirements.txt
