# Broker API Specification

## 1. Objective

Define a broker-neutral interface for research and paper trading across Thailand and US equities. The initial implementation must not submit live orders.

## 2. Broker discovery is not broker approval

Potential candidates may include Thai broker/Settrade-connected services and US brokers such as Interactive Brokers or Alpaca. These are candidates only, not selected integrations or confirmed access.

Before selecting a broker, verify:
- Account eligibility and residency restrictions.
- Supported markets and instruments.
- API availability and approval process.
- Paper/sandbox environment availability and limitations.
- Order types, time-in-force, fractional shares, shorting, and trading sessions.
- Rate limits, market-data entitlements, fees, and support.
- Local legal, tax, and regulatory requirements.

Never assume paper access, market data, or live API permission from a public product page alone.

## 3. Adapter interface

Define a common interface with explicit typed request/response objects:

- get_account_state()
- get_positions()
- get_instrument_details(instrument_id)
- get_market_status(market, at_time)
- submit_paper_order(order_request)
- cancel_paper_order(client_order_id)
- get_order_status(client_order_id)
- list_fills(since, until)
- get_capabilities()

Every adapter must expose:
- broker name and API version.
- environment (simulator or paper).
- supported markets and instruments.
- supported order types and time-in-force.
- currency and precision rules.
- idempotency behavior.
- rate-limit and retry behavior.

## 4. Canonical order request

Required fields:
- client_order_id (unique idempotency key)
- instrument_id
- side
- order_type
- quantity
- limit_price when required
- time_in_force
- currency
- strategy_version
- risk_decision_id
- created_at
- environment

The adapter must reject a request if environment is not explicitly simulator or paper during initial phases.

## 5. Order lifecycle

Normalize broker-specific statuses into:
- NEW
- ACCEPTED
- PARTIALLY_FILLED
- FILLED
- CANCEL_PENDING
- CANCELED
- REJECTED
- EXPIRED
- UNKNOWN

UNKNOWN is a safety state. Do not resubmit an uncertain order blindly; reconcile using client and broker order IDs first.

## 6. Safety requirements

- Separate paper and live configurations at the type/configuration level.
- Initial application must contain no live-order implementation path.
- Fail closed if environment is absent or not paper/simulator.
- Require a risk_decision_id before submission.
- Use idempotency keys and duplicate-order protection.
- Reconcile broker order state before retrying after timeouts.
- Never log credentials, authorization headers, or sensitive account data.
- Broker disconnect, stale prices, or unresolved order state blocks new orders.
- Global kill switch must stop new submissions.

## 7. Paper trading limitations

Paper fills may not reflect real queue priority, liquidity, market impact, partial fills, borrow availability, or all fees. Record the simulator's fill assumptions and compare them against conservative stress scenarios. Paper performance is evidence about the tested simulation, not proof of live execution quality.

## 8. Adapter certification tests

- Authentication and permission checks.
- Instrument and market-session mapping.
- Quantity, price, tick-size, and currency validation.
- Order submission, cancel, partial fill, fill, reject, and expiry.
- Duplicate request and timeout reconciliation.
- Disconnect/reconnect and rate-limit behavior.
- Kill-switch behavior.
- Audit completeness.
- Explicit test proving live environment is rejected.

## 9. Implementation gate

No broker adapter should be implemented until the selected broker, account eligibility, API documentation, data entitlements, and paper environment have been verified and recorded in an ADR (Architecture Decision Record).
