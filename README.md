# Does Bitcoin Volatility Destabilize Its Network Stability?

Evidence from On-Chain Data — Data Science project, Université Paris 1 Panthéon-Sorbonne

**Authors**: Paolo Astone, Hugo Egata Patche, Ghofrane Zhari

## Overview

This paper studies the empirical relationship between Bitcoin price volatility and network instability using publicly observable on-chain data. Network instability is proxied through rolling measures of variability computed from key on-chain metrics (active addresses, transaction counts, infrastructure conditions); price volatility is measured with rolling-window estimates over short and medium horizons.

## Methodology

- **Data**: Bitcoin price series and core on-chain network metrics, cleaned and preprocessed into a reproducible modeling dataset
- **Feature engineering**: rolling returns and volatility, log transformations, construction of network instability measures
- **Champion model**: parsimonious baseline specification linking network instability to price volatility, estimated with HAC standard errors
- **Challenger models**:
  1. Lagged network dynamics
  2. Regularized linear estimator (Ridge)
  3. Volatility dynamics (volatility-of-volatility)
- **Model comparison**: explanatory and predictive performance across specifications

## Key Findings

Medium-term Bitcoin price volatility is a stable and statistically significant correlate of network instability across multiple on-chain measures. The result is robust to alternative specifications, while added model complexity (lags, regularization, volatility shocks) yields limited gains. Network instability responds to persistent volatility regimes rather than transitory shocks — making price volatility a regime-level indicator of systemic network stress, relevant for operational risk monitoring and infrastructure planning.

## Files

- `paper.pdf` — full paper (34 pages, in English)

**Keywords**: Bitcoin, volatility, on-chain data, OLS, Ridge, volatility-of-volatility, HAC
