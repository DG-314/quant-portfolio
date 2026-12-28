# Quantitative research portfolio

**Dovid Glass** · BSc Mathematics, Imperial College London

I study how mathematical models perform on new observations. These projects cover probability forecasting, order execution in a trading competition and the data checks that come before modelling.

| Project | Research question | Materials |
|---|---|---|
| [Tempo · Response-time prediction](extreme-response-time-prediction/) | Do arithmetic features help forecast unusually slow answers on later days? | [Executed notebook](extreme-response-time-prediction/Tempo.ipynb) · [Data](extreme-response-time-prediction/data/questions.csv) |
| [Career26 · Algorithmic trading](algorithmic-trading-strategy/) | How can a strategy combine a mean-reversion signal with a momentum filter and manage outstanding orders? | [Competition notebook](algorithmic-trading-strategy/career26_mean_reversion_algorithm.ipynb) |
| [Telemetry · Time-series data cleaning](telemetry-data-pipeline/) | Which observations can be recovered from mixed timestamps, inconsistent labels and sensor faults? | [Self-contained notebook](telemetry-data-pipeline/cleaning_messy_data.ipynb) |

## Featured study · When does mathematical structure help?

Consider **25 × 40** and **37 × 43**. Their operands are similar in size, but the first calculation offers a shortcut. I tested whether encoding properties such as multiples of ten and carrying requirements improves prediction beyond the operands themselves.

![Adding arithmetic features reduced logistic regression loss by 6.32% during development and 2.04% on holdout. The corresponding reductions for boosting were 6.48% and 1.97%.](extreme-response-time-prediction/feature-gains.png)

Across 1,757 later questions, the estimated gain was smaller for both model families. For logistic regression, the 95% paired game bootstrap interval for the absolute reduction in Brier loss included zero. The evidence for a lasting improvement remains uncertain.

[Read the study and reproduction instructions](extreme-response-time-prediction/README.md) · [Inspect the notebook](extreme-response-time-prediction/Tempo.ipynb)

## Running the projects

Tempo and the telemetry project run locally. Each directory includes setup instructions. Career26 requires the original competition simulator. Its notebook is provided for code review and contains an order-submission loop.
