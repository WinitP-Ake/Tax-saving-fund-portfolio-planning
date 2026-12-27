# ThaiESG, RMF & SSF Portfolio Optimizer

A privacy-first, zero-dependency interactive web dashboard for optimizing Thai tax-deductible investment portfolios (**ThaiESG**, **RMF**, and legacy **SSF / PVD**). Built as a self-contained single-file HTML application, all tax and quantitative calculations run 100% locally in the browser with zero server calls.

## Key Features

- **Thai Tax Quota & Progressive Bracket Engine (Tax Year 2026 / B.E. 2569):**
  - Automatically computes remaining deduction caps across **ThaiESG** (30% of assessable income up to 300,000 THB; 5-year lock-up) and **RMF** (30% up to 500,000 THB combined with PVD, GPF, and pension insurance).
  - Calculates exact marginal and effective tax refunds across Thai progressive income tax brackets (0%–35%).
  - Supports flexible bucket modes (**ThaiESG + RMF**, **ThaiESG Only**, or **RMF Only**) and limited-budget prioritization (**Max Sharpe** vs. **Fastest Liquidity Unlock by Age**).
- **19 Tax-Eligible Asset Classes Across 4 Categories:**
  - **Fixed Income:** Thai Sustainability Bonds (ESG) and Global Aggregate Bonds.
  - **Core & Regional Equities:** Thai Passive ESG/SET, Global (MSCI ACWI), US (S&P 500, NASDAQ-100), Pan-Europe, Eurozone, Japan, Asia ex-Japan, EM ex-China, China, and India/Vietnam.
  - **Thematic & Sector Funds:** AI/Semiconductors/Cybersecurity, Healthcare & Biotech, Clean Energy & Global ESG, and Global REITs & Infrastructure.
  - **Tax-Saving Commodities:** Physical Gold (RMF/SSF) and Precious Metals & Mining (RMF).
- **Institutional Portfolio Optimization (7 Modes):**
  - **Markowitz Efficient Frontier:** In-browser Quadratic Programming (Frank-Wolfe simplex solver) for **Global Minimum Variance (GMV)**, **Maximum Sharpe Ratio**, **Balanced Growth**, and **Aggressive Growth**.
  - **Risk Parity (Equal Risk Contribution):** Volatility- and correlation-driven solver equalizing risk contribution across active assets without relying on return forecasts.
  - **Goal Solvers & Cross-Category Sliders:** Solve directly for a **Target Net Return** or **Target Volatility**, or adjust weights manually across categories with per-asset weight pinning.
- **Multi-Horizon Lookback & Shrinkage:**
  - Switch between **1Y, 3Y, 5Y, and 10Y** historical/equilibrium parameter sets, toggle **30% Equilibrium Shrinkage** to mitigate estimation error, and compare **FX Unhedged vs. Hedged** assumptions.
- **Holistic Rebalancing & Institutional Drift Alerts:**
  - Separates existing holdings into **Switchable Tax Buckets** (legacy SSF / PVD plans that can be rebalanced tax-free) and **Locked Holdings** (existing RMF / ThaiESG).
  - Flags portfolio drift using institutional **5/25 Rule** bands, fixed **±5% Absolute Bands**, or custom thresholds.
- **Net-of-Fee Analytics & Actionable Shopping List:**
  - Decomposes **Gross Expected Return** into **TER Fee Drag**, **10% Dividend Withholding Tax**, and **Net Expected Return**, plus cumulative 5-year fee estimates.
  - Generates fund-level buy orders tailored to **Lowest-TER E-Class channels**, **Single-Broker / Open-Architecture platforms** (Finnomena, InnovestX, Streaming Fund+, Dime!, K PLUS, SCB EASY, Bualuang, Krungsri), or **Custom Fund** inputs.
- **Portable & Shareable:**
  - Save state to `localStorage`, share portfolio allocations via encoded URL hashes, export/import `.json` snapshots, and download `.ics` calendar reminders for quarterly rebalancing.

## Quick Start

### Run Locally
1. Download `thaiesg-rmf-v3.html` (or clone this repository).
2. Double-click the HTML file to open it in any modern browser (Chrome, Safari, Firefox, Edge). No build step, Node.js, or internet backend required.

### Deploy for Free (GitHub Pages)
1. Rename `thaiesg-rmf-v3.html` to `index.html` and push it to your GitHub repository.
2. Go to **Settings -> Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` (root `/`), and click **Save**.
4. Your live interactive dashboard will be published at `https://<your-username>.github.io/<repo-name>/`.

## Disclaimer

This tool is provided strictly for educational, quantitative modeling, and personal tax-planning simulation purposes. It does not constitute financial, investment, or tax advice. Past performance and modeled expected returns do not guarantee future results—please verify fund prospectuses, cut-off times, and Revenue Department regulations before investing.

## License

MIT License
