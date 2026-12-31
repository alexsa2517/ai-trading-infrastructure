# Data Engine Specification

## 1. Objective

Provide reliable, traceable, point-in-time data for Thailand and US equity research and paper trading. Data quality is a release gate: downstream research must not silently proceed on invalid or stale inputs.

## 2. Data domains

### Market data
- Daily and intraday OHLCV.
- Quotes and trades where licensed and required.
- Bid/ask spread and market depth only where available and justified.
- Trading status, halts, auctions, and session boundaries.

### Reference and corporate-action data
- Instrument identifiers, exchange, currency, lot/tick rules, listing status.
- Splits, dividends, symbol changes, mergers, delistings, and other relevant events.
- Exchange calendars and trading sessions.

### Context data
- News: publication time, provider availability time, ingestion time, source, language, related instruments.
- Macroeconomic series: release time, revision/vintage history, units, geography, source.
- Rates, FX, commodities, and indices only where a documented hypothesis requires them.

## 3. Provider selection gate

Do not hard-code an assumed provider. For each candidate, document:
- Coverage of SET/mai or US exchanges.
- Historical depth and granularity.
- Real-time vs delayed status.
- Corporate-action and delisted-security coverage.
- Timestamp semantics and correction policy.
- API limits, uptime, support, pricing, redistribution rights, and storage rights.
- Paper-trading compatibility if the provider is broker-integrated.

A provider is not approved until coverage, legal terms, cost, and sample data have been tested. Do not assume a broker API includes complete or exchange-grade market data.

## 4. Ingestion pipeline

1. Schedule or subscribe to source.
2. Persist raw response immutably with provider, retrieval timestamp, request parameters, and checksum.
3. Parse and normalize to canonical schema.
4. Validate schema, time ordering, duplicates, ranges, and expected session coverage.
5. Reconcile corporate actions and instrument reference versions.
6. Write curated versioned Parquet partitions.
7. Register dataset version and quality report in PostgreSQL.
8. Publish freshness/quality status to downstream consumers.

Retries must be bounded and idempotent. Preserve provider corrections as new versions.

## 5. Canonical OHLCV fields

- instrument_id
- provider
- interval
- event_time (UTC)
- available_at (UTC)
- open, high, low, close
- volume
- currency
- source_timezone
- session
- adjustment_status
- source_record_id
- ingested_at
- dataset_version

Document whether volume is shares, lots, contracts, or another unit. Do not merge units without conversion metadata.

## 6. Quality checks

### Structural
- Required fields and types present.
- Unique keys according to provider semantics.
- Valid timestamp and timezone conversion.
- Monotonic event ordering where expected.

### Price and volume
- low <= min(open, close) <= max(open, close) <= high.
- Non-negative volume.
- Zero-volume bars handled explicitly.
- Outlier detection flags suspicious values; it must not silently delete them.

### Completeness and freshness
- Expected bars based on exchange calendar and session.
- Missing intervals, stale feeds, and delayed publication identified.
- Market holidays, halts, and auctions not mislabeled as missing data.

### Cross-source reconciliation
- Compare overlapping records only after matching adjustment basis, timestamps, currency, and units.
- Record discrepancies and source precedence rules.

Quality statuses: PASS, WARN, FAIL. FAIL blocks downstream use; WARN requires explicit acceptance and a recorded reason.

## 7. Point-in-time and leakage prevention

For every record preserve:
- event_time: when the market event occurred.
- published_at: when the source published it, if applicable.
- available_at: when it could first have been consumed.
- ingested_at: when this platform received it.

At simulated decision time T, a feature is eligible only if all required inputs have available_at <= T. News and macro data must use release/publication vintages, not the latest revised value. Universe membership must be point-in-time where possible.

## 8. Storage layout

Suggested logical layout:
- raw/provider=.../market=.../date=...
- curated/market=.../dataset=.../version=.../year=.../month=...
- features/definition=.../dataset_version=...
- reports/data_quality/...

Use immutable versions and checksums. Physical cloud storage is a later decision; local development may use a controlled project data directory with no private data committed to Git.

## 9. Operational metrics

- Ingestion success/failure and retry count.
- Data freshness lag by provider and instrument.
- Missing/duplicate/outlier rates.
- Schema drift.
- Provider latency and rate-limit events.
- Dataset build duration and row counts.

## 10. Acceptance criteria

- A sample dataset can be ingested twice without duplicate curated rows.
- Every curated record traces to a raw source/version.
- Timezone and session tests pass for each supported exchange.
- Invalid data blocks downstream use.
- Point-in-time tests prove future information cannot enter a historical feature.
- Dataset builds are reproducible from source manifests and configuration.
