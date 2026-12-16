# Pre-Trade TCA Suite for Algorithmic Execution

Pre-trade transaction cost analysis for a basket of orders: estimate cost and risk across execution schedules, then solve for a participation rate per stock under three objectives.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/Pre-Trade-TCA-Suite-for-Algorithmic-Execution/blob/new/Pre_Trade_TCA.ipynb)

## What it estimates

For each order, as a function of percentage of volume (POV):

- **Market impact**, using an I-Star style power-law model in order size, volatility and POV
- **Timing risk**
- **Price appreciation** from expected drift
- **Trade time**, **expected cost** and **expected price**

## Strategies

| Strategy | Objective |
| --- | --- |
| POV sweep | Rates from 5% to 35% |
| Trade time sweep | Horizons from 0.25 to 3 days |
| Trader's dilemma | Minimize impact + lambda x timing risk (lambda = 0.20) |
| Minimize cost | Minimize impact and price appreciation, POV capped at 30% |
| Price improvement | Maximize (benchmark cost - impact) / timing risk (benchmark = 60 bp) |

## Input

`Book-PreTrade-Data.csv` is a sample book of 25 orders (20 buys, 5 sells) with these columns:

`Number, TradeDate, Symbol, Side, Shares, Price, Volatility, ADV, Beta, SideIndicator, Value, Weight, Size, AlphaBp`

`Size` is shares as a fraction of average daily volume.

## Results from the saved run

- POV sweeps and trade-time sweeps behave as expected: faster trading raises impact and lowers timing risk.
- Trader's dilemma (λ = 0.20): average optimal POV is 4.8% for buys and 4.5% for sells.
- Minimize cost: average expected cost is 94 bp for buys at a 7.8% POV, and 22 bp for sells. The sells' alpha works in their favor, so they trade as slowly as the one-day limit allows (4.3% POV).

## Running it

Open the notebook in Colab, run all cells and upload the CSV when prompted. Results are written to CSV files and plotted. It needs `pandas`, `numpy`, `scipy` and `matplotlib`. Model parameters are set near the top and can be changed.

## Known limitations

- Impact parameters are set by hand; the notebook does not calibrate them to trade data.
- The one-day horizon limit in minimize cost is a modeling choice; without some limit or a timing-risk penalty, an order whose alpha works in its favor would trade arbitrarily slowly.

### Fixed in this version

- For sell orders, the minimize-cost objective flipped the sign of price appreciation, so it did not match the reported expected cost. It now minimizes `MI + PA` for both sides, with every order required to finish within one trading day.
- The notebook also runs outside Colab: it reads `Book-PreTrade-Data.csv` from the repo folder when the Colab upload widget is not available.

## License

MIT
