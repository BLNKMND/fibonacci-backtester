# Planning for an MVP - Fibonacci Backtester

This document captures all questions and considerations for building a Fibonacci backtesting desktop application for MNQ trading on Linux Arch.

---

## Technology & Architecture

1. **What tech stack do you prefer?**
   - Python + Tkinter/PyQt/Tauri?
   - Web-based (localhost browser) with Python backend + JavaScript frontend?
   - Native Linux (GTK/Qt)?
   - Terminal-based (TUI with `rich`, `blessed`, or `textual`)?

2. **Where does your CSV data come from?**
   - Exported from trading platform (NinjaTrader, TradingView, ThinkOrSwim)?
   - API feed (Interactive Brokers, Tradovate, etc.)?
   - Manual entry?
   - What columns does it have? (timestamp, open, high, low, close, volume?)

3. **How often is data updated?**
   - Real-time during market hours?
   - Daily/weekly batch?
   - End-of-day only?

---

## Fibonacci Strategy

4. **Which Fibonacci levels do you want to test?**
   - Standard levels: 0.236, 0.382, 0.5, 0.618, 0.786, 1.0, 1.618, 2.618?
   - Custom levels?

5. **Retracements, Extensions, or both?**

6. **How do you define the swing points?**
   - Manual selection?
   - Automatic (highest high / lowest low over N bars)?
   - Pivot points?

7. **What are your entry rules?**
   - Bounce off a level?
   - Break through?
   - Reject?
   - Confluence with other indicators?

8. **Exit rules?**
   - Target next Fib level?
   - Stop loss at previous level?
   - Fixed ticks/points?

---

## MNQ Specifics

9. **What timeframes?**
   - 1m, 5m, 15m, 30m, 1h, 4h, daily?

10. **Session hours?**
    - Regular Trading Hours (9:30 AM - 4:00 PM ET)?
    - Overnight (6:00 PM - 9:30 AM ET)?
    - Both?

11. **Do you need contract rollover handling?**
    - MNQ rolls quarterly - March, June, September, December

12. **Point/tick values?**
    - MNQ = $0.50 per tick, $5.00 per point

---

## GUI Requirements

13. **What should the GUI display?**
    - Raw data table?
    - Charts (candlestick with Fibonacci overlays)?
    - Backtest results (win rate, P&L, drawdown)?
    - Trade log?
    - All of the above?

14. **Do you want real-time updates** or review historical backtests?

---

## Cronjob & Automation

15. **What exactly should the cronjob do?**
    - Download new data from API?
    - Process/organize CSV files by date/symbol?
    - Run the backtest automatically?
    - Generate reports?

16. **How often should it run?**
    - Every hour?
    - Once daily at market close?

17. **Where are CSV files stored?**
    - Specific directory path?

18. **Do you want notifications?**
    - Desktop notification?
    - Email?
    - Log file?

---

## Data Storage

19. **Do you need a database?**
    - SQLite?
    - PostgreSQL?
    - Or just CSV processing?

20. **How far back do you want to backtest?**
    - Days?
    - Months?
    - Years of data?

---

## Additional Considerations

- Error handling and logging
- Data validation (missing/corrupt CSV data)
- Performance optimization for large datasets
- Export capabilities (PDF reports, CSV exports)
- Multi-monitor support
- Keyboard shortcuts for GUI
- Dark/light theme preferences
- Backup strategy for data

---

*Document created: 2026-02-11*
