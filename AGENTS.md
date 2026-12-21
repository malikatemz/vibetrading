# AGENTS.md

Agent-first crypto trading framework, published to PyPI as `vibetrading`. A strategy is a
Python function decorated with `@vibe` that calls sandbox functions (`get_perp_price`, `long`,
`get_futures_ohlcv`, ...). The same code runs in backtest and in live trading.

## Setup

```bash
pip install -e ".[dev]"          # pytest, pytest-cov, ruff
pip install -e ".[all]"          # every exchange adapter
pip install -e ".[hyperliquid]"  # one adapter: hyperliquid, extended, paradex, lighter, aster
```

Requires Python >= 3.10; CI tests 3.10, 3.11 and 3.12.

## Commands

```bash
pytest                                                                    # full suite
pytest tests/test_backtest_engine.py                                      # one file
pytest --cov=vibetrading --cov-report=term-missing --cov-fail-under=55    # exactly what CI runs
ruff check vibetrading/ tests/ && ruff format --check vibetrading/ tests/ # exactly what CI runs
ruff check --fix vibetrading/ tests/ && ruff format vibetrading/ tests/
```

The CLI is installed as `vibetrading` (`vibetrading --help`):

```bash
vibetrading template --list
vibetrading template momentum asset=ETH leverage=5 -o strategy.py
vibetrading validate strategies/macd_trend_follower.py
vibetrading download BTC ETH --exchange binance --interval 1h
vibetrading backtest strategies/macd_trend_follower.py -i 1h -b 10000   # add --json for pipelines
```

`backtest` and `download` hit the network for OHLCV data; the unit tests do not.

## Layout

- `vibetrading/` — package. Public modules: `strategy` (generate / validate / analyze),
  `backtest`, `live`, `compare`, `sandbox`, `tools`, `templates`, `indicators`, `sizing`,
  `cli`. Everything underscore-prefixed (`_core/`, `_agent/`, `_metrics/`, `_models/`,
  `_exchanges/`, `_tools/`, `_utils/`) is internal.
- `tests/` — flat `test_*.py` files, no conftest. Exchange adapters are tested with fake
  clients, so the suite passes without exchange extras and without network access.
- `strategies/` — runnable sample strategies; `examples/` — numbered usage scripts;
  `docs/` — user guides (getting started, configuration, API reference, live trading);
  `skills/vibetrading/` — packaged agent skill describing the framework.

## Conventions

- Ruff config lives in `pyproject.toml`: line length 120, target py310, isort with
  `vibetrading` as first-party.
- Conventional Commits: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`, `ci:`.
- New behaviour needs tests. CI fails under 55% coverage and the suite currently sits at
  ~55%, so untested code pushes the build over the line quickly.
- New template: module in `vibetrading/templates/` exposing `TEMPLATE`, `DEFAULTS` and
  `generate(**kwargs)`, registered in `templates/__init__.py`, tested in
  `tests/test_templates.py`; the generated code must pass `strategy.validate()`.
- New exchange adapter: `vibetrading/_exchanges/<name>.py` implementing
  `VibeSandboxBase` (`_core/sandbox_base.py`), registered in `_exchanges/__init__.py` and
  `SUPPORTED_EXCHANGES`, with tests.
- User-facing changes get an entry in `CHANGELOG.md` (Keep a Changelog format).

## Gotchas

- Sandbox functions are injected into a strategy's globals by `BacktestEngine` /
  `LiveRunner` when the code is executed, so a strategy file cannot be imported directly:
  `from vibetrading import get_futures_ohlcv` raises `ImportError` outside the engine. Run
  strategy files through `backtest.run()`, `live.start()` or the CLI.
- The version is declared twice — `pyproject.toml` and `vibetrading/__init__.py`
  (`__version__`). Bump both.
- Downloaded CSVs are cached in `vibetrading/dataset/` relative to the working directory
  and are gitignored.
- `ruff check` and `ruff format --check` currently fail on `main` (E402 in
  `tests/test_exchange_aster_and_dedup.py`, formatting in the two `test_exchange_*.py`
  files). Check whether a lint failure predates your change before chasing it.
- Live trading needs an exchange extra plus credentials in `.env.local` (gitignored). The
  secret scan is a gitleaks pre-commit hook plus a CI workflow; `pre-commit` is not in the
  `dev` extra, so install it separately before `pre-commit install`.
