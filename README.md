# sec-llm-factors

ENSAE Applied Statistics Project (2026-2027), supervised by Matéo Molinaro (VIA AM).

This project extracts candidate equity factors from SEC filings (10-K, 10-Q, 8-K) using NLP and LLM techniques, and tests whether they add incremental predictive power for cross-sectional stock returns beyond standard factor libraries.

## Objectives

1. **Standalone factor construction and evaluation** : Build one or several text-based factors (e.g. textual similarity/change scores, dictionary-based tone, topic exposure via embeddings or an LLM) and assess their standalone predictive power using standard cross-sectional asset-pricing tools: information coefficient, decile/quintile portfolio spreads, factor Sharpe ratio, and spanning tests against existing factors.
2. **Incremental value inside a return-prediction ML model** : Feed the text-based factor(s) as additional inputs into a standard ML return-prediction pipeline (e.g. gradient boosting, elastic net, or a simple neural network) alongside a broad panel of standard equity factors (the "factor zoo"), and measure incremental predictive contribution via feature importance, SHAP values, and out-of-sample ablation (with vs. without the text factor(s)).
3. **Integration into a multifactor equity portfolio** : Combine the text-based factor(s) with existing style factors (value, momentum, quality, low-volatility) inside a multifactor portfolio-construction framework, and evaluate the marginal contribution to risk-adjusted performance, turnover, capacity, and correlation with existing factor exposures.

## Setup

Requires [uv](https://docs.astral.sh/uv/) (Python 3.12 is managed automatically via `.python-version`).

```bash
uv sync
uv run pre-commit install
```
