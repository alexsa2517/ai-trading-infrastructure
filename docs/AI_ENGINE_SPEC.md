# AI Engine Specification

## 1. Objective

Support multiple model families for measurable research while keeping prediction, decision, risk approval, and order execution separate.

## 2. Model tiers

### Statistical and machine-learning models
- Baselines: buy-and-hold, cash, simple rule-based and naive predictors.
- Tree models: XGBoost and LightGBM.
- Neural models: PyTorch only when data volume and hypothesis justify added complexity.

### Language models
GPT, Gemini, Claude, and other LLMs may assist with:
- Summarizing licensed news and filings.
- Extracting structured events with source references.
- Generating research hypotheses.
- Reviewing experiment reports and identifying limitations.

LLMs are not trusted as numeric market-data sources and cannot directly authorize orders.

## 3. Required model contract

Every model invocation records:
- model_id and exact model/version.
- code or prompt version.
- feature schema/version.
- input dataset version and as-of timestamp.
- training window and label definition (for trained models).
- output schema, prediction timestamp, and confidence/calibration metadata.
- runtime status, latency, and error information.

Predictions must be machine-readable and validated. Invalid, stale, missing, or contradictory output is not tradable.

## 4. Experiment design

For each hypothesis:
1. State the economic/market rationale before testing.
2. Define target, horizon, universe, rebalance/decision timing, and baseline.
3. Define chronological train/validation/OOS windows before model fitting.
4. Fit preprocessing only on the training data.
5. Use purging/embargo where overlapping labels or leakage risk requires it.
6. Freeze the final OOS period; do not tune against it.
7. Use walk-forward evaluation and report variation across folds.
8. Include transaction costs, spread, slippage, market impact assumptions, and borrow costs where relevant.
9. Record all trials to make multiple-testing and selection effects visible.

## 5. Metrics

Report relevant measures, not accuracy alone:
- Net return after costs and benchmark-relative return.
- Volatility and risk-adjusted performance with stated formula.
- Maximum drawdown and drawdown duration.
- Turnover, exposure, concentration, and liquidity.
- Win/loss distribution and payoff ratio.
- Trade count and statistical uncertainty.
- Calibration and discrimination metrics for prediction tasks.
- Performance by market regime, instrument, and time period.
- Capacity and sensitivity to fees/slippage.

Do not claim statistical significance from a single p-value without hypothesis definition, sample-size context, multiple-testing treatment, and effect size. Do not interpret low p-values as proof of tradable profitability.

## 6. AI Router

The router may assign tasks to models based on task type, availability, cost, latency, and historical reliability. It must:
- Keep deterministic model routing logs.
- Validate structured output against schemas.
- Track model outages and fallback behavior.
- Distinguish independent evidence from correlated model opinions.
- Prevent one model from silently rewriting another model's evidence.
- Never bypass strategy rules, risk controls, or paper-only broker boundary.

An LLM-generated narrative is not an independent confirmation of a quantitative signal.

## 7. Model promotion states

RESEARCH -> CANDIDATE -> OOS_REVIEW -> WALK_FORWARD_REVIEW -> PAPER_SHADOW -> PAPER_APPROVED -> RETIRED/REJECTED

Each transition requires a documented report and approval. Promotion thresholds must be specified before evaluating the candidate. A failed model remains failed for that test; changes create a new model/experiment version.

## 8. Required controls

- Reproducible random seeds where applicable.
- Versioned features, labels, datasets, code, prompts, and configs.
- Leakage tests and feature availability checks.
- Baseline comparisons.
- Robustness and sensitivity analysis.
- Drift and degradation monitoring.
- No automatic live promotion.

## 9. Acceptance criteria

- A baseline experiment can be reproduced from recorded artifacts.
- Model output schema and provenance are validated.
- Chronological OOS and walk-forward reports are generated.
- Cost assumptions are explicit.
- Router failures and missing outputs fail closed.
- No model or LLM can submit or authorize a live order.
