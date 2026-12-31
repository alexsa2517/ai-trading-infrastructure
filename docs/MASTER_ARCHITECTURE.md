# Master Architecture

## 1. Mission

Build an auditable, reproducible, multi-market research and paper-trading platform for Thai and US equities. The system must establish data integrity and measurable evidence before any trading capability is considered.

**Hard rule:** PROVE BEFORE TRADE. Model confidence, model consensus, or a profitable historical chart is not sufficient evidence for live deployment.

## 2. Scope and boundaries

### In scope
- Thailand: SET and mai instruments, subject to verified data and broker access.
- United States: eligible exchange-listed equities, subject to verified data and broker access.
- Historical and (where licensed/available) real-time market data.
- Corporate actions, instrument reference data, calendars, news and macroeconomic context.
- Research, backtesting, OOS evaluation, walk-forward testing, paper trading, monitoring and audit.

### Out of scope in the initial phases
- Live orders or real-money execution.
- Unverified scraping or redistribution of licensed market data.
- Claims of guaranteed returns or daily return targets.
- Automatic deployment of a model solely because several AI systems agree.

## 3. Logical architecture

```text
                  External Data Providers
        Market / Reference / Corporate Actions
              News / Macro / Calendars
                         |
                         v
+------------------------------------------------+
|                 DATA ENGINE                    |
| Ingestion -> Normalization -> Validation       |
| Point-in-time timestamps -> Quality reports    |
+------------------------------------------------+
                         |
                         v
+------------------------------------------------+
|             STORAGE & DATA CATALOG             |
| Raw immutable files | Curated Parquet          |
| PostgreSQL metadata | Dataset/version lineage  |
+------------------------------------------------+
                         |
                         v
+------------------------------------------------+
|               RESEARCH & AI ENGINE             |
| Baselines | XGBoost | LightGBM | PyTorch        |
| LLM research assistants | Model registry       |
| Feature pipeline | Ensemble / AI Router        |
+------------------------------------------------+
                         |
                         v
+------------------------------------------------+
|              STRATEGY & DECISION               |
| Signal generation | Portfolio construction    |
| Position sizing | Eligibility checks           |
+------------------------------------------------+
                         |
                         v
+------------------------------------------------+
|                  RISK ENGINE                   |
| Exposure / concentration / liquidity limits    |
| Drawdown / loss limits / kill switch           |
+------------------------------------------------+
                         |
             PAPER ORDER INTERFACE
                         |
                         v
+------------------------------------------------+
|          BROKER ADAPTERS (PAPER FIRST)         |
| Thailand adapter | US adapter | Simulator      |
+------------------------------------------------+
                         |
                         v
+------------------------------------------------+
|          MONITORING, AUDIT & EVIDENCE          |
| Orders / fills / costs / P&L / drift / alerts   |
| Gate reports / reproducible experiment records |
+------------------------------------------------+
```

## 4. Core services

1. **Data ingestion:** fetch data from approved providers; retain provider, retrieval time, event time, timezone, and license metadata.
2. **Normalization:** standardize symbols, exchange identifiers, currencies, units, timestamps, sessions, and corporate-action treatment.
3. **Validation:** detect missing bars, duplicates, impossible prices, stale feeds, out-of-order events, suspicious volume, and corporate-action discontinuities.
4. **Storage:** immutable raw data plus versioned curated datasets. Do not silently overwrite historical inputs.
5. **Research:** feature creation, baselines, statistical tests, model training, experiment tracking, and reproducible evaluation.
6. **Decision:** convert validated model outputs into explicit strategy signals; keep model prediction separate from order intent.
7. **Risk:** independently approve, resize, or reject every proposed paper order.
8. **Execution:** broker-specific adapters behind a common interface; paper environment only in initial phases.
9. **Monitoring:** operational health, data freshness, model drift, strategy performance, risk utilization, and audit events.

## 5. Data and time principles

- Store timestamps in UTC; retain original provider timestamp and source timezone/session metadata.
- Distinguish event time, publication time, provider availability time, ingestion time, and decision time.
- A feature may only use information demonstrably available at the simulated decision timestamp.
- Use point-in-time universe membership where possible to reduce survivorship bias.
- Model splits must be chronological for time-dependent tasks.
- Adjustments for splits/dividends must be explicit and consistent with the intended execution and return calculation.
- Never mix adjusted close with unadjusted OHLCV without a documented transformation.

## 6. AI Router principles

The router may delegate bounded tasks to statistical models and language models, but:
- LLM output is research/context, not an executable order.
- Every output must identify model/version, prompt or configuration version, input data references, timestamp, and structured result.
- Model agreement is not independent evidence if models share data, features, training labels, or assumptions.
- Missing, stale, contradictory, or unparseable outputs must fail closed.
- The router cannot bypass the risk engine or paper-only execution boundary.

## 7. Risk and safety controls

- Default deny: an order is rejected unless all required checks pass.
- Enforce symbol eligibility, market session, buying power, position limits, concentration limits, liquidity constraints, and configured loss/drawdown limits.
- Add duplicate-order protection and idempotency keys.
- Include a global kill switch and per-strategy disable switch.
- Fail closed on stale data, missing risk configuration, broker uncertainty, or audit-write failure.
- Risk controls must be independent of model predictions.

## 8. Suggested technology choices

Initial pragmatic stack (subject to Phase 001 validation):
- Python for services and research.
- FastAPI for internal APIs.
- PostgreSQL for metadata, experiments, orders, and audit records.
- Parquet for versioned analytical datasets.
- Pandas/NumPy and scikit-learn; XGBoost/LightGBM after baselines.
- PyTorch only when a validated use case justifies it.
- Docker for repeatable environments.
- GitHub Actions for tests and quality checks.

Do not introduce a distributed system, message broker, or complex cloud infrastructure before measured need.

## 9. Security and governance

- Secrets only through environment variables or a secrets manager.
- Least-privilege provider and broker credentials.
- Separate paper and live credentials and configuration; live credentials are not part of initial phases.
- Redact secrets and personal data from logs.
- Record configuration changes and approvals.
- Review provider terms, exchange licensing, local regulations, tax and broker eligibility before using data or services commercially.

## 10. Definition of done for the initial architecture

- Specifications are reviewed and internally consistent.
- Data lineage and point-in-time rules are testable.
- Broker capabilities and paper access are verified rather than assumed.
- No code path can send a live order.
- All research results can be reproduced from versioned data, code, and configuration.
