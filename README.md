# Hi, I'm Isha Das

Data Engineer in Bhubaneswar, India. I support production ETL pipelines in wealth management (Ab Initio, SQL, Unix/Linux, Stonebranch) at TCS, and I build Python tools for options trading and backtesting on the side.

Microsoft Certified: **Fabric Data Engineer Associate (DP-700)** and **Azure Data Fundamentals (DP-900)**.

## What I work on

- **Data engineering:** ETL workflows, source-to-target validation, root-cause analysis, incident resolution within SLA, UAT and production go-live. Planning an Ab Initio to Microsoft Fabric migration (Lakehouse, Delta tables, PySpark).
- **Trading systems in Python:** an options backtesting engine and a Zerodha Kite Connect strangle runner.

## Projects

### Options Backtesting Engine
Event-driven backtesting for NSE index options and futures on end-of-day data. Python, DuckDB, Parquet, SQLite, FastAPI, React.

- Parquet storage read through DuckDB, a SQLite run registry, a dated cost model (STT, stamp duty, exchange, SEBI, GST) and reproducible runs.
- Strategies: Monthly Iron Fly, Iron Condor, futures trend sample.
- 382 automated tests, hand-rebuilt trades, and an independent re-implementation that matched the engine to the paisa on 28 of 28 months.
- Results are daily-bar based and are not validated against a broker. They are not evidence that a strategy makes money.

Code is in a private repository. Happy to walk through it on request.

### BankNifty Auto Strangle
Automated index-options strangle runner on Zerodha Kite Connect: strike selection by target premium, rule-based adjustments driven by Excel parameter files, per-lot stop-loss and target, auto square-off, Telegram alerts.

Code is in a private repository (it handles broker credentials).

## Tech

Python | SQL | Java | pandas | DuckDB | FastAPI | Ab Initio | Unix/Linux | Git | Microsoft Fabric | Azure | PySpark (learning)

## Contact

[LinkedIn](https://www.linkedin.com/in/isha-das-a91524213/) | ishadas1607@gmail.com
