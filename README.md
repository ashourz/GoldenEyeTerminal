# GoldenEye Terminal — Showcase

> **Note:** This repository is a sanitized architectural showcase. Full implementation is private.

---

## Overview

A production-grade algorithmic trading platform that automates the full research-to-live pipeline: walk-forward parameter optimization, regime-aware signal generation, risk-constrained order execution, and real-time position monitoring. Built with Python/FastAPI (backend) and Next.js/React (dashboard), backed by PostgreSQL, S3, and Alpaca brokerage APIs. The system enforces execution fidelity across backtest, optimization, and live trading modes through a shared feature pipeline, session-aware history qualification, and multi-constraint portfolio risk management.

---

## Architecture

![Architecture Diagram](diagrams/golden_eye_terminal_architecture.drawio.svg)

### Layers

| Layer | Responsibility | Key Components |
|-------|---------------|----------------|
| Presentation | Dashboard UI, portfolio visualization, operator controls | Next.js 15, React 19, Lightweight Charts, Firebase Auth |
| API | REST endpoints, auth gating, rate limiting, job coordination | FastAPI, Uvicorn, 30+ route modules |
| Domain | Optimization, backtesting, signal generation, risk management, hardening | WalkForwardOptimizer, CompositeStrategy, PortfolioRiskManager, AnomalyDetector |
| Data | Persistence, caching, external API integration | PostgreSQL/SQLAlchemy, S3, Alpaca APIs, Parquet cache |

### Data Flow

![Data Flow](diagrams/golden_eye_terminal_dataflow.drawio.svg)

### Symbol Lifecycle

![Symbol Lifecycle](diagrams/golden_eye_terminal_statemachine.drawio.svg)

Symbols progress through a managed lifecycle: Staging → Qualified → Active Runtime, with transitions governed by history qualification, repair classification, and sector coverage gates.

### Live Trading Runtime

![Live Trading Flow](diagrams/golden_eye_terminal_livetrading.drawio.svg)

The live trading loop runs as a managed subprocess: market hours guard → warmup preflight → streaming data → feature computation → regime + strategy → risk validation → broker execution → monitoring (continuous signal loop).

---

## Key Modules

### `optimizer/walk_forward.py`

**Purpose:** Cross-validated parameter optimization using rolling walk-forward windows with Nevergrad evolutionary search and VectorBT-backed backtest scoring.

**Interface:**

```python
class WalkForwardOptimizer:
    """Walk-forward optimization with rolling train/validation windows.

    Splits historical data into overlapping windows, runs Nevergrad
    hyperparameter search on each training set, validates on held-out
    data, and promotes parameters that generalize across all windows.
    """

    def optimize(
        self,
        symbol: str,
        history: pd.DataFrame,
        *,
        n_windows: int = 5,
        budget: int = 200,
    ) -> OptimizationResult:
        ...
```

### `strategy/composite.py`

**Purpose:** Regime-gated composite strategy that delegates signal generation to specialized handlers (TrendFollow, MeanReversion, MomentumBreakout) based on runtime regime classification.

**Interface:**

```python
class CompositeStrategy:
    """Regime-aware signal generator.

    Classifies the current market regime then delegates to the
    appropriate regime-specific strategy handler. Each handler
    produces independent signals that are combined via the
    composite's weighting policy.
    """

    def generate_signal(
        self,
        features: FeatureSet,
        regime: RegimeClassification,
    ) -> Signal:
        ...
```

### `features/batch_engine.py` + `features/stream_engine.py`

**Purpose:** Shared feature pipeline that computes 55+ technical indicators identically across historical (batch) and real-time (stream) modes, ensuring backtest-live feature parity.

**Interface:**

```python
class BatchEngine:
    """Historical feature computation over DataFrame windows.

    Computes all registered indicators with explicit warmup buffering.
    Output is identical to StreamEngine for the same input data.
    """

    def compute(self, bars: pd.DataFrame) -> FeatureSet:
        ...


class StreamEngine:
    """Real-time feature computation from streaming bar updates.

    Maintains internal state to produce the same output as BatchEngine
    for equivalent data, enabling backtest-live feature parity.
    """

    def update(self, bar: Bar) -> FeatureSet:
        ...
```

### `portfolio/risk_manager.py`

**Purpose:** Multi-constraint portfolio risk enforcement applied at order validation time — checks position size, cash reserve, margin, sector exposure, daily loss limits, and PDT rules before any order reaches the broker.

**Interface:**

```python
class PortfolioRiskManager:
    """Enforce portfolio constraints before order execution.

    Validates proposed orders against configurable limits.
    Returns structured rejection reasons when constraints fail.
    """

    def validate_order(
        self,
        order: ProposedOrder,
        portfolio_state: PortfolioState,
    ) -> ValidationResult:
        ...
```

### `hardening/anomaly_detector.py`

**Purpose:** Runtime anomaly detection that monitors signal patterns and P&L trajectories for degradation, triggering alerts when behavior departs from expected baselines.

**Interface:**

```python
class AnomalyDetector:
    """Detect runtime signal and P&L anomalies.

    Compares live metrics against sector/industry confidence baselines
    and historical performance envelopes. Flags degradation for
    operator review via AlertDispatcher.
    """

    def evaluate(
        self,
        symbol: str,
        metrics: RuntimeMetrics,
    ) -> AnomalyReport:
        ...
```

---

## Engineering Decisions

| Decision | Choice | Rationale | Tradeoff |
|----------|--------|-----------|----------|
| Strategy architecture | Regime-aware composite with delegation | Markets exhibit different statistical properties across regimes; specialization outperforms one-size-fits-all | Parameter space grows with regime count; managed by joint walk-forward optimization |
| Optimization method | Walk-forward with Nevergrad search | Fixed train/test splits overfit; rolling windows enforce generalization across time periods | Computationally expensive; mitigated by VectorBT vectorized scoring |
| Feature parity | Shared registry with Batch/Stream engines | Feature divergence between research and production is the primary source of live trading regression | Stream engine inherits warmup complexity; managed by explicit warmup buffer |
| Data qualification | 98,280-bar session-aware continuity gate | Insufficient history produces unreliable backtests misread as poor strategy quality | Aggressive threshold blocks some tradeable symbols; remediation workflow enables repair |
| Dependency management | DI containers (dependency_injector) | 520 files with zero import cycles requires explicit wiring; enables test suite with injectable mocks | Verbose container configuration; accepted for testability and correctness |
| Cache lineage | Hybrid provenance tracking per range | Mixed IEX/SIP feeds produce non-reproducible results without explicit feed tracking | Metadata overhead; accepted because silent feed mixing caused real qualification failures |

---

## Example Code

### Regime-Gated Signal Dispatch

```python
class CompositeStrategy:
    def generate_signal(self, features: FeatureSet, regime: RegimeClassification) -> Signal:
        handler = self._handlers.get(regime.label)
        if handler is None:
            return Signal.neutral(reason="no handler for regime")

        raw_signal = handler.generate(features)
        weighted = raw_signal.apply_weight(self._weights[regime.label])
        return weighted
```

**Why this matters:** Signal generation is regime-conditional — the same feature set produces different signals depending on market conditions. This prevents a trend-following strategy from generating signals during mean-reverting markets.

### Session-Aware History Qualification

```python
def check_qualification(symbol: str, bars: pd.DataFrame) -> QualificationResult:
    regular_bars = bars[bars["session"] == "regular"]
    bar_count = len(regular_bars)

    if bar_count < REQUIRED_BARS:
        return QualificationResult(
            qualified=False,
            bar_count=bar_count,
            required=REQUIRED_BARS,
            gap=REQUIRED_BARS - bar_count,
            classification="blocked-replacement-preferred"
            if bar_count < REQUIRED_BARS * 0.5
            else "operator-deferred-long-repair",
        )
    return QualificationResult(qualified=True, bar_count=bar_count)
```

**Why this matters:** Data quality is a first-class gate, not an afterthought. Symbols that don't meet the continuity contract are blocked before optimization begins, preventing unreliable backtest results from being misread as poor strategy quality.

### Multi-Constraint Risk Validation

```python
class PortfolioRiskManager:
    def validate_order(self, order: ProposedOrder, state: PortfolioState) -> ValidationResult:
        violations = []

        if order.notional > state.max_position_notional:
            violations.append(Violation("position_size", order.notional, state.max_position_notional))

        if state.daily_loss_pct >= state.daily_loss_limit_pct:
            violations.append(Violation("daily_loss_limit", state.daily_loss_pct, state.daily_loss_limit_pct))

        if state.sector_exposure(order.sector) + order.notional > state.max_sector_notional:
            violations.append(Violation("sector_exposure", order.sector))

        return ValidationResult(approved=len(violations) == 0, violations=violations)
```

**Why this matters:** Risk constraints are enforced at the order validation boundary — before any order reaches the broker. Multiple constraints are checked simultaneously and violations are structured, not just logged.

---

## Project Structure

```
golden-eye-terminal/
├── src/algo_royale/
│   ├── backend/
│   │   └── routers/           ← 30+ FastAPI route modules
│   ├── optimizer/             ← Walk-forward, Nevergrad, VectorBT
│   ├── strategy/              ← Composite strategy, regime handlers
│   ├── features/              ← Batch + Stream engines, feature registry
│   ├── backtest/              ← Simulation engine, position state, settlement
│   ├── trading/               ← Live execution pipeline, broker adapter
│   ├── portfolio/             ← Risk manager, position constraints
│   ├── live/                  ← Auto-trader, signal loop, market hours
│   ├── hardening/             ← Anomaly detection, alerts, decision logging
│   ├── services/              ← MarketData, Trades, enrichment
│   ├── pools/                 ← Symbol lifecycle, watchlist bridge
│   ├── remediation/           ← Blocked runtime audit/repair workflow
│   ├── reporting/             ← History contract, provenance, telemetry
│   ├── clients/               ← Alpaca trading/data clients
│   ├── db/                    ← SQLAlchemy models, repositories
│   ├── config/                ← Environment configs, secrets, policies
│   ├── di/                    ← Dependency injection containers
│   ├── utils/                 ← Time primitives, JSON, process mgmt
│   └── cli/                   ← CLI entry points
├── website/dashboard-web/     ← Next.js 15 + React 19 dashboard
├── tests/                     ← pytest + Jest + Playwright
├── alembic/                   ← Database migrations
└── config/                    ← Runtime config files, watchlists
```

---

## Screenshots

Replace the commented image paths below when sanitized screenshots are available for the public showcase.

### Dashboard Overview

<!-- ![Dashboard Overview](./screenshots/dashboard-overview.png) -->

High-level operator dashboard with portfolio state, positions, and live session visibility.

### Optimization Workflow

<!-- ![Optimization Workflow](./screenshots/optimization-workflow.png) -->

Optimization submission and results flow, including qualification status and promotion controls.

### Live Runtime Monitor

<!-- ![Live Runtime Monitor](./screenshots/live-runtime-monitor.png) -->

Sanitized live trading monitor view showing streaming decisions, positions, and monitoring signals.

### Remediation Workflow

<!-- ![Remediation Workflow](./screenshots/remediation-workflow.png) -->

Audit and remediation workflow for blocked symbols, repairs, and replacement readiness.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language (Backend) | Python 3.11–3.13 |
| Language (Frontend) | TypeScript 5.7.3 |
| Web Framework | FastAPI 0.115.12 |
| Frontend | Next.js 15.2.0, React 19 |
| Database | PostgreSQL, SQLAlchemy 2.0, Alembic |
| Broker API | Alpaca 0.43.2 |
| Optimization | Nevergrad, VectorBT, SciPy |
| Charting | Lightweight Charts 5.1.0 |
| Auth | Firebase Admin SDK |
| Cloud | AWS S3 (boto3) |
| DI | dependency_injector |
| Testing | pytest, Jest, Playwright |

---

## Code Availability

This repository contains a sanitized subset of the system, focusing on architecture, modular design, and engineering decisions. Core trading logic, proprietary strategies, and production configuration are maintained in a private repository.
