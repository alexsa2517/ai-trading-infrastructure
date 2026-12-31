# Database Schema — Initial Logical Design

This is a logical schema, not a production migration. Physical types, indexes, partitioning, retention, and provider-specific fields must be finalized after provider and workload selection.

## Design rules

- PostgreSQL stores operational metadata, experiment records, orders, fills, risk decisions, and audit events.
- Raw and large analytical market datasets live in immutable, versioned object/file storage (initially Parquet); PostgreSQL stores their catalog and lineage.
- Use stable internal IDs. Symbols are not primary keys because symbols can change or be reused.
- Store timestamps in UTC using timezone-aware types.
- Store currency explicitly. Never assume all prices or P&L are in THB or USD.
- Use decimal/numeric for money and quantities where exact representation is required.
- Do not overwrite historical records that are needed for audit.

## Core entities

### instruments
- instrument_id (PK)
- provider_instrument_id (nullable; provider-scoped)
- symbol
- exchange
- market (TH/US)
- asset_type
- currency
- company_name
- listing_date, delisting_date (nullable)
- active_from, active_to (nullable; point-in-time universe membership)
- created_at, updated_at

Unique constraints should use the provider/exchange identity and effective dates, not symbol alone.

### market_sessions
- session_id (PK)
- exchange
- session_date
- session_type (regular, pre, post, auction, holiday, etc.)
- open_at, close_at (UTC)
- is_trading_day
- calendar_version

### market_data_catalog
- dataset_id (PK)
- provider
- dataset_type (OHLCV, quote, trade, reference, corporate_action)
- market
- instrument_id (nullable for market-wide data)
- interval
- event_start_at, event_end_at
- retrieved_at
- available_at (when data became available to the system/provider)
- storage_uri
- checksum
- schema_version
- quality_status
- license_reference

### corporate_actions
- action_id (PK)
- instrument_id (FK)
- action_type
- announced_at
- effective_at
- record_date (nullable)
- payment_date (nullable)
- split_ratio / cash_amount (nullable)
- currency (nullable)
- source
- source_record_id
- correction_version

### news_items
- news_id (PK)
- provider
- source_item_id
- headline
- body_reference (nullable)
- published_at
- provider_available_at
- ingested_at
- language
- related_instrument_ids (relationship table)
- source_url
- content_hash

### economic_observations
- observation_id (PK)
- series_id
- geography
- period
- value
- unit
- release_at
- available_at
- revision_at (nullable)
- vintage_id
- source

Store revisions/vintages so backtests can reconstruct what was known at a historical date.

### datasets and dataset_versions
- dataset_id (PK)
- name
- description
- market
- owner
- created_at
- version_id (PK)
- dataset_id (FK)
- version
- storage_uri
- checksum
- row_count
- start_at, end_at
- schema_version
- source_manifest
- created_at

### features and feature_values
- feature_id (PK)
- name
- definition_version
- description
- feature_group
- created_at
- feature_value_id (PK)
- instrument_id (FK)
- feature_id (FK)
- observation_at
- available_at
- value
- dataset_version_id (FK)

For large feature matrices, use Parquet and retain only metadata/lineage in PostgreSQL.

### experiments
- experiment_id (PK)
- name
- objective
- hypothesis
- market
- strategy_version
- code_commit
- dataset_version_id (FK)
- config_hash
- started_at, completed_at
- status
- created_by

### model_registry
- model_id (PK)
- name
- model_type
- framework
- artifact_uri
- artifact_checksum
- training_dataset_version_id (FK)
- feature_definition_version
- parameters
- code_commit
- created_at
- status (research, candidate, rejected, archived)

### model_evaluations
- evaluation_id (PK)
- model_id (FK)
- experiment_id (FK)
- evaluation_type (train, validation, OOS, walk_forward, paper)
- period_start, period_end
- metrics_json
- cost_assumptions
- leakage_checks
- report_uri
- result (pass, fail, inconclusive)
- created_at

### strategies and strategy_versions
- strategy_id (PK)
- name
- description
- owner
- strategy_version_id (PK)
- strategy_id (FK)
- code_commit
- config_hash
- created_at
- status

### signals
- signal_id (PK)
- strategy_version_id (FK)
- instrument_id (FK)
- generated_at
- as_of_at
- direction
- score
- model_id (nullable FK)
- input_dataset_version_id (FK)
- explanation_reference (nullable)
- expires_at (nullable)

### risk_decisions
- risk_decision_id (PK)
- signal_id (nullable FK)
- proposed_order_id (nullable)
- evaluated_at
- decision (approved, resized, rejected)
- reason_codes
- risk_snapshot
- risk_config_version

### orders
- order_id (PK)
- client_order_id (unique idempotency key)
- broker
- broker_order_id (nullable)
- environment (simulator, paper)
- instrument_id (FK)
- side
- order_type
- quantity
- limit_price (nullable)
- currency
- status
- submitted_at
- updated_at
- strategy_version_id (FK)
- risk_decision_id (FK)

### fills
- fill_id (PK)
- order_id (FK)
- broker_fill_id (nullable)
- filled_at
- quantity
- price
- currency
- commission
- fees
- estimated_or_actual_slippage
- liquidity_flag (nullable)

### portfolio_snapshots
- snapshot_id (PK)
- portfolio_id
- captured_at
- currency
- cash
- equity
- gross_exposure
- net_exposure
- positions_reference

### audit_events
- audit_event_id (PK)
- event_at
- actor
- event_type
- entity_type
- entity_id
- correlation_id
- payload_hash
- payload_redacted
- code_commit
- config_version

## Relationships and retention

- Every signal references the data and feature versions used to generate it.
- Every order references a strategy version and a risk decision.
- Every fill references an order; corrections are additive audit events, not silent edits.
- Experiment results reference code commit, configuration hash, and immutable dataset version.
- Define retention and deletion policies based on legal, privacy, provider-license, and operational requirements.

## Required integrity tests

1. No duplicate bars for the same provider, instrument, interval, and event timestamp unless the provider defines distinct record types.
2. No feature with available_at later than its simulated decision time may enter that decision.
3. No order without a risk decision.
4. No duplicate client_order_id.
5. Every fill must reconcile to a known order.
6. Every evaluation must identify its time period and dataset version.
7. All monetary records must carry currency.
