## Tiago Costa

Third-year Computer Engineering student at FCUL, working towards a career in quantitative research.

Since June 2026 I have been testing trading ideas on futures, forex and crypto data. The main thing I have
learned is how to test honestly: write the rules and the pass criteria down before running anything, keep a
test period I never tune on, charge realistic costs, and correct for how many ideas I tried. Most ideas fail
those tests, and my write-ups say so.

### Projects
- [edge-or-noise](https://github.com/tiagocosta1234/edge-or-noise): an AI research agent that turns a trading
  idea written in plain English into exact rules, tests them, and says whether the result is an edge or noise.
  It is built so the agent cannot overfit: a fixed rule language, held-out data and multiple-testing control.
- [Do 12-period EMA strategies work on futures?](https://github.com/tiagocosta1234/ema-futures-study):
  12 EMA strategies on 13 futures (2001–2026), pass criteria written before any run, walk-forward tests and
  cost stress. Fast EMA systems lose after costs; one slower system passed narrowly and is a candidate to
  confirm on new data, not a proven edge.
- [beginner-quant-research](https://github.com/tiagocosta1234/beginner-quant-research): the full five-month
  log, failures included, with [the statistics behind my tests](https://github.com/tiagocosta1234/beginner-quant-research/blob/master/docs/statistics.md)
  and [the one idea that held up](https://github.com/tiagocosta1234/beginner-quant-research/tree/master/drift_book),
  rebuilt on free data with one command.
- [Do intraday breakout strategies work?](https://github.com/tiagocosta1234/session-breakout-research): about 3,800
  pre-registered breakout variants at the New York, London and Tokyo opens on Nasdaq, S&P 500, DAX, gold, silver and
  crypto (futures 2019–2026, CFDs 2013–2026). One rule held up, the Nasdaq-100 opening box at the New York cash open
  (+0.16 R a trade, 7 of 8 years positive); nothing at the London or Tokyo opens survived costs.

### What I have studied so far
- **Research design:** pre-registration (rules and pass bars hashed before the run), development and
  untouched test periods, walk-forward testing, single-look tests, disclosing every change made after a result.
- **Statistics:** bootstrap and permutation tests, Benjamini-Hochberg and Bonferroni corrections, random-walk
  baselines for win rates and targets, how many trades it takes to tell a small edge from luck.
- **Costs and execution:** spreads, slippage and fees per market, limit versus market entries and adverse
  selection, stop and target in the same bar, holding costs (swaps versus futures financing).
- **Strategy families tested:** opening-range and session breakouts, EMA trend systems, mean reversion,
  intraday momentum, calendar effects (turn of the month, overnight drift), and machine-learning direction
  models (gradient boosting on 81 technical and macro features).
- **What the data said:** almost every fast intraday idea loses after costs; target size changes the win rate,
  not the edge; filters picked in-sample rarely survive out of sample; the ideas that held up were slow or
  tied to one market's own open.

Currently learning: time-series statistics, market microstructure and writing reproducible research code.

Open to internships and always happy to get feedback on my work: you can reach me on
[LinkedIn](https://www.linkedin.com/in/tiago-costa-5848a9404/).

**Tools:** Python, pandas, NumPy, SciPy, scikit-learn, XGBoost, matplotlib, pytest, Pine Script, Git
