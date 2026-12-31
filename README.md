# AI Trading Infrastructure

Multi-market AI research and paper-trading infrastructure for Thailand and US equities.

> **PROVE BEFORE TRADE.** No strategy or model may reach live execution without reproducible evidence, independent validation, risk approval, and an explicit human authorization.

## Scope

- Markets: Thailand (SET/mai) and United States (NYSE/Nasdaq-listed equities).
- Initial priority: reliable market data, data quality, historical research, broker abstraction, and paper trading.
- Architecture: modular data engine, model/strategy layer, risk engine, broker adapters, backtesting, paper trading, monitoring, and audit trail.
- No real-money trading in the initial phases.

## Non-negotiable research controls

1. No fabricated data, results, fills, or performance claims.
2. Prevent look-ahead, survivorship, and data leakage.
3. Preserve point-in-time availability of data and corporate actions.
4. Include commissions, exchange/regulatory fees, spread, slippage, borrow costs where applicable, and other relevant costs.
5. Separate training, validation, out-of-sample, walk-forward, and paper-trading periods.
6. Record every dataset version, code revision, model version, configuration, signal, order, fill, and risk decision.
7. A failed gate means **FAIL / INVESTIGATE**, not parameter tuning on the test set.
8. Paper trading only until all documented gates pass and a separate human approval is granted.

## Documentation

- [Master Architecture](docs/MASTER_ARCHITECTURE.md)
- [Database Schema](docs/DATABASE_SCHEMA.md)
- [Data Engine Specification](docs/DATA_ENGINE_SPEC.md)
- [Broker API Specification](docs/BROKER_API_SPEC.md)
- [AI Engine Specification](docs/AI_ENGINE_SPEC.md)
- [Phase 001 Roadmap](docs/PHASE_001_ROADMAP.md)
- [Phase 001 Provider Research (2026-12-31)](docs/PHASE_001_PROVIDER_RESEARCH_2026-12-31.md)

## Initial implementation policy

This repository is a clean project. Legacy repositories and their code are out of scope; do not copy, patch, or modify them without explicit approval.

No broker credentials belong in source control. Use environment variables or a managed secret store. Keep `.env` out of Git and commit only a sanitized `.env.example`.

## Status

**Phase 1 — Provider feasibility research in progress.** Preliminary public-document review recorded; no provider/broker approved and no live execution capability authorized.
