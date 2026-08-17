# AlgoRoyale — Algorithmic Trading Platform

> **Repository Status:** This is a production implementation. See [AlgoRoyale Project](https://github.com/ashoukry/AlgoRoyale) for the complete codebase.

---

## Overview

AlgoRoyale is a production-grade algorithmic trading platform that automates the full lifecycle from strategy development to live execution. The system enforces execution fidelity between backtest and live trading through a shared technical indicator pipeline, multi-constraint portfolio risk management, and a 3-process architecture that isolates research, trading, and shared infrastructure.

**Key Capabilities:**
- Backtesting with perfect feature parity to live trading
- Walk-forward optimization with cross-validated parameter tuning
- Real-time signal generation and automated trade execution
- Multi-constraint portfolio risk management
- Extended-hours trading (pre-market, regular, post-market)
- Comprehensive position monitoring and anomaly detection
- Dashboard with real-time WebSocket streaming

Built with **Python 3.11+** (FastAPI backend), **Next.js 15** (React dashboard), **PostgreSQL** (persistence), and **Alpaca APIs** (brokerage integration).

---

## Architecture

The system comprises three independent processes that share common infrastructure:

### Process Architecture

```
Frontend (Next.js/React)
         ↓
    ┌─────────────────────────────────────────────┐
    │      FastAPI Backend (3 Processes)          │
    ├──────────────────┬──────────────────────────┤
    │  Runtime (8000)  │  Research (8001)         │
    │  • Autotrade API │  • Backtest API          │
    │  • Live Signals  │  • Optimization          │
    │  • Sessions      │  • Simulation            │
    │  • Account/Ops   │  • Analysis              │
    ├──────────────────┴──────────────────────────┤
    │     Shared Infrastructure                   │
    │  • Feature Registry (55+ indicators)        │
    │  • Portfolio Strategy Orchestrator          │
    │  • Portfolio Risk Manager                   │
    │  • Database Access (Repositories)           │
    └─────────────────────────────────────────────┘
                      ↓
          External: Alpaca, PostgreSQL, Firebase
```

### Component Layers

| Layer | Responsibility | Key Components |
|-------|---------------|----------------|
| **Presentation** | Dashboard UI, portfolio visualization, operator controls | Next.js 15, React 19, Lightweight Charts, Firebase Auth, WebSocket streaming |
| **API** | REST endpoints, multi-environment routing, session lifecycle, trade execution | FastAPI (runtime: 8000, research: 8001), 40+ route modules, session-based design |
| **Domain** | Trading algorithms, signal generation, risk constraints, portfolio orchestration | MomentumStrategy, PredictiveTrustMomentumPortfolio, PortfolioRiskManager, AnomalyDetector |
| **Data Pipeline** | Feature computation, market data ingestion, persistence, broker integration | BatchEngine / StreamEngine (55+ indicators), Alpaca APIs, PostgreSQL/SQLAlchemy, S3 |

---

## Data Flow

### Research Path (Backtesting)
```
Historical Bars (Alpaca/Parquet)
         ↓
   [BatchEngine] — compute 55+ features with warmup
         ↓
[Portfolio Strategy] — generate signals per bar
         ↓
[PortfolioRiskManager] — validate orders against constraints
         ↓
[Backtest Engine] — track positions, settlement, P&L
         ↓
   Performance Report (metrics, trades, statistics)
```

### Live Execution Path
```
[WebSocket Stream] — real-time bars from Alpaca SIP
         ↓
[StreamEngine] — incremental feature computation
         ↓
[Portfolio Strategy] — generate signals
         ↓
[PortfolioRiskManager] — validate orders
         ↓
[AutoTrader] — execute via Alpaca REST API
         ↓
[PositionMonitor] — track fills, monitor equity
```

---

## Key Modules

### `backend_runtime/`
**Production trading execution.** Contains the live signal loop (`live/`), autotrade session management (`autotrade.py`), and REST endpoints for account, portfolio, signals, and operations. Runs on port 8000.

**Key classes:**
- `AutoTrader` — end-to-end trade automation with safety modes (VIEW_ONLY, PAPER, LIVE)
- `LiveSignalLoop` — market-hours orchestrator with extended-hours support
- Session lifecycle routers (start/stop/list/pause)

### `backend_research/`
**Backtesting and optimization.** Simulation harness, walk-forward optimization, strategy analysis, and reporting. Runs on port 8001.

**Key classes:**
- `BacktestEngine` — full pipeline backtester with position state machine
- `WalkForwardOptimizer` — cross-validated parameter tuning
- `ReplayHarness` — deterministic replay of market conditions

### `backend_shared/`
**Shared infrastructure.** Feature registry, strategy framework, portfolio orchestration, risk management, and database access.

**Key classes:**
- `MomentumStrategy` — baseline momentum signal generator
- `PredictiveTrustMomentumPortfolio` — portfolio-level orchestrator with trust scoring and regime gating
- `PortfolioRiskManager` — constraint chain evaluation (position limits, sector exposure, daily loss, PDT, circuit breaker)

### `features/`
**Technical indicator pipeline.** 55+ registered indicators computed identically in batch (backtest) and stream (live) modes.

**Key classes:**
- `BatchEngine` — vectorized feature computation over historical bars
- `StreamEngine` — incremental feature computation from streaming updates
- `FeatureRegistry` — centralized indicator catalog with metadata

### `strategy/`
**Strategy selection and decisioning.** Portfolio-level coordination of entry/exit decisions with trust scoring, regime gating, and state awareness.

**Key classes:**
- `MomentumStrategy` — baseline momentum evaluator
- `PredictiveTrustMomentumPortfolio` — portfolio orchestrator combining trust, regime, and state gates

### `portfolio/`
**Risk and position management.** Constraint evaluation, position sizing, portfolio metrics.

**Key classes:**
- `PortfolioRiskManager` — multi-constraint validation pipeline
- Constraint implementations: `MaxPositionConstraint`, `SectorExposureConstraint`, `DailyLossCircuit`, `PDTConstraint`, `CircuitBreakerConstraint`

### `live/`
**Live trading loop orchestration.** Market hours awareness, streaming data subscription, per-bar signal evaluation, and trade execution.

**Key classes:**
- `MarketHoursGuard` — pre/regular/post-market scheduling
- `AutoTrader` — execution with mode support and safety controls
- `PositionMonitor` — real-time position and equity tracking

### `hardening/`
**Production monitoring and degradation detection.** Anomaly detection, decision logging, performance tracking, alert dispatching.

**Key classes:**
- `AnomalyDetector` — detects signal/P&L anomalies via baseline comparison
- `DecisionLogger` — structured logging of all trading decisions with context
- `PerformanceTracker` — latency and throughput monitoring
- `AlertDispatcher` — sends alerts via multiple channels

### `clients/`
**External API integrations.** Alpaca trading and market data clients, SIP feed adapters, sentiment analysis clients.

**Key classes:**
- `AlpacaClientFactory` — configurable Alpaca client builder
- Feed adapters for bar ingestion and quote data

### `db/`
**Data persistence layer.** SQLAlchemy ORM models, typed repository interfaces, Alembic migrations.

**Models:** User, StrategyRecord, StrategyEvaluationRecord, SessionRecord, SignalLog, TradeRecord, JobRecord

**Repositories:**
- `StrategyRepository` — strategy configuration and evaluation storage
- `UnifiedSessionRepository` — multi-environment session tracking
- `SignalLogRepository` — audit trail for all signals
- `TradeRepository` — trade history and settlement tracking

---

## Production Features

### Session-Based Trading
- Atomic trading sessions with unique IDs and comprehensive state tracking
- Multi-environment support (dev, paper, live) running simultaneously
- Status lifecycle: PENDING → RUNNING → COMPLETED/FAILED
- Orphaned process detection and recovery
- Complete signal and trade audit trail

### Extended-Hours Trading
- Pre-market (4:00 AM - 9:30 AM ET)
- Regular hours (9:30 AM - 4:00 PM ET)
- Post-market (4:00 PM - 8:00 PM ET)
- Configurable market hours windows per symbol

### Risk Management Constraints
- **Position Sizing**: Limit position size as % of portfolio
- **Sector Exposure**: Cap sector allocation
- **Daily Loss Circuit**: Halt new entries after max daily loss
- **PDT Compliance**: Pattern Day Trader rule enforcement
- **Buying Power**: Margin and cash availability checks
- **Circuit Breaker**: Emergency halt on catastrophic loss

### Monitoring & Hardening
- Real-time anomaly detection on signal patterns and P&L
- Decision logging with full context (symbol, signal, constraints, outcome)
- Performance tracking (latency, throughput, error rates)
- Alert dispatching (email, webhook, dashboard)
- Stream watchdog (automatic restart on data stall)
- Graceful degradation when external services fail

---

## Code Examples

### Portfolio Strategy Step

```python
class PredictiveTrustMomentumPortfolio:
    """Portfolio orchestrator combining momentum, trust, and regime gates."""
    
    def step(
        self,
        bar_ts: pd.Timestamp,
        features_by_symbol: dict[str, pd.Series],
        runtime_context: PortfolioRuntimeContext,
    ) -> list[PortfolioDecision]:
        """Generate portfolio-level trading decisions.
        
        Returns list of decisions (BUY, SELL, HOLD) with reasoning
        that are identical between backtest and live trading.
        """
        # Score and rank potential entries based on momentum
        candidates = self._score_and_rank_entries(
            features_by_symbol, 
            runtime_context
        )
        
        # Apply state gates (entry lock-out, position management)
        # and risk gates (portfolio context, constraints)
        decisions = self._apply_state_and_risk_gates(
            bar_ts,
            candidates,
            runtime_context
        )
        
        return decisions
```

**Why this design:** Decisioning remains portfolio-aware and stateful, so entry/exit behavior, trust scoring, and risk gates are evaluated consistently in both replay and live modes.

### Feature Parity Contract

```python
class BatchEngine:
    """Historical backtesting feature computation."""
    
    def compute(self, bars: pd.DataFrame) -> dict[str, pd.Series]:
        """Compute all 55+ indicators for a bar history.
        
        Output is guaranteed identical to StreamEngine for the same data
        (modulo rounding), enabling backtest-live fidelity.
        """
        result = {}
        for indicator_name, func in self.registry.items():
            # Explicit warmup buffering for each indicator
            result[indicator_name] = func(bars)
        return result


class StreamEngine:
    """Real-time trading feature computation."""
    
    def update(self, bar: Bar) -> dict[str, float]:
        """Incremental update for new bar.
        
        Maintains internal state to produce outputs identical to
        BatchEngine when called sequentially on the same bars.
        """
        # State-based incremental computation
        return {
            name: self._update_indicator(name, bar)
            for name in self.registry
        }
```

**Contract:** For the same input bars in the same order, `BatchEngine.compute()` and sequential `StreamEngine.update()` calls produce identical feature values within floating-point rounding tolerance.

### Risk Constraint Chain

```python
class PortfolioRiskManager:
    """Validate orders through a chain of constraints."""
    
    def validate_order(
        self,
        order: Order,
        portfolio_state: PortfolioState,
    ) -> ValidationResult:
        """Apply constraint chain in order.
        
        Returns ValidationResult with rejection reason if any constraint fails.
        Approved orders are safe to send to broker.
        """
        for constraint in self.constraints:
            result = constraint.check(order, portfolio_state)
            if not result.approved:
                # Log decision with constraint name and reason
                self.decision_logger.log(
                    symbol=order.symbol,
                    action="REJECTED",
                    constraint=constraint.__class__.__name__,
                    reason=result.reason
                )
                return result
        
        return ValidationResult(approved=True)
```

**Pattern:** Chain-of-responsibility ensures each constraint can be tested independently and reordered without affecting others.

---

## Architecture Decisions

| Decision | Rationale | Tradeoff |
|----------|-----------|----------|
| **3-Process Backend** | Isolate research from live trading, allow independent scaling | Infrastructure complexity, process lifecycle management |
| **Feature Registry** | Single source of truth for all indicators prevents divergence | Framework overhead, indicator dependencies |
| **Portfolio Orchestrator** | Keep strategy logic portfolio-aware for entry/exit fidelity | Richer state management, requires careful validation |
| **Session-Based Trading** | Atomic reproducibility and audit trail for regulatory compliance | Additional DB layer, session lifecycle overhead |
| **Constraint Chain** | Modular risk validation, each constraint independently testable | Evaluation order matters, constraint dependencies not explicit |
| **Shared Feature Pipeline** | Identical batch/stream computation prevents live trading regression | StreamEngine state complexity, warmup management |
| **Multi-Environment Single DB** | Cost efficiency, unified operational model | Schema migration complexity, environment isolation weaker |

---

## Deployment

### Local Development
```powershell
# Copy config templates
Copy-Item config/.env.shared.example config/.env.shared
Copy-Item config/.env.dev.example config/.env.dev

# Initialize PostgreSQL and database
python -m algo_royale.cli.init_db --env dev_integration

# Start backend (opens ports 8000, 8001)
python -m algo_royale.cli.backend

# Start dashboard (in separate terminal)
dashboard_start
```

### Production (AWS)
- Backend runs on EC2 with auto-restart via systemd
- PostgreSQL on AWS RDS
- S3 for strategy artifacts and historical cache
- EventBridge for scheduled session launches
- CloudWatch for monitoring and alerts

See [DEPLOYMENT.md](../docs/DEPLOYMENT.md) for detailed deployment guide.

---

## Performance Characteristics

| Metric | Target | Notes |
|--------|--------|-------|
| **Feature Computation** | < 50ms/bar (stream) | 55+ indicators per symbol |
| **Signal Generation** | < 200ms | Portfolio-level orchestrator |
| **Order Validation** | < 100ms | Constraint chain evaluation |
| **WebSocket Latency** | < 100ms | Dashboard real-time updates |
| **Backtest Speed** | 50K-100K bars/sec | Vectorized via VectorBT |
| **Memory (Runtime)** | < 1GB | With 50-symbol portfolio |
| **Database Queries** | < 50ms p95 | Indexed session/signal lookups |

---

## Further Reading

- [Architecture Deep Dive](CODEBASE_ARCHITECTURE_REPORT.md) — Complete module structure, recent changes, patterns
- [Module Boundaries](docs/ARCHITECTURE.md) — Layer enforcement, allowed seams, dependency rules
- [Feature Registry](docs/strategy/) — Indicator specifications, warmup requirements
- [Operations Guide](docs/operations/) — Runtime procedures, troubleshooting
- [API Reference](docs/API_CONTRACT.md) — REST endpoint contracts

---

## License & Attribution

AlgoRoyale is maintained by the author as a production trading system. The codebase demonstrates modern Python architecture, domain-driven design, and production hardening patterns.

**Tech Stack:**
- Backend: Python 3.11+, FastAPI, SQLAlchemy, Pydantic
- Frontend: Next.js 15, React 19, TypeScript
- Database: PostgreSQL 14+
- Infrastructure: AWS (EC2, RDS, S3, EventBridge)
- Integrations: Alpaca APIs, Firebase Auth, SIP feeds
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

        if order.notional > state.max_position_size:
            violations.append(Violation("position_size", order.notional, state.max_position_size))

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
