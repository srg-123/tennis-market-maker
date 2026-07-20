# tennis-market-maker

A tennis prediction-market-making bot, built in phases with paper-trading validation at each step. No live feed and no real order placement yet — everything here runs against simulated matches.

## What's here

- **`tennis_pricing.py`** — a recursive Markov-chain win-probability engine. Given per-point serve-win probabilities for two players, computes the live win probability for a match from any current score state (mid-point, mid-game, mid-tiebreak, mid-set). Includes a point-by-point match simulator (`iter_points`), a pure state-transition function (`advance_state`), and a "how much is riding on the next point" sensitivity measure (`point_sensitivity`). Self-validated via symmetry/monotonicity checks and Monte Carlo cross-validation against an independent simulator — run `python3 tennis_pricing.py`.
- **`market_maker.py`** — a paper-trading quote engine on top of the pricing engine. Posts bid/ask around fair value, simulates two independent fill mechanisms (a "toxic" one where true value crosses our quote, and an informationless noise-trader arrival), tracks position/PnL, and includes an Avellaneda-Stoikov-inspired inventory-skew layer adapted for a discrete, resolving probability process rather than a literal port of the continuous-time formula. Run `python3 market_maker.py` for a paired skew-on/skew-off comparison report.

## What's not here yet

- A live tennis point-by-point data feed (still unresolved — no data source has been chosen)
- Real order book / live order placement on a prediction market (this is paper-trading only, by design)
- Persistent markout/CLV logging (currently computed in-memory only)

## Key findings so far

Naive symmetric quoting loses heavily to "toxic" fills — cases where the true win probability has already moved past a resting quote before it can react, confirmed by direct measurement rather than assumption. A noise-trader mechanism gives the model its first genuine source of profit, but toxic fills still dominate by volume. Inventory skew mechanically reduces position size as designed, but at an untuned default doesn't yet flip aggregate PnL positive — no historical data exists yet to calibrate its parameters.

## Requirements

Standard library only (Python 3.10+, for `X | None` type hints). No external dependencies.
