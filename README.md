# Multi-Asset Portfolio Risk Engine

*A project by a finance student learning how the "middle office" actually measures risk.*

## What is this project? (the short version)

For this project I wanted to go beyond just asking "did my stocks go up?" and
actually measure **how much risk** I took to get those returns. Professional
risk desks don't just look at returns — they look at volatility, drawdowns, and
worst-case losses. So I built a small Python engine that pulls real market data
and calculates the same risk metrics a junior analyst would put in a report.

I picked three stocks for the example portfolio:

- **AAPL** (Apple) — a big tech name
- **JPM** (JPMorgan) — a large bank
- **GS** (Goldman Sachs) — an investment bank

…and I split my imaginary money **40% / 30% / 30%** between them.

## What does the code actually do?

The engine (`portfolio_risk_engine.py`) is built as a Python class called
`PortfolioRiskEngine`. When you run it, it:

1. **Downloads ~1 year of daily prices** for all the tickers at once using
   `yfinance` (one request, not one per stock — much faster).
2. **Turns prices into daily returns** (the % change from one day to the next).
3. **Calculates risk metrics** for each stock *and* for the whole portfolio.
4. **Draws two charts** so I can actually *see* the risk, not just read numbers.

### The risk metrics, explained like I'd explain them to a classmate

| Metric | What it answers | Plain-English meaning |
|---|---|---|
| **Annualized Return** | "What was the average daily pace?" | The mean daily return multiplied by 252. The growth chart below compounds the individual daily returns. |
| **Volatility** | "How bumpy was the ride?" | Standard deviation of returns. Higher = more unpredictable. |
| **Sharpe Ratio** | "Was the return worth the risk?" | Extra return above the risk-free rate, *per unit of total risk*. Higher is better. |
| **Sortino Ratio** | "What did I earn for the downside risk?" | This version divides annualized excess return by the annualized standard deviation of negative daily returns. |
| **Max Drawdown** | "What was the worst loss from a peak?" | The biggest drop from a high point to a later low. Tells you the most pain you'd have felt. |
| **Historical VaR (95%)** | "Where did the worst 5% of days start?" | The fifth percentile of daily returns in this sample. A worse loss is possible. |
| **Historical CVaR (95%)** | "How bad were those days on average?" | The mean return on days at or below that cutoff. |
| **Correlation Matrix** | "Do my stocks move together?" | If stocks don't move in sync, combining them lowers risk = diversification. |

## How to run it

```bash
pip install -r requirements.txt

# default portfolio (AAPL/JPM/GS, equal weight)
python portfolio_risk_engine.py

# my class example: custom weights + 95% confidence VaR
python portfolio_risk_engine.py -t AAPL JPM GS -w 0.4 0.3 0.3 -c 0.95
```

## Sample results for the 40% / 30% / 30% portfolio

| Metric | AAPL | JPM | GS | **Portfolio** |
|---|---|---|---|---|
| Annualized Return | 45.4% | 15.6% | 61.3% | **41.2%** |
| Volatility | 22.1% | 21.5% | 27.2% | **18.2%** |
| Max Drawdown | −13.8% | −15.5% | −19.4% | **−12.1%** |
| Sharpe Ratio | 1.87 | 0.54 | 2.11 | **2.04** |
| Sortino Ratio | 3.03 | 0.73 | 3.13 | **2.97** |
| VaR (95%) | −1.9% | −2.3% | −2.2% | **−1.6%** |
| CVaR (95%) | −2.8% | −3.2% | −3.5% | **−2.5%** |

> To use the weights in this example, run the second command above. The default uses equal weights. Both commands download a rolling year of data, so your numbers will depend on when you run them.

## What the charts mean

### 1. Cumulative Returns — "Growth of $1"

![Cumulative returns of each asset vs. the portfolio](images/cumulative_returns.png)

This chart shows what would have happened to **$1** invested in each stock over
the year. The thick black line is my **blended portfolio**.

I read the table and the chart differently. Take Goldman Sachs. Its 61.3%
annualized return in the table comes from multiplying its average daily return
by 252. To find out how much a dollar actually grew during the sample, I look
at the last point on its line. Each day's gain or loss applies to the balance
left by the day before.

For the black line, the code applies the same 40% / 30% / 30% weights to each
day's stock returns. That assumes daily rebalancing without trading costs.
Each day's portfolio return falls between the best and worst stock returns
for that day. The order can change as those daily results compound.

### 2. Drawdown — the "Underwater" chart

![Portfolio drawdown / underwater curve](images/portfolio_drawdown.png)

This is my favorite chart because it shows **risk**, not reward. The red area
measures how far below its previous all-time high the portfolio is at any
moment. When the line touches **0%**, the portfolio is at a new peak (happy
times). When it dips into the red, I'm "underwater" — sitting on a loss and
waiting to recover.

What it tells me:

- At the lowest point in the sample, the portfolio was **12.1% below its prior peak**. The time it spent below that peak is a separate question. It could recover part of the loss and still be underwater.
- That drawdown was shallower than each stock's worst decline (AAPL −13.8%, JPM −15.5%, GS −19.4%). For someone who needed to sell during the decline, the size of the drop could matter more than the return at year-end.

## The big lesson: why diversification shows up in the numbers

The result I'm most proud of explaining is this: the **portfolio's volatility
(18.2%) is *lower* than any single stock in it** (the lowest single stock was
JPM at 21.5%). At first that seems impossible — how can a mix be safer than its
safest ingredient?

The answer is **correlation**. My stocks don't move in perfect lockstep:

```
        AAPL    JPM     GS
AAPL    1.00   0.25   0.33
JPM     0.25   1.00   0.67
GS      0.33   0.67   1.00
```

In this sample, Apple moved less closely with JPM and GS (correlations of
0.25 and 0.33) than the two banks did with one another (0.67). The portfolio
ended up with 18.2% annualized volatility. That's lower than even JPM's 21.5%,
the lowest of the three. Those relationships can change.

The code combines the three daily returns first, then measures the volatility
of that combined series. The covariance formula below gives the same result.
The portfolio's Sharpe ratio of 2.04 was above Apple's and JPM's and just below
Goldman's 2.11.

## The formulas (for the appendix / grading)

Daily return is `rₜ = Pₜ / Pₜ₋₁ − 1`. The return and volatility calculations use 252 trading days per year. VaR and CVaR here are daily returns. Drawdown is measured over the full sample.

- **Annualized return:** `mean(r) × 252`
- **Annualized volatility:** `std(r) × √252`
- **Sharpe ratio:** `(Rₐ − R_f) / σₐ`  (R_f = risk-free rate, here 4%)
- **Sortino ratio used here** — `(Rₐ − R_f) / (std(r[r < 0]) × √252)`. Other implementations use the root mean square of shortfalls relative to a target, which can give a different result.
- **Max drawdown:** `min(Cₜ / cummax(C) − 1)`, plus the longest underwater streak
- **Historical VaR (95%):** the empirical 5% quantile of daily returns
- **Conditional VaR (95%):** the average of all returns at or beyond the VaR cutoff
- **Portfolio return:** `Rₚ = wᵀ R`
- **Portfolio volatility:** `σₚ = √(wᵀ Σ w)` using the annualized covariance matrix

## Files in this repo

- `portfolio_risk_engine.py` — the engine (class-based, with a command-line interface)
- `requirements.txt` — the Python libraries you need
- `images/` — the two charts shown above, generated by the code
