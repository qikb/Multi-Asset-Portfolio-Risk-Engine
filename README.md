# Multi-Asset Portfolio Risk Engine

Could I get a smoother ride by holding three stocks together, even if two of them were banks?

I put **40% in Apple, 30% in JPMorgan and 30% in Goldman Sachs**. Over the year I looked at, the portfolio moved around less than any of the three stocks on its own. Its annualized volatility was **18.2%**, compared with **21.4%** for JPMorgan, the least volatile stock in the group.

## What happened to a dollar?

I used [Yahoo Finance](https://github.com/ranaroussi/yfinance) adjusted closing prices from June 2, 2025 through June 1, 2026. That gave me 250 daily returns. I reset the portfolio to the same weights each day and left out fees and taxes.

![A dollar grew to $1.48 in the portfolio, $1.52 in Apple, $1.14 in JPMorgan and $1.79 in Goldman Sachs.](images/growth-of-a-dollar.png)

Goldman Sachs had the highest return and the biggest swings. What helped the portfolio was that the stocks didn't all have their bad days at the same time.

I checked that by looking at **correlation**, which measures how closely two sets of returns move together. A result of 1 means they move together perfectly. The two banks had a correlation of 0.67. Apple's was 0.25 with JPMorgan and 0.32 with Goldman Sachs.

## How much could I have been down?

I measured the drop from the portfolio's highest value so far. That's called a drawdown. If I had $100 in the portfolio at its February 6 peak, it would have been worth about **$87.86 on March 13**. It took until May 6 to get back to that peak.

![The largest drop was 12.1% below the previous high. A return to zero on the chart means the loss had been recovered.](images/declines-from-peak.png)

The portfolio finished the year up 48.3%. That number alone wouldn't have told me what it felt like to hold it in March.

## The numbers together

| Measure | Apple | JPMorgan | Goldman Sachs | Portfolio |
|:--|--:|--:|--:|--:|
| Growth over the sample | 52.5% | 14.2% | 78.7% | **48.3%** |
| Average daily return × 252 | 45.0% | 15.7% | 62.3% | **41.4%** |
| Annualized volatility | 22.2% | 21.4% | 27.2% | **18.2%** |
| Worst drop from a peak | −13.8% | −15.5% | −19.4% | **−12.1%** |
| Sharpe ratio | 1.85 | 0.55 | 2.14 | **2.05** |
| Sortino ratio | 2.98 | 0.74 | 3.18 | **2.97** |
| Cutoff for the worst 5% of days | −1.9% | −2.3% | −2.2% | **−1.6%** |
| Average return on those days | −2.7% | −3.2% | −3.5% | **−2.5%** |

**Why are there two return numbers?** The first compounds daily gains and losses. The second multiplies the average day by 252. The script labels the second one “Total Return” in the portfolio section. I use the first number to answer what happened to a dollar.

**What do the ratios tell me?** I subtracted a 4% annual risk-free rate from the annualized average return. The Sharpe ratio divides that difference by volatility. This version of the Sortino ratio uses only the spread of returns on losing days in the denominator.

**How bad were the worst days?** A daily loss of about 1.6% put the portfolio at the edge of its worst 5% of days. On those days it lost 2.5% on average. The code calls these historical VaR and CVaR. Neither one is a limit on what the portfolio could lose.

## Run it

From the project folder:

```bash
python3 -m pip install -r requirements.txt
python3 portfolio_risk_engine.py -t AAPL JPM GS -w 0.4 0.3 0.3 -c 0.95
```

The [script](portfolio_risk_engine.py) downloads a rolling year of data. The command uses my example weights, but the dates and numbers will change. Run it without arguments for equal weights, use `-p 5y` for five years or add `--no-plot` for just the numbers.

The charts here use the fixed dates above. The script draws its own charts when you run it. Check the ticker list in the report because the script drops a stock if it gets no prices for it and adjusts the remaining weights.

This example holds three US stocks, with 60% in two banks. I'd want to see how the mix behaved over several market declines before drawing conclusions from one year.
