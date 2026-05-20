# Portfolio Rebalancer

A single-file browser app for calculating how to distribute new investment capital across ETFs/stocks to reach target allocations.

## Usage

Open `index.html` directly in any browser — no server, no install, no build step.

## What it does

Enter your current holdings and target allocation percentages. When you add a new investment amount, the app calculates how many **whole shares** to buy of each position to get as close as possible to your targets.

### Columns

| Column | Input / Calculated | Description |
|---|---|---|
| Name / Ticker | Input | Free-form label (e.g. `VWCE`, `S&P 500`) |
| Shares | Input | Number of shares currently held |
| Price (€) | Input | Current share price |
| Value (€) | Calculated | Shares × Price |
| Current % | Calculated | Position's share of total portfolio |
| Target % | Input | Desired allocation percentage |
| Delta % | Calculated | Target − Current (green = underweight, red = overweight) |
| New Shares | Calculated | Whole shares to buy from new investment |
| After % | Calculated | Allocation after purchasing new shares |

### Summary panel

Appears when a new investment amount is entered:

- **Portfolio before** — total current value
- **New investment** — the amount entered
- **Shares cost** — actual spend (always ≤ new investment)
- **Remaining cash** — unspent amount after whole-share purchases
- **Portfolio after** — new total after purchases

## Number format

All inputs use **European decimal notation**: comma as decimal separator, dot as thousands separator (e.g. `1.234,56`).

## Allocation algorithm

For each underweight position the app calculates:

```
ideal value = (target% / 100) × (current portfolio + new investment)
deficit     = ideal value − current value
new shares  = floor(deficit / price)
```

When overweight positions exist (no selling), the underweight deficits can collectively exceed the new investment. In that case all deficits are scaled down proportionally before flooring, ensuring total spend never exceeds the investment amount. Remaining cash is the natural result of whole-share rounding.

A warning is shown if target percentages do not sum to 100 %.

## Data persistence

All entered data (names, shares, prices, target %) is saved automatically to `localStorage`. Data is restored on next open — no re-entry needed.

## Rows

Start with 4 default rows. Use **+ Add row** to add more and the **×** button to remove any row.
