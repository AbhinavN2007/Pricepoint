# PricePoint — Dynamic Price Optimization for UrbanCart Retail

A dynamic pricing and elasticity modeling project that estimates SKU-level price elasticity of demand using log-log regression, flags mispriced SKUs, generates constrained price recommendations, and simulates Q1 2025 (Jan–Mar 2025) portfolio revenue and profit impact.

## Key Results (90-Day Simulation: Jan–Mar 2025)

From [`outputs/portfolio_summary.csv`](outputs/portfolio_summary.csv):
- **Profit:** `+7.50%` (from `70.06M` to `75.31M`)
- **Gross Margin:** `+1.15 pp` (from `14.65%` to `15.81%`)
- **Revenue:** `-0.34%` (from `478.08M` to `476.47M`)

### Category-Level Profit Impact

From [`outputs/category_summary.csv`](outputs/category_summary.csv):

| Category | Revenue Change (%) | Profit Change (%) |
| --- | ---: | ---: |
| Books & Stationery | +0.87% | +33.54% |
| Groceries | +2.43% | +22.68% |
| Sports & Fitness | -1.70% | +16.62% |
| Pet Supplies | +0.37% | +15.17% |
| Beauty & Personal Care | +0.23% | +15.17% |
| Electronics | -0.83% | +6.12% |
| Home & Kitchen | +0.15% | -0.07% |
| Apparel | +0.14% | -7.10% |

## Methodology

Implemented in [`PricePoint_Final.ipynb`](PricePoint_Final.ipynb):

1. **Data Integration & Promo Split:** Combines transaction history, product master (cost and margin targets), promotional calendar (2022–2024 training vs. Jan–Mar 2025 simulation window), weekly inventory levels, and weekly competitor prices.
2. **SKU-Level Elasticity Estimation:** Fits a log-log regression per SKU:
   ```text
   log(1 + Quantity_Sold) ~ log(Price) + is_promo + Stockout_Flag
   ```
   Statistically insignificant SKUs (`p >= 0.05`) fall back to the mean elasticity of reliable SKUs in the same category.
3. **Mispricing Detection:** Classifies SKUs as elastic (`e <= -1`) or inelastic (`-1 < e < 0`) and flags underpriced inelastic SKUs (margin below target) and overpriced elastic SKUs (margin above target).
4. **Constrained Price Optimization:**
   - **Elastic SKUs:** Uses profit-maximizing markup $P^* = \text{Cost} \times \frac{e}{e + 1}$.
   - **Inelastic SKUs:** Applies controlled price increases capped at a maximum 3% volume drop ($P \le P_{\text{init}} \times 0.97^{1/e}$).
   - **Guardrails:** Enforces a $\pm 20\%$ bound from historical average price, corporate minimum margin targets, and competitor price alignment (using Jan–Mar 2024 competitor and stockout data as a Q1 stand-in).
5. **90-Day Simulation:** Evaluates expected demand, revenue, and profit across regular days and Q1 2025 promotional events (Republic Day Sale, Valentine Week, Holi Spring Sale).

## Repository Structure

```text
Pricepoint/
├── PricePoint_Final.ipynb                  # End-to-end analysis, modeling, and simulation notebook
├── data/                                   # Raw input datasets
│   ├── competitor_prices.csv
│   ├── inventory_levels.csv
│   ├── product_master.csv
│   ├── promo_calendar.csv
│   └── transactions.csv
└── outputs/                                # Generated deliverables
    ├── category_summary.csv
    ├── portfolio_summary.csv
    ├── price_recommendations_full.csv
    └── simulation_detail_jan_mar_2025.csv
```

## Running the Notebook

1. Install Python dependencies:
   ```bash
   pip install pandas numpy matplotlib statsmodels jupyter
   ```
2. Open and run all cells in `PricePoint_Final.ipynb`:
   ```bash
   jupyter notebook PricePoint_Final.ipynb
   ```
