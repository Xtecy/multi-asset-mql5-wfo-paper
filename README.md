# Cross-Asset Systematic Blending under Realistic Execution Constraints: Walk-Forward Validation of US100 ORB, XAUUSD Session Breakout, and Crypto Volatility-Scaled Trend Following

- **Author:** Mirza Adjie Poernomo (Independent Researcher)
- **Contact:** [xtecydotcom@gmail.com](mailto:xtecydotcom@gmail.com)
- **Date:** December 31, 2026
- **Preprint (SSRN):** [SSRN URL — pending upload]
- **Repository:** https://github.com/Xtecy/multi-asset-mql5-wfo-paper
- **Manuscript PDF:** [`paper/main.pdf`](paper/main.pdf)

---

## Overview

This repository hosts the working paper manuscript, publication figures, bibliography, and SHA-256-locked empirical benchmark artifact for a three-strategy cross-asset systematic portfolio evaluated on a single MetaTrader 5 (MT5) compounding account over an aligned four-year horizon (`2022-11-01` to `2026-10-31`, `1,461` calendar days, `365`-day annualization, `$10,000.00` initial deposit, data-model transition on `2024-05-01`).

The portfolio blends three distinct market microstructures, session clocks, and holding horizons:

1. **US100 ORB (`1.0%` risk allocation):** An intraday 30-minute U.S. cash Opening Range Breakout (`09:30–10:00 ET` with automatic Daylight Saving Time adjustment) incorporating asymmetric ATR range clamping and a daily `EMA(50) ± 0.05 ATR14` directional dead zone, flattened prior to market close.
2. **XAUUSD ARB (`0.35%` risk allocation):** An Asian Range Breakout (`04:00–10:00` consolidation, `12:00–18:00` entry window) filtered by daily `EMA(60)` trend slope, `D1 ATR14` range bounds, and M15 breakout bar expansion.
3. **Crypto VolTrend (`0.7%` BTCUSD + `0.5%` ETHUSD risk allocations):** A zero-degree-of-freedom (`FIXED_BASE`, `2.0x` linear scaling) multi-horizon trend-following ensemble (`L_k ∈ {20, 40, 80, 160}` H4 bars) gated by a 50-bar macro SMA regime filter and inverse-volatility position sizing (`σ_target = 0.50`, capped at `1:2` notional leverage).

---

## Proprietary Source Exclusion Notice

To protect proprietary execution logic and live deployment parameters, Expert Advisor source files and compiled binaries (`.mq5`, `.ex5`, `.mqh`), parameter preset files (`.set`), and raw trade-level CSV exports are intentionally excluded from this public repository.

Complete mathematical specifications, entry/exit equations, session clocks, dynamic risk-sizing formulas, and walk-forward validation protocols are documented in [`paper/main.pdf`](paper/main.pdf). All quantitative tables, equity/drawdown series, correlation matrices, stress tests, and Monte Carlo ruin results trace directly to [`data/metrics_summary.json`](data/metrics_summary.json).

---

## Performance Summary (`919t` Baseline & `950t` Native WFO Sensitivity)

All figures below are drawn directly from [`data/metrics_summary.json`](data/metrics_summary.json) (`$10,000.00` initial deposit, `2022-11-01` to `2026-10-31`, `1,461` calendar days):

| Strategy / Sleeve | Trades | Active Days | Total Return (%) | CAGR (%) | Sharpe | Sortino | Calmar | Profit Factor | Max Trailing DD (%) | Max Static DD (%) | Worst Day Loss (%) | Win Rate (%) | Payoff Ratio | Expectancy ($) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| US100 ORB (Fixed Tandem) | 540 | 534 | 61.04 | 12.64 | 1.43 | 2.14 | 2.45 | 1.32 | 5.15 | 0.62 | 2.26 | 57.59 | 0.97 | 9.97 |
| XAUUSD ARB (WFO OOS) | 128 | 124 | 14.97 | 3.55 | 1.26 | 2.78 | 1.60 | 1.67 | 2.22 | 1.22 | 0.51 | 44.53 | 2.07 | 11.07 |
| Crypto VolTrend (Fixed 2.0x) | 251 | 206 | 55.03 | 11.58 | 1.02 | 5.06 | 2.11 | 1.99 | 5.49 | 1.81 | 1.20 | 30.28 | 4.58 | 18.35 |
| — BTCUSD Sleeve (2.0x) | 106 | 105 | 37.23 | 8.23 | 0.92 | 5.48 | 2.59 | 2.49 | 3.18 | 0.65 | 0.69 | 35.85 | 4.45 | 31.16 |
| — ETHUSD Sleeve (2.0x) | 145 | 145 | 13.41 | 3.19 | 0.63 | 2.40 | 0.78 | 1.53 | 4.10 | 1.40 | 0.50 | 26.21 | 4.32 | 8.98 |
| **Combined 3-EA Baseline (919t)** | **919** | **703** | **186.92** | **30.13** | **1.88** | **4.33** | **3.94** | **1.48** | **7.64** | **0.66** | **2.75** | **48.31** | **1.58** | **12.41** |
| US100 ORB (WFO Stitched)* | 538 | 533 | 65.30 | 13.38 | 1.54 | 2.30 | 1.54 | 1.34 | 8.67 | 2.35 | 1.76 | 58.55 | 0.95 | 9.59 |
| Crypto VolTrend (Native 2.0x WFO) | 284 | 226 | 50.82 | 10.81 | 0.92 | 4.35 | 1.90 | 1.78 | 5.69 | 1.96 | 1.20 | 29.23 | 4.31 | 15.20 |
| **Combined 3-EA Native WFO (950t)** | **950** | **713** | **186.32** | **30.06** | **1.83** | **4.32** | **2.77** | **1.47** | **10.86** | **2.52** | **2.25** | **47.89** | **1.60** | **11.47** |

\* *Footnote:* `US100_ORB_WFO_Stitched` sums to `$5,161.57` additive net profit (`51.62%` additive return on `$10,000`, `5.78%` stitched additive drawdown) and compounds to `65.30%` (`8.67%` trailing drawdown across W15–W16) on a per-window `$10,000`-reset basis.

---

## Walk-Forward Efficiency (16 Rolling Quarterly Windows)

Rolling Walk-Forward Optimization (`12`-month in-sample optimization, `3`-month non-overlapping out-of-sample validation, `400 ms` simulated execution latency):

| Strategy / WFO Mode | IS Net ($) | OOS Net ($) | IS Ann. (%) | OOS Ann. (%) | Agg. WFE (%) | IS-to-OOS Deg. (%) | Profitable Qtrs | IS Trades (Min–Max) | OOS Trades (Min–Max) | Mean IS PF | Median OOS PF | Max Window OOS DD (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| US100 ORB (WFO) | 25,049.97 | 5,161.57 | 15.66 | 12.90 | 82.42 | 17.58 | 13/16 (81.25%) | 2,168 (117–146) | 538 (24–43) | 1.41 | 1.25 | 5.79 |
| XAUUSD ARB (WFO) | 6,508.32 | 1,416.96 | 4.07 | 3.54 | 87.09 | 12.91 | 13/16 (81.25%) | 503 (16–50) | 128 (2–14) | 1.83 | 1.44 | 1.50 |
| Crypto VolTrend (Fixed 1.0x) | 10,495.75 | 2,302.84 | 6.56 | 5.76 | 87.76 | 12.24 | 12/16 (75.00%) | 981 (51–75) | 251 (10–22) | 2.46 | 1.93 | 2.03 |
| Crypto VolTrend (WFO 1.0x) | 10,495.75 | 2,691.81 | 6.56 | 6.73 | 102.59 | -2.59 | 10/16 (62.50%) | 981 (51–75) | 255 (10–25) | 2.46 | 1.69 | 2.34 |

---

## Execution Stress (`600 ms` Native vs. Post-Hoc Replay) & Block-Bootstrap Ruin

### Native vs. Post-Hoc Friction Stress

| Sleeve / Stress Scenario | Basis / Latency | Net Profit ($) | WFE (%) | CAGR (%) | PF | Max DD (%) | Notes |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| US100 ORB (`600 ms` WFO) | Native MT5 (`600 ms`) | 5,094.94 | 81.36 | — | — | 5.84 | `-$66.63` vs. `$5,161.57` base (`$0.00` in W01–W06 M1 OHLC; `-$66.63` across `333` W07–W16 Real-Tick trades from `$2,567.54` to `$2,500.91`); `13/16` win qtrs; `538` trades |
| US100 ORB (Slippage Sweep) | Post-hoc deterministic (`$20.00`/idx pt/lot) | 23.97 | — | — | 1.00 | 13.00 | Break-even `9.54` idx pts combo (`10.90` entry-only); `+9.5 / +4.75` idx pts scenario |
| US100 ORB (Spread Blowout) | Post-hoc deterministic (`1.5` idx pt base) | 1,609.57 | — | — | 1.10 | 8.08 | Break-even `12.40` idx pts global spread; `6x` spread (`9.0` idx pts) scenario |
| XAUUSD ARB (`600 ms` WFO) | Native MT5 (`600 ms`) | 1,317.32 | 80.96 | — | — | 1.63 | `16`-window OOS |
| XAUUSD ARB (5Y Slippage Sweep) | `600 ms` mandated (`25` pt entry / `12` pt SL) | 888.54 | — | — | 1.22 | 6.23 | `5`-year baseline |
| XAUUSD ARB (5Y News Spread) | `100` pt extreme news spread (`20` base + `80` extra) | 926.53 | — | — | 1.23 | 6.28 | Rollover spikes up to `160` pts yield `$1,026.32`, PF `1.25`, Max DD `5.68%` |
| Crypto `FIXED_BASE` BTCUSD (`7.5Y`) | `HYBRID_M1_RT` (`600 ms`) | 3,301.45 | — | — | 2.61 | 2.96 | `185` trades; blind `2019–2021` net `$1,673.97`, PF `5.52` |
| Crypto `FIXED_BASE` ETHUSD (`7.5Y`) | `HYBRID_M1_RT` (`600 ms`) | 1,363.43 | — | — | 1.83 | 3.00 | `215` trades; blind `2019–2021` net `$543.06`, PF `4.00` (combined blind PF `5.02`) |

### 10,000-Path Circular Block-Bootstrap (`5`-Day Blocks, `Combined_3EA` `919t`)

- **1-Year Horizon (`365` days):** Median return `28.85%`, p95 trailing drawdown `10.83%`, `10%` static ruin `1.27%` (`93.46%` `+10%` challenge pass rate), `8%` / `7%` / `6%` trailing ruin `20.15%` / `31.31%` / `47.61%` (`77.68%` `6%` trailing pass rate).
- **4-Year Horizon (`1,461` days):** Median return `182.46%`, p95 trailing drawdown `14.08%`, `10%` static ruin `1.37%` (`98.66%` `+10%` challenge pass rate), `8%` / `7%` / `6%` trailing ruin `64.34%` / `81.63%` / `94.29%` (`78.20%` `6%` trailing pass rate).

---

## Cross-Asset & Intra-Crypto Correlations

Pairwise daily closed-PnL correlations across `1,461` aligned calendar days:

| Pair | All-Day Pearson `r` | `p`-value | Active-Union `r` (`n` days) | Spearman `ρ` |
| --- | ---: | ---: | ---: | ---: |
| **919t Baseline Portfolio** | | | | |
| US100 ORB vs. XAUUSD ARB | -0.0006 | 0.9802 | -0.0079 (595) | -0.0160 |
| US100 ORB vs. Crypto VolTrend | +0.0132 | 0.6149 | +0.0082 (648) | -0.0015 |
| XAUUSD ARB vs. Crypto VolTrend | -0.0217 | 0.4066 | -0.0352 (311) | -0.0146 |
| **Intra-Sleeve Crypto Pair** | | | | |
| BTCUSD vs. ETHUSD | +0.2301 | 0.0000 | +0.2227 (206) | +0.1756 |
| **950t Native WFO Sensitivity** | | | | |
| US100 ORB (WFO) vs. XAUUSD ARB | -0.0233 | 0.3725 | -0.0314 (593) | -0.0510 |
| US100 ORB (WFO) vs. Crypto VolTrend (Native 2.0x) | +0.0361 | 0.1682 | +0.0315 (660) | -0.0013 |
| XAUUSD ARB vs. Crypto VolTrend (Native 2.0x) | -0.0168 | 0.5201 | -0.0281 (329) | -0.0022 |

---

## Figure Previews

![Aligned Four-Year Compounding Equity Curves](paper/figures/fig1_equity_curves.png)

![Underwater Trailing Drawdown Trajectories](paper/figures/fig2_underwater_drawdown.png)

![Walk-Forward Optimization IS vs. OOS Annualized Returns](paper/figures/fig3_is_vs_oos.png)

![Daily OOS Return Correlation Heatmap](paper/figures/fig4_correlation_heatmap.png)

---

## Methodological Limitations

- **Tick Boundary (`2024-04`) & Replay Scope:** Broker `.tkc` real-tick archives begin in `2024-04` (`2024-04-08` for BTCUSD and ETHUSD), placing `W01–W06` on 1-minute OHLC (`model=1`) and `W07–W16` on Real Ticks (`model=4`). Under native `600 ms` latency, `W01–W06` show `$0.00` delta whereas `W07–W16` absorb the full `-$66.63` delta; US100 slippage and spread-blowout sweeps are post-hoc deterministic trade-log replays (`$20.00`/index-point/lot).
- **XAUUSD Small-Sample Windows & Rollover Exposure:** XAUUSD ARB generates `128` OOS trades over four years (`2–14` per quarter: `W05=2`, `W16=3`, `W01=4`), producing unstable per-window Sharpe estimates, and `39.1%` of WFO OOS trades remain open across the `17:00` NY rollover (`80–160` pt spread spikes).
- **Crypto `2.0x` Minimum-Lot Unlock:** Native `2.0x` quarterly WFO executes `284` trades (`139` BTCUSD, `145` ETHUSD) vs. `251` in `1.0x` `FIXED_BASE` (`106` BTCUSD, `145` ETHUSD), adding `33` net BTCUSD trades when `0.70%` risk crosses the `0.01`-lot minimum floor under `InpAllowMinLotOverride=false`; `32.04%` of net profit concentrates in the best single day, and ETHUSD history begins `2020-02` in the 7.5-year stress test.
- **Zero-Day Correlation Dilution:** Intermittent trading yields `311` active-union days for XAUUSD vs. Crypto in `919t` (`329` in `950t`) out of `1,461` calendar days, diluting all-calendar Pearson `r`; active-union Pearson `r` and Spearman `ρ` are reported alongside all-day `r` to confirm near-zero dependence.
- **Sequence Risk & Trailing Drawdown Fragility:** The `950t` native WFO portfolio reaches `10.86%` trailing drawdown while recording only `2.52%` static drawdown because the drawdown occurred late from peak equity; if that streak occurred on Day 1 from `$10,000`, it would breach a `10%` static floor, and `6%–8%` trailing rules yield `20.15%–47.61%` 1-year and `64.34%–94.29%` 4-year block-bootstrap ruin.

---

## Repository Structure

```text
.
├── .gitignore
├── CITATION.cff
├── LICENSE
├── README.md
├── data/
│   └── metrics_summary.json
└── paper/
    ├── main.pdf
    ├── references.bib
    └── figures/
        ├── fig1_equity_curves.pdf
        ├── fig1_equity_curves.png
        ├── fig2_underwater_drawdown.pdf
        ├── fig2_underwater_drawdown.png
        ├── fig3_is_vs_oos.pdf
        ├── fig3_is_vs_oos.png
        ├── fig4_correlation_heatmap.pdf
        └── fig4_correlation_heatmap.png
```

---

## Artifact Integrity

- `data/metrics_summary.json` SHA-256: `341948952AFADC1848EEEFC35CF4A3476068B9104393009681DFEA410BB7763C` (original, unscrubbed; matches manuscript lock hash).

---

## Citation

```bibtex
@techreport{poernomo2026mql5wfo,
  author      = {Mirza Adjie Poernomo},
  title       = {Cross-Asset Systematic Blending under Realistic Execution Constraints: Walk-Forward Validation of US100 ORB, XAUUSD Session Breakout, and Crypto Volatility-Scaled Trend Following},
  institution = {Independent Researcher},
  year        = {2026},
  month       = {December},
  url         = {https://github.com/Xtecy/multi-asset-mql5-wfo-paper},
  note        = {Preprint: [SSRN URL — pending upload]}
}
```

---

## License & Disclaimer

This repository is licensed under the Creative Commons Attribution 4.0 International License (`CC-BY-4.0`); see [`LICENSE`](LICENSE).

**Disclaimer:** This repository and its accompanying manuscript are provided strictly for academic, educational, and empirical research purposes. Nothing herein constitutes financial, investment, or trading advice. Past simulated, walk-forward, or out-of-sample performance does not guarantee future results.
