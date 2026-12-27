# Algo trading platform

A platform for writing, testing and running trading algorithms on prediction markets: **Strike**, **Kalshi** and **Polymarket**.

Built by **Nemanja Maslaković** (team lead and software architect) and a small team.

**The source code is private.** I am glad to walk you through it on a call: [nemanja-maslakovic.vercel.app](https://nemanja-maslakovic.vercel.app)

![The customer portal: the page of one algorithm with its equity curve, in sample data](images/algo-desktop.jpg)

**Stack:** Python 3.12 · FastAPI · PostgreSQL · Redis · Docker · Next.js · TypeScript

## What it does

- **One strategy, three modes.** The same Python code runs in a backtest, in paper trading and in live mode. Live orders are off by default.
- **Three venues behind one interface.** An algorithm does not know which exchange it is trading on.
- **Backtests on our own data.** A recorder saves order books, trades and prices around the clock.
- **One container per algorithm.** A crash in one does not stop the others.
- **A dashboard** with statistics for every algorithm and every venue.

## How it fits together

```
┌──────────────────────────────────────────────────────────┐
│  Dashboard: algorithms, markets, backtests               │
└──────────────┬───────────────────────────────────────────┘
               │ REST + WebSocket
┌──────────────┴───────────────────────────────────────────┐
│  Backend API: accounts, algorithm lifecycle, statistics  │
├──────────────────────────────────────────────────────────┤
│  Runtime: one Docker container per algorithm             │
├──────────────────────────────────────────────────────────┤
│  Paper engine: venue demo accounts, or simulated fills   │
├──────────────────────────────────────────────────────────┤
│  Connectors: Strike │ Polymarket │ Kalshi                │
├──────────────────────────────────────────────────────────┤
│  Recorder: order books, trades and prices, day and night │
└──────────────────────────────────────────────────────────┘
```

## The rest of the platform

- [Customer portal](https://github.com/notKeallen/algofront)
- [Executor](https://github.com/notKeallen/algos-executor)
- [Strike Markets backend](https://github.com/notKeallen/polymarketback)
