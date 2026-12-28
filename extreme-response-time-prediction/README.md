[Portfolio](../README.md) / Tempo

# Predicting slow responses in timed mental arithmetic

Does knowing that a sum requires carrying help predict whether someone will take unusually long to answer, even when a model already has the operands?

Adding arithmetic features reduced logistic regression Brier loss by **6.32% in development and 2.04% on later games**. The holdout estimate was uncertain. Its paired game bootstrap interval included zero.

[Read the executed notebook](Tempo.ipynb) · [Question-level data](data/questions.csv)

## Design

Tempo recorded questions during 120-second games played by one participant. The target was a response taking at least 3 seconds in Standard mode or 10 seconds in Advanced mode. Thresholds were chosen during exploration. Questions with less time remaining were excluded regardless of whether the participant solved them. Unfinished questions observed for at least the threshold retained a known positive label.

- **Development** used 1,984 eligible questions from 45 games on 18–22 December 2026. An expanding window trained on two days initially and evaluated on the next three days.
- **Holdout** used 1,757 questions from 38 games on 23–28 December. Each model was fitted once on the development period. Within-game predictors used only earlier questions.
- **Models** included three frequency benchmarks, four ridge logistic regressions and four gradient-boosted tree models. Comparisons added numerical, arithmetic and sequential features in turn.

## What changed on later games?

Positive percentages indicate a relative reduction in Brier loss against the preceding specification.

| Change | Walk-forward | Holdout |
|---|---:|---:|
| Add arithmetic features to logistic regression (primary) | +6.32% | +2.04% |
| Add arithmetic features to boosting | +6.48% | +1.97% |
| Add recent performance to logistic regression | −0.50% | −0.28% |
| Add recent performance to boosting | −1.22% | +0.07% |

The primary comparison improved on three of six holdout days. A paired bootstrap with 10,000 whole-game resamples gave a 95% percentile interval of [−0.001123, 0.003822] for the **absolute** mean loss reduction of 0.001490. Games on the same day may be dependent. The analysis cannot establish a stable benefit across days or players.

## Ranking and calibration

The arithmetic logistic model ranked 51 of 146 extreme responses among its 175 highest-risk questions, a lift of 3.51 over the base rate. Its mean forecast above 30% was 46.10%, while the observed rate in that group was 30.84%. These exploratory diagnostics illustrate why ranking and calibration answer different questions.

## Reproduce

Use Python 3.12 from the repository root. The requirements pin the numerical libraries used for the analysis.

```bash
cd extreme-response-time-prediction
python -m pip install -r requirements.txt jupyterlab
python -m jupyter lab Tempo.ipynb
```

Run all cells from a fresh kernel. The notebook checks game separation, feature consistency and prediction alignment. Sections 9–10 contain the main holdout comparison, Sections 11–12 cover diagnostics and Section 13 summarises the findings.

The included CSV retains calendar dates, chronological game numbers, mode, duration, game status, position, arithmetic questions, solution status and timing. Exact timestamps, self-reported context and keystroke histories have been removed. The reduced dataset reproduced all 19,327 holdout probabilities in the tested environment.
