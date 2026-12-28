# From contract to cash: margin and liquidity on a physical copper cargo

**Question.** In a more volatile world (tariffs, conflicts, disrupted shipping routes), how does a commodity trader protect both its **margin** and its **cash**, from the signature of a contract to the final payment?

The notebook follows a 10,000 t copper cathode cargo through its full life:

1. **Contract**: quotational periods (QP), premiums, quantity tolerance, provisional and final invoices.
2. **Hedge**: pricing hedge with futures as each QP day fixes, daily P&L physical vs paper.
3. **Reconciliation**: provisional vs final invoices split into the remaining balance, the price effect and the weight effect, with a check for unexplained breaks.
4. **Liquidity**: the cash needed to pay variation margin on the hedge, replayed for every month since 2015.
5. **Stress test**: Monte Carlo simulation of the liquidity buffer per cargo at 20% to 60% volatility.

Notebook: `notebooks/cargo_lifecycle_margin_liquidity.ipynb`

## How to run
```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook
```

## Disclaimer
Educational project based on public data (COMEX copper futures via Yahoo Finance). Contract terms and costs are illustrative assumptions. Nothing here is investment advice.

---
Melek Kaya – MSc Financial Markets & Investments, SKEMA Business School · See also [commodity-trading-mechanics](https://github.com/MelekKaya10/commodity-trading-mechanics)
