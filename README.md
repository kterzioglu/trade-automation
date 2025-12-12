# trade-automation
Built a proprietary mean-reversion pairs trading automation system for a private equity client.

Part 1 – High-performance screener: Daily scanned 5,000+ US equities (≈25 million pairwise combinations) 
using cointegration (Engle-Granger) + half-life filters to identify statistically significant, short-term mispricings. 
Reduced universe to 20–40 high-probability pairs for portfolio optimization.

Part 2 – Fully automated execution engine connected to Interactive Brokers API (Python + ib_insync): position sizing, risk limits, real-time entry/exit on z-score thresholds, and daily reconciliation.

Delivered production-ready system with backtest module and live monitoring dashboard. 

All code and data remain confidential per NDA.
