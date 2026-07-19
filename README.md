# Climate-Aware Corn Futures Forecasting with Neural CDEs

This repository packages a focused sequence-modeling project around a simple but non-trivial question:

**Do climate-risk signals improve short-horizon corn futures forecasting once price dynamics are already modeled well?**

The work is organized as a compact research pipeline rather than a coursework dump. It combines exploratory signal discovery, regional climate aggregation, Neural Controlled Differential Equation (NCDE) forecasting, regularization analysis, and robustness testing against missing observations.

## Why this repo is interesting

- It treats climate features as a structured forecasting signal rather than a generic feature pile.
- It uses NCDEs because the problem naturally involves irregular and partially observed time series.
- It compares modeling choices in a way that surfaces tradeoffs, not just headline metrics.
- It includes stress tests for sparsity, which is where continuous-time sequence models should either justify themselves or fail honestly.

## Research arc

The notebooks are intentionally ordered to show how the project evolved from signal validation into modeling and robustness analysis.

1. `01_climate_signal_eda.ipynb`
   Exploratory work on whether climate variables add predictive value beyond price history.
2. `02_regional_weight_learning.ipynb`
   Learns region-level weights for aggregating heterogeneous climate exposure into a market-relevant signal.
3. `03_ncde_price_climate_ablation.ipynb`
   NCDE ablation study comparing price-only, price-plus-momentum, and price-plus-climate configurations.
4. `04_ncde_regularization_comparison.ipynb`
   Compares regularization strategies for irregular-data NCDE training.
5. `05_ncde_lstm_sparsity_stress.ipynb`
   Tests whether NCDEs remain more stable than LSTMs as observations are randomly removed.

## Included artifacts

- `notebooks/`
  Public-facing versions of the main analysis notebooks, with environment-specific outputs removed.
- `results/`
  Selected summary plots and benchmark tables from the regularization and sparsity analyses.
- `data/corn_regional_market_share.csv`
  Lightweight regional weighting metadata used in aggregation experiments.

## Data

The full master dataset is intentionally not committed here.

The omitted file is:

- `corn_climate_risk_futures_daily_master.csv`

It is about 101 MB in the local working directory and is treated as a research dataset dependency rather than a source-controlled artifact. The notebooks are wired to read it from `data/corn_climate_risk_futures_daily_master.csv`.

To reproduce the notebooks end-to-end, place that file in:

```text
data/corn_climate_risk_futures_daily_master.csv
```

Additional notes are in `data/README.md`.

## Environment

Install the dependencies with:

```bash
pip install -r requirements.txt
```

The deep-learning notebooks expect a PyTorch environment with `torchcde` available.

## Framing

This repo is strongest when read as a modeling investigation, not just a forecasting result:

- what signal survives after controlling for price history,
- how to aggregate geographically heterogeneous climate information,
- when continuous-time models justify their extra complexity,
- and how model behavior changes as the observation process degrades.

That is the thread connecting the EDA, ablations, regularization work, and sparsity stress tests.
