# Trade Journal Analyzer

Drop in a CSV trade log and get told what you are doing wrong.
Everything is computed locally in your browser. Your trade data
never leaves your computer. A Content Security Policy in the page
blocks all network requests, so that is enforceable, not a promise.

Companion tools: [Prop Eval Simulator](https://dylanquick.github.io/prop-eval-simulator/)
and [Position Size Calculator](https://dylanquick.github.io/position-size-calculator/).

## What it does

- Parses Tradovate Performance.csv exports exactly, plus generic
  trade-level and fill-level CSVs. Split fills and double entries
  merge into one trade. Scale-ins stay attached to the position.
- Summary stats: total P&L, win rate, average win and loss, profit
  factor, expectancy, best and worst day, equity curve.
- Daily P&L calendar. Each day is a box with its total, color scaled
  by size, with the New York and Night/Asia split inside the box.
- Session breakdown: New York 9:30 AM to 6:00 PM, Night/Asia
  7:00 PM to 9:30 AM, with per-session P&L, win rate, and expectancy.
- Leak report ranked by dollar impact: size creep after losses,
  revenge re-entries, overtrading by trade number, time of day,
  hold time on winners vs losers, day of week, post-streak behavior.
- Sample data button with planted bad habits, so anyone can see the
  analysis work without a trade log handy.

## Why I built it

Most trade journals record trades and charge a monthly fee to store
your financial data on their servers. This one is free, private, and
focused on behavior: not just what you made, but which habits are
costing you money, with your own numbers as evidence.

## Assumptions

Timestamps are interpreted in the selected timezone. Session times
are Eastern. Calendar days are futures trading days, rolling at
6:00 PM ET. P&L is taken from the CSV when present, or computed
from fills using standard futures point values. Tradovate exports
are gross; use the fees-per-contract input for net numbers.
Illustrative only, not financial advice.

## Tech

Single self-contained HTML file, vanilla JavaScript, no dependencies.
