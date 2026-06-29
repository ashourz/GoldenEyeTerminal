# GoldenEye Terminal — Showcase

> **Note:** This repository is a sanitized architectural showcase. Full implementation is private.

---

## Overview

A production-grade algorithmic trading platform that automates the full validation-to-live pipeline: session-aware backtesting, regime/context-aware signal generation, risk-constrained order execution, and real-time position monitoring. Built with Python/FastAPI (backend) and Next.js/React (dashboard), backed by PostgreSQL, S3, and Alpaca brokerage APIs. The system enforces execution fidelity across backtest and live trading modes through a shared feature pipeline, runtime input validation, and multi-constraint portfolio risk management.

---

## Architecture

![Architecture Diagram](diagrams/golden_eye_terminal_architecture.drawio.svg)

### Layers

| Layer | Responsibility | Key Components |
|-------|---------------|----------------|
| Presentation | Dashboard UI, portfolio visualization, operator controls | Next.js 15, React 19, Lightweight Charts, Firebase Auth |
| API | REST endpoints, auth gating, rate limiting, job coordination | FastAPI, Uvicorn, 30+ route modules |
| Domain | Backtesting, signal generation, risk management, hardening | MomentumStrategy, PredictiveTrustMomentumPortfolio, PortfolioRiskManager, AnomalyDetector |
| Data | Persistence, caching, external API integration | PostgreSQL/SQLAlchemy, S3, Alpaca APIs, Parquet cache |

### Data Flow

![Data Flow](diagrams/golden_eye_terminal_dataflow.drawio.svg)

### Runtime Readiness States

![Runtime Readiness States](diagrams/golden_eye_terminal_statemachine.drawio.svg)

The runtime state map shows session preflight, readiness activation, live execution, and controlled pause/restart handling under operator supervision.

### Live Trading Runtime

![Live Trading Flow](diagrams/golden_eye_terminal_livetrading.drawio.svg)

The live trading loop runs as a managed subprocess: market hours guard → warmup preflight → streaming data → feature computation → regime + strategy → risk validation → broker execution → monitoring (continuous signal loop).

---

## Current Runtime Operations

- **Env-targeted migrations:** use `poetry run migrate_db --env <dev_integration|prod_paper|prod_live>` before runtime start/restart when schema changes are introduced.
- **Current-session signals path:** dashboard signals now read through the current-session API path so live-session resolution stays aligned with active runtime state.
- **Live stream self-healing:** stream watchdog now restarts when bars stall even if websocket transport heartbeats continue.
- **Dashboard shutdown reliability:** `dashboard_shutdown` / `shutdown_all` now identify Next.js processes by command line and working directory.

---

## Key Modules

### `strategy/momentum.py`

**Purpose:** Baseline momentum strategy used by active strategy-library resolution paths.

**Interface:**

```python
class MomentumStrategy:
    """Baseline momentum evaluator used in active runtime paths."""

    def evaluate(self, row: Mapping[Any, Any], **_: Any) -> StrategySignal:
        ...
```

### `strategy/portfolio/predictive_trust_momentum.py`

**Purpose:** Portfolio-level strategy orchestrator that combines trust scoring, regime/context gates, and state-aware entry/exit decisions under a single runtime decision model.

**Interface:**

```python
class PredictiveTrustMomentumPortfolio:
    """Portfolio strategy orchestrator for live/backtest parity."""

    def step(
        self,
        bar_ts: pd.Timestamp,
        features_by_symbol: dict[str, pd.Series],
        runtime_context: PortfolioRuntimeContext,
    ) -> list[PortfolioDecision]:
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
| Strategy architecture | Portfolio orchestrator with stateful trust/risk decisioning | Keeps live and backtest behavior aligned under one runtime contract | Richer config/state management; mitigated by strict validation and telemetry |
| Optimization method | Walk-forward with Nevergrad search | Fixed train/test splits overfit; rolling windows enforce generalization across time periods | Computationally expensive; mitigated by VectorBT vectorized scoring |
| Feature parity | Shared registry with Batch/Stream engines | Feature divergence between research and production is the primary source of live trading regression | Stream engine inherits warmup complexity; managed by explicit warmup buffer |
| Session input validation | Session-scoped schema/contract checks before execution | Invalid or mismatched inputs should fail early before they can distort validation or live behavior | Tight validation can reject marginal inputs; accepted for runtime correctness |
| Dependency management | DI containers (dependency_injector) | 520 files with zero import cycles requires explicit wiring; enables test suite with injectable mocks | Verbose container configuration; accepted for testability and correctness |
| Cache lineage | Hybrid provenance tracking per range | Mixed IEX/SIP feeds produce non-reproducible results without explicit feed tracking | Metadata overhead; accepted because silent feed mixing caused real qualification failures |

---

## Example Code

### Portfolio Strategy Decision Step

```python
class PredictiveTrustMomentumPortfolio:
    def step(
        self,
        bar_ts: pd.Timestamp,
        features_by_symbol: dict[str, pd.Series],
        runtime_context: PortfolioRuntimeContext,
    ) -> list[PortfolioDecision]:
        decisions = self._score_and_rank_entries(features_by_symbol, runtime_context)
        return self._apply_state_and_risk_gates(bar_ts, decisions, runtime_context)
```

**Why this matters:** Decisioning remains portfolio-aware and stateful, so entry/exit behavior, trust scoring, and risk gates are evaluated consistently in both replay and live modes.

### Session Input Validation

```python
def validate_runtime_inputs(session_id: str, payload: dict) -> ValidationResult:
    if not session_id:
        return ValidationResult(valid=False, reason="missing_session")
    if payload.get("env") not in {"dev", "paper", "live"}:
        return ValidationResult(valid=False, reason="invalid_environment")
    return ValidationResult(valid=True, reason="ok")
```

**Why this matters:** Runtime validation should fail early and explicitly. Invalid session scope or payload contracts are rejected before backtest/autotrade execution begins.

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
│   ├── strategy/momentum.py   ← Baseline momentum strategy for active runtime paths
│   ├── strategy/              ← Portfolio strategy implementations and shared contracts
│   ├── features/              ← Batch + Stream engines, feature registry
│   ├── backtest/              ← Simulation engine, position state, settlement
│   ├── trading/               ← Live execution pipeline, broker adapter
│   ├── portfolio/             ← Risk manager, position constraints
│   ├── live/                  ← Auto-trader, signal loop, market hours
│   ├── hardening/             ← Anomaly detection, alerts, decision logging
│   ├── services/              ← MarketData, Trades, enrichment
│   ├── pools/                 ← Runtime symbol registries and watchlist integration
│   ├── remediation/           ← Runtime incident review and operator tooling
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

### Session Readiness Workflow

<!-- ![Session Readiness Workflow](./screenshots/session-readiness-workflow.png) -->

Session-readiness evaluation flow, including input validation status and runtime decision context.

### Live Runtime Monitor

<!-- ![Live Runtime Monitor](./screenshots/live-runtime-monitor.png) -->

Sanitized live trading monitor view showing streaming decisions, positions, and monitoring signals.

### Runtime Recovery Workflow

<!-- ![Runtime Recovery Workflow](./screenshots/runtime-recovery-workflow.png) -->

Runtime pause/restart workflow with operator audit visibility and recovery status.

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
