## Tiago Costa

**Quantitative research · systematic futures strategies · Python**

Computer Engineering student at FCUL (Lisbon). I research systematic trading strategies on futures, with the
emphasis on whether a result survives scrutiny: hypotheses and pass criteria fixed before any run, test periods
that are never tuned on, realistic transaction costs, and explicit control for the number of ideas tried.
Negative results are reported with the same detail as positive ones.

### Research

- **[edge-or-noise](https://github.com/tiagocosta1234/edge-or-noise)** · research agent, v1.0 on PyPI
  (`pip install edge-or-noise`). Turns a strategy idea written in plain English into an exact, locked rule set,
  tests it on held-out data with multiple-testing control, and returns a verdict: edge or noise. The rule
  language and the trial log are designed so that the agent itself cannot overfit.
- **[Two billion intraday strategies, zero edges](https://github.com/tiagocosta1234/billion-strategies)** ·
  2,057,965,056 intraday rules on 8 markets with 13 years of minute data, and the same search on shuffled, fake
  markets. After correcting for the number of tries, no rule held up. A study of how backtests mislead.
- **[Intraday session breakouts](https://github.com/tiagocosta1234/session-breakout-research)** · about 3,800
  pre-registered variants at the New York, London and Tokyo opens on the Nasdaq, S&P 500, DAX, gold, silver and
  crypto (2013–2026). One rule held up out of sample: the Nasdaq-100 opening range at the New York cash open
  (+0.16 R per trade, 7 of 8 years positive). Nothing at the London or Tokyo opens survived costs.
- **[EMA trend systems on futures](https://github.com/tiagocosta1234/ema-futures-study)** · 12 strategies on
  13 futures markets (2001–2026) with walk-forward testing and cost stress. Fast systems lose after costs; one
  slower system passed narrowly and is a candidate for confirmation on new data, not a proven edge.

### Software

- **[No Middleman](https://tiagocosta1234.github.io/no-middleman/)** · direct booking site for a family with three
  apartments in Lagos, Portugal, with prices, replies in three languages, checks against double bookings and
  drawings of the real buildings. [Code](https://github.com/tiagocosta1234/no-middleman).

### Methods

- **Research design:** pre-registration (rules and pass bars hashed before the run), development and untouched
  test periods, walk-forward evaluation, single-look tests, disclosure of every change made after a result.
- **Statistics:** bootstrap and permutation tests, Bonferroni and Benjamini–Hochberg corrections, random-walk
  baselines for win rates and targets, sample-size requirements for separating a small edge from luck.
- **Costs and execution:** per-market spread, slippage and fee models; limit versus market entries and adverse
  selection; intrabar stop/target ambiguity; futures rolls and financing.
- **Strategy families:** opening-range and session breakouts, trend following, mean reversion, intraday momentum,
  calendar effects, and machine-learning direction models (gradient boosting on 81 technical and macro features).

### Findings so far

Almost every fast intraday idea loses after costs. Target size changes the win rate, not the edge. Filters chosen
in-sample rarely survive out of sample. The effects that held up were slow, or tied to one market's own open.

### Stack

Python · pandas · NumPy · SciPy · scikit-learn · XGBoost · pytest · GitHub Actions · local LLMs (Ollama)

Open to quantitative research and software engineering internships.
[LinkedIn](https://www.linkedin.com/in/tiago-costa-5848a9404/)
