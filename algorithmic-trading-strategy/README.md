[Portfolio](../README.md) / Career26

# Mean reversion with a momentum filter

[Read the competition notebook](career26_mean_reversion_algorithm.ipynb)

I designed this strategy for the Career26 simulated trading competition. It monitors eight US equities and looks for prices in the lower half of their recent range while requiring evidence that the decline has slowed.

## From quote to order

The engine targets one evaluation per second and holds up to 90 observed prices per symbol. It can begin evaluating entries after 20 observations. Let $m$ and $M$ be the minimum and maximum of the available buffer and let $R=M-m$.

| Stage | Rule in the submitted implementation |
|---|---|
| Screen | Require at least nine non-decreasing moves among the 19 adjacent pairs in the latest 20 observations. The price must lie between $m$ and $m+R/2$. The code also applies a commission check. |
| Enter | Submit a 60-share limit buy at $m+R/6$, rounded to cents. Cancel an unfilled buy after 90 seconds. |
| Target | On detecting a position, set the initial limit sell at $m+0.47R$ using the range at that point. |
| Manage | The state machine revises orders when the position remains below cost or an exit takes too long. A 0.40% adverse move triggers a limit-sell attempt at 0.43% below entry. A limit order does not guarantee execution. |

For example, a buffer spanning 100 to 106 gives an entry limit of 101. If the range remains unchanged at the fill, the initial target is 102.82. The notebook's order-transition table covers the exceptional paths.

## Interpreting the competition results

The notebook reports a **5.08% return** and **1.31% maximum drawdown** in simulation. The repository contains the strategy source. It does not include the simulator, order ledger or equity curve needed to reproduce those figures independently.

The separate P&L figure of 51,062 on starting capital of 1,000,000 implies 5.1062% on a simple capital basis. The accounting difference and the sampling convention for the reported Sharpe ratio remain unresolved.

## Execution environment

**Read the final cell before running it.** It calls `run_strategy` immediately and can submit and cancel orders. Use only an isolated competition simulator.

The notebook uses Python with pandas, IPython and time-zone data. The competition environment must also supply `get_account`, `get_quote`, `buy`, `sell`, `requests`, `BACKEND` and `HEADERS`. Installing Python packages alone cannot recreate the competition.

Two implementation details matter when reviewing the logs. A failed account request can appear as an empty position, and the logger uses the current quote when it detects a closed position. A future replay should distinguish unavailable account data from confirmed closures and reconcile exits with actual fills.
