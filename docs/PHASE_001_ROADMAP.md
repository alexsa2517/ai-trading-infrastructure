# Phase 001 Roadmap

## Mission

Establish a trustworthy foundation for Thailand and US equity research. Phase 001 ends with a validated data pipeline and documented broker/provider decisions—not live trading.

## Phase 0 — Repository and specification baseline

Deliverables:
- Master architecture.
- Logical database schema.
- Data engine specification.
- Broker API specification.
- AI engine specification.
- This roadmap.

Exit gate:
- Scope, safety boundary, data lineage, and evaluation principles reviewed.
- No legacy code copied or modified without explicit approval.

## Phase 1 — Provider and broker feasibility research

Status: IN PROGRESS. Preliminary public-document review is recorded in [Provider Research (2026-12-31)](PHASE_001_PROVIDER_RESEARCH_2026-12-31.md). No source or broker is approved; written confirmation and controlled sample tests remain outstanding.

Tasks:
- Compare Thai market-data options for SET/mai coverage.
- Compare US market-data options and historical depth.
- Verify timestamps, corporate actions, delisted coverage, fees, API limits, and data licenses.
- Investigate broker API eligibility for the user's account jurisdiction.
- Verify paper/sandbox access and its limitations.
- Produce decision records with links, date checked, cost, gaps, and test evidence.

Exit gate:
- At least one approved data source per intended market, or a clearly documented market limitation.
- Broker selection remains optional; no credentials required yet.

## Phase 2 — Data foundation

Tasks:
- Create Python project structure and configuration.
- Define canonical instrument, session, OHLCV, corporate-action, and data-catalog models.
- Implement raw immutable ingestion and curated Parquet output for one selected source/market.
- Add PostgreSQL metadata and dataset-version records.
- Add schema, duplicate, timestamp, session, range, and freshness tests.
- Produce a data-quality report.

Exit gate:
- Reproducible ingestion with source lineage and checksum.
- Data-quality failures block downstream use.
- Point-in-time availability checks pass.

## Phase 3 — Historical research baseline

Tasks:
- Create a benchmark and simple baseline strategy.
- Define universe and point-in-time eligibility.
- Define target/horizon and chronological split before training.
- Implement backtest accounting with commissions, fees, spread, and slippage.
- Test for look-ahead, survivorship, and data leakage.
- Record all experiments and failed trials.

Exit gate:
- Independent reproduction of results from versioned data/code/config.
- OOS results reported without tuning on the OOS period.
- No performance claim without costs and uncertainty.

## Phase 4 — Model evaluation

Tasks:
- Add XGBoost/LightGBM only after baseline validation.
- Compare models using identical data, labels, splits, and cost assumptions.
- Add walk-forward evaluation and sensitivity/stress analysis.
- Register model artifacts and evaluation reports.
- Evaluate LLMs only for bounded research tasks with source provenance.

Exit gate:
- Candidate meets pre-registered criteria across OOS and walk-forward periods.
- Results are stable enough to justify paper evaluation; otherwise FAIL/INVESTIGATE.

## Phase 5 — Paper trading infrastructure

Tasks:
- Implement broker-neutral paper interface or internal simulator.
- Add risk engine, idempotency, order reconciliation, kill switch, and audit.
- Verify broker paper behavior against documented assumptions.
- Run continuously with alerts and daily reconciliation.

Exit gate:
- Sustained paper operation for a pre-defined period and minimum activity/sample criteria.
- Risk limits, data health, and operational reliability all pass.
- Paper fills and costs are conservatively stress-tested.

## Phase 6 — Independent review

Produce a signed evidence pack:
- Data quality and licensing summary.
- Strategy/model specification.
- Backtest, OOS, walk-forward and paper reports.
- Cost and stress assumptions.
- Drawdown, exposure, capacity, and operational incidents.
- Known limitations and unresolved risks.
- Explicit PASS/FAIL decision.

A PASS only permits a separate discussion of whether a tiny live pilot is appropriate. It does not automatically enable live trading. Any live pilot requires a new risk review, legal/broker eligibility checks, and explicit human authorization.

## Global stop conditions

Stop and investigate if:
- Data lineage or point-in-time availability cannot be proven.
- Leakage or survivorship bias is detected.
- Results depend on a small number of trades or one narrow period.
- Net results disappear under realistic cost/slippage stress.
- Risk limits are breached or order state cannot be reconciled.
- Broker/data licensing or account eligibility is unclear.
- Audit records are incomplete.

## Project management rule

Every task must have an owner, acceptance criteria, evidence artifact, and status. Never mark a gate PASS because code runs; PASS requires documented evidence.
