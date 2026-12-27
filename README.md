# ThaiESG, RMF & SSF Portfolio Optimizer (v3.3 — Bilingual TH / EN)

A privacy-first, zero-dependency quantitative web application for optimizing Thai tax-deductible investment portfolios (**ThaiESG**, **RMF**, and legacy **SSF / PVD**). Built as a self-contained single-file `index.html` dashboard, all tax calculations and quadratic programming solvers run 100% client-side in the browser with zero server calls.

## Highlights & Core Features

- **Bilingual Interface (`TH` / `EN`):** Instant live toggle between Thai (B.E. calendar) and English (C.E. calendar), or launch directly in English via `?lang=en`.
- **Thai Tax Quota & Progressive Bracket Engine (Tax Year 2026 / B.E. 2569):**
  - Computes remaining deduction caps across **ThaiESG** (30% of assessable income up to 300,000 THB; 5-year lock-up) and **RMF** (30% up to 500,000 THB combined with PVD, GPF, and pension insurance).
  - Calculates exact marginal and effective tax refunds across Thai progressive income tax brackets (0%–35%).
  - Supports **ThaiESG + RMF**, **ThaiESG Only**, or **RMF Only** modes, plus limited-budget prioritization (**Max Sharpe** vs. **Fastest Liquidity Unlock by Age**).
- **32 Granular Tax-Eligible Asset Classes:**
  - **Money Market & Fixed Income (3):** Thai Money Market, Thai ESG & Sovereign Bonds, Global Aggregate Bonds.
  - **Core, Country & Share-Class Equities (21):** Thai Large-Cap (SETESG/SET50), Thai High-Dividend, Thai Mid-Small Cap, Global Core (MSCI ACWI), Global Quality/Dividend, US S&P 500, US NASDAQ-100, US Small-Mid Cap, Pan-Europe (STOXX 600), Eurozone (EURO STOXX 50), Japan, Asia ex-Japan, ASEAN/Indonesia, Broad EM, EM ex-China, **China A-Shares (CSI 300)**, **China H-Shares (HSCEI)**, **All-China & China Tech**, **India**, **Vietnam**, and **South Korea**.
  - **Thematic, Sector & REITs (6):** Semiconductors, AI/Cloud/Cybersecurity, Healthcare & Biotech, Clean Energy & Climate, Thai/Asian REITs, and Global REITs & Infrastructure.
  - **Tax-Saving Commodities (2):** Physical Gold (RMF/SSF) and Precious Metals & Mining (RMF).
- **Mixed / Multi-Asset Fund Look-Through Engine:**
  - Enter existing **Conservative (25/75)**, **Balanced Thai (50/50)**, **Aggressive Thai (75/25)**, **Global Multi-Asset**, or **Custom Target-Date / PVD Mixed Plans** (with editable underlying weights). Holdings are automatically decomposed into core asset classes before optimization and drift checks.
- **7 Institutional Optimization Modes & Cross-Category Controls:**
  - **Markowitz Efficient Frontier** (Frank-Wolfe simplex QP solver): **Global Minimum Variance (GMV)**, **Maximum Sharpe Ratio**, **Balanced Growth**, and **Aggressive Growth**.
  - **Risk Parity (Equal Risk Contribution):** Equalizes risk contribution across enabled assets without relying on return forecasts.
  - **Goal Solvers & Cross-Category Sliders:** Solve for a **Target Net Return** or **Target Volatility**, drag category-level or asset-level sliders freely across groups, and pin individual asset weights (`🔒`).
- **Multi-Horizon Lookback & Interactive Correlation Matrix:**
  - Switch between **1Y, 3Y, 5Y, and 10Y** historical/equilibrium datasets with optional **30% Equilibrium Shrinkage** and **FX Unhedged / Hedged** modes.
  - Inspect pairwise diversification via a color-coded **Correlation Matrix Heatmap** (filterable between Active/Held assets and all 32 classes) with average pairwise correlation metrics.
- **Tax-Free SSF/PVD Rebalancing, 5/25 Drift Alerts & Net-of-Fee Shopping List:**
  - Separates existing holdings into **Switchable Buckets** (legacy SSF / PVD) vs. **Locked Holdings** (RMF / ThaiESG) and flags drift using institutional **5/25 Rule** bands.
  - Decomposes **Gross Return** into **TER Fee Drag**, **10% Dividend WHT**, and **Net Return**, generating fund-level buy orders across **Direct AMC E-Class**, **Single-Broker platforms** (Finnomena, InnovestX, Streaming Fund+, Dime!, K PLUS, SCB EASY, Bualuang, Krungsri), or **Custom Funds**.

## Quick Start & Deployment

### Run Locally
Clone the repository and open `index.html` in any modern web browser. No build step or dependencies required.

### Deploy on Vercel / GitHub Pages
1. Ensure the main dashboard file at the repository root is named **`index.html`** (lowercase).
2. **Vercel:** Import the GitHub repository into Vercel with **Framework Preset** set to `Other` and leave Build Command / Output Directory empty.
3. **GitHub Pages:** Go to **Settings -> Pages**, select **Deploy from a branch** (`main` / root `/`), and save.

## Disclaimer

This project is strictly for educational, quantitative modeling, and personal tax-planning simulation purposes and does not constitute financial, investment, or tax advice. Please verify fund prospectuses, cut-off times, and Revenue Department rules before investing.

## License

MIT License
