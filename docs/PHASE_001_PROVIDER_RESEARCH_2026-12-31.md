# Phase 001 — Provider & Broker Feasibility Research

**Research date:** 2026-12-31  
**Status:** Preliminary evidence review — NO PROVIDER OR BROKER APPROVED  
**Decision rule:** PROVE BEFORE TRADE. This document records public documentation findings, not account approval, contractual rights, or successful API tests.

## Executive summary

1. **Thailand / SET & mai:** Settrade Open API is the strongest broker-connected execution candidate found. A participating broker's public guidance describes Python support and real-time/historical market-data access, but access is broker/account dependent and requires the broker's onboarding/credentials. The exact broker list, eligible securities, data entitlements, fees, and any paper/sandbox environment still require written confirmation.
2. **Thailand market data:** SET offers direct API-delivered real-time/delayed data at a published THB 15,000/month for personal/internal use, which is not a low-cost starting point. SET historical data can be purchased per dataset/year; one published example is USD 400 per year of EOD trading data. SMART Marketplace advertises API access and a free trial for selected datasets, but production pricing and trial conditions need confirmation.
3. **United States:** Alpaca Paper Only is currently the most practical no-funded-account candidate for initial API integration tests: Alpaca says anyone globally can create a paper-only account. It is paper-only, with IEX market data entitlement; the free Basic feed is not consolidated US market coverage. It is not evidence of live-account eligibility.
4. **Interactive Brokers (IBKR):** Technically capable and broad-market, with TWS/Web APIs and paper trading. However, IBKR says a paper account is created from a live account and is not opened until the live account is funded. Market data subscriptions for API use may be separately required. Therefore it is not the first no-capital paper-only integration candidate.
5. **No live trading is authorized.** The next step is written provider/broker clarification and controlled sample-data/API tests. Do not enter credentials or enable live endpoints in this phase.

## Comparison matrix

| Market / candidate | What official/public documentation establishes | Cost / access evidence | Important gaps and risks | Preliminary disposition |
|---|---|---|---|---|
| Thailand — Settrade Open API via participating broker (e.g. Globlex, Yuanta documentation) | Broker documentation describes Python SDK, order place/change/cancel, and real-time/historical market data for equity/derivatives. Access is tied to a supported broker account and API credential generation. | No verified public all-in API/data fee found in the reviewed pages. Broker account and signed/approved API onboarding are prerequisites in the broker guidance. | Need exact current participating broker list; eligibility for user's account/residency; SET/mai symbol coverage and whitelist; historical depth/granularity; market-data entitlements; API limits; order types; paper/sandbox availability; fees and legal use rights. One broker FAQ says only limit-price orders, not MP/ATO/ATC. | **Candidate only — contact broker before implementation.** |
| Thailand — SET direct real-time/delayed API | SET describes JSON API delivery for real-time and 15-minute delayed equity/index data. | Published price: THB 15,000/month for personal/internal use (natural or juristic person); redistribution requires contacting SET. | High cost for early research; confirm exact fields, symbols, latency, historical access, terms, and whether API access covers all desired use cases. | **Not selected for initial low-cost build.** |
| Thailand — SET historical data request | SET lists EOD trading data/statistics by security from 30-Apr-1975 and one-time data requests. | Published example: USD 400 for one year of EOD trading data; other datasets have different prices. Delivery stated as within 7 business days after payment. | One-time request, not a streaming feed; annual price scales with years/datasets. Confirm format, adjustments, delisted coverage, corporate actions, usage license and tax/fees. | **Possible benchmark/validation source after quote.** |
| Thailand — SMART Marketplace / SETSMART | SET describes API marketplace datasets including historical intraday tickers/bids-offers, intraday snapshots, EOD, reference/corporate actions and fundamentals. Selected products show free trial availability. | Production pricing not established from the reviewed page; SETSMART Investor page separately advertises THB 250/month for its web product (not proof of API entitlement). | Do not assume the THB 250 web subscription includes API access. Need exact API product, trial duration, quotas, data license, and production pricing. | **High-priority inquiry for affordable historical/EOD trial.** |
| US — Alpaca Paper Only + Trading API | Official docs say paper trading is free and anyone globally can create a paper-only account. Paper API uses separate paper credentials/endpoint. | Paper-only account and Basic market-data tier are free according to docs. Basic US equities data is IEX real-time, up to 30 websocket symbols; historical coverage is documented since 2016, with a latest-15-minute restriction and 200 historical API calls/minute. Algo Trader Plus is listed at USD 99/month for all-exchange coverage and higher limits. | IEX is not consolidated NBBO / full-market coverage. Paper simulation omits market impact, queue position, latency slippage and some fees/dividends. Global paper access does not prove live brokerage acceptance. | **Best first candidate for US paper API plumbing only.** |
| US — Interactive Brokers | Official docs describe TWS API (including Python), Web API, historical data, and paper trading. IBKR accepts applicants from most countries, subject to restrictions and review. | API use is free for fully open/funded IBKR Pro accounts. Paper account requires a live account and funding. Real-time API data may require exchange subscriptions; free Cboe One/IEX data is non-consolidated. | Not a zero-funding paper-only path. Need account entity/residency confirmation, subscription costs, permissions, paper fill assumptions and API pacing limits. | **Strong later candidate; defer until account eligibility/funding decision.** |

## Source register

All sources below are official exchange, broker, or broker-documentation pages. Pages were checked on 2026-12-31.

### Thailand
- SET — Equity real-time/delayed trading data, JSON API and published THB 15,000/month internal-use fee: https://www.set.or.th/en/services/connectivity-and-data/data/market-data
- SET — Historical Data Request service and dataset start dates: https://www.set.or.th/en/services/connectivity-and-data/data/data-request
- SET — Historical Data Request pricing examples, including USD 400 per year for EOD trading data: https://www.set.or.th/en/services/connectivity-and-data/data/historical
- SET — SMART Marketplace API datasets and free-trial statement: https://www.set.or.th/en/services/connectivity-and-data/data/smart-marketplace
- SET — SETSMART Investor web subscription details (not an API entitlement): https://www.set.or.th/en/services/connectivity-and-data/data/web-based
- Globlex — Settrade Open API FAQ: Python support, real-time/historical data, broker contact, and order-type limitations: https://www.globlex.co.th/Setopenapi.aspx
- Yuanta — Settrade Open API onboarding and Python SDK guidance: https://www.yuanta.co.th/contact/customer-guide/1076/
- Settrade developer documentation: https://developer.settrade.com/open-api/

### United States
- Alpaca — Trading API and global paper-only account statement: https://docs.alpaca.markets/us/docs/trading-api
- Alpaca — Paper trading behavior and limitations: https://docs.alpaca.markets/us/docs/paper-trading
- Alpaca — Market Data API plans, IEX vs all-exchange coverage, history and limits: https://docs.alpaca.markets/us/docs/about-market-data-api
- Alpaca — Account plans and live brokerage account onboarding: https://docs.alpaca.markets/us/docs/account-plans
- IBKR — API access, paper-account support, historical data and market-data subscription FAQ: https://www.interactivebrokers.com/support/faq/articles/general-api-629297841
- IBKR — Paper account creation and funding prerequisite: https://www.interactivebrokers.com/support/faq/content/open-paper-trading-account-37128282
- IBKR — Market data pricing and non-consolidated free US feeds: https://www.interactivebrokers.com/en/pricing/market-data-pricing.php
- IBKR — API product overview: https://www.interactivebrokers.com/en/trading/ib-api.php
- IBKR — Accepted countries and account eligibility overview: https://www.interactivebrokers.com/support/faq/content/accept-applicants-country-28216848

## Key technical and research caveats

- **Paper is not live execution evidence.** Alpaca explicitly lists market impact, information leakage, latency slippage, queue position, price improvement, regulatory fees and dividends as items not represented by its paper simulator. Model these separately in backtests/stress tests.
- **Feed coverage matters.** Alpaca Basic's IEX feed is not consolidated US market data. Do not compare it as if it were full-market NBBO.
- **Broker API does not equal data license.** Confirm whether storage, derived data, display, internal research, and redistribution are permitted for the exact account type.
- **Historical integrity:** Require delisted securities, point-in-time universe membership, splits/dividends, symbol changes, correction policy, timestamp/availability semantics and raw samples before accepting a source.
- **Account jurisdiction:** Confirm the user's actual legal residence and account type directly with each broker before treating live eligibility as established. A global paper-only account is a separate permission.
- **Costs:** Obtain a written quote and complete fee schedule. Include exchange fees, commissions, FX conversion, subscriptions, tax/VAT where applicable, and data licensing.
- **Security:** API keys must be stored only in local environment variables or a secret manager, never committed to this public repository or pasted into chat.

## Recommended next actions (still Phase 001)

1. **SET/mai broker inquiry:** Ask Settrade-connected brokers to confirm in writing: retail account eligibility; SET and mai coverage; exact API access and fees; real-time/historical entitlements; history depth; paper/sandbox; API rate limits; supported order types; and data-use/storage license. Request a redacted sample response and current whitelist.
2. **SET data inquiry:** Ask SET for a SMART Marketplace trial and quote for EOD + reference/corporate-action + fundamentals data, including permitted internal research use and whether historical intraday data is available in the trial.
3. **Alpaca paper-only smoke test:** Create a paper-only account directly on Alpaca (never share keys here), verify authentication, account state, clock/calendar, historical bars, IEX websocket, paper order lifecycle, cancel/reconciliation and rate-limit handling. Use only paper endpoint and paper keys.
4. **IBKR defer/clarify:** Request account-residency and market-data subscription details only if the user later chooses to open/fund an account. Do not fund an account solely to unlock paper testing at this stage.
5. Record every response, sample, fee quote, date, and test result in an ADR before selecting a production source.

## Phase 001 current decision

- Thailand data provider: **NOT SELECTED**
- Thailand broker/API: **NOT SELECTED**
- US data feed for initial paper plumbing: **Alpaca IEX candidate only**
- US broker for initial paper plumbing: **Alpaca Paper Only candidate only**
- IBKR: **DEFERRED pending account/funding and market-data cost decision**
- Live trading: **PROHIBITED**
- Phase 001 exit gate: **NOT PASSED**
