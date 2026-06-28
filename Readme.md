# PharmaCopilot — Pharmaceutical Batch Intelligence Dashboard

**PharmaCopilot** is a read-only Snowflake Native App that gives pharmaceutical operations and quality teams instant visibility into batch release decisions, failure risk, KPIs, and financial exposure.

## What this app does
- Displays batch-level KPIs: total batches, release-ready rate, reject rate, ML overrides, revenue impact.
- Lists all batches with failure probability, final decision, top risk factor, and committed revenue.
- Provides a parameter simulation lab — adjust temperature violations, critical deviations, pass rate, and more — to see how Gold-layer decision logic and financials would change.
- Includes a rule-based AI recommendations panel aligned to 21 CFR Part 211 and ICH Q9.

## What this app does NOT do
- It does **not** upload, store, or process any consumer data.
- It does **not** run ML model inference (the Gold-layer pre-computed probabilities are used).
- It does **not** execute any stored procedures or pipelines.
- It does **not** require any external package dependencies.

## Data sources
All data is served from the provider's secure views, shared at install time:

| View | Contents |
|------|----------|
| `MARKETPLACE.VW_UI_KPI` | Aggregate KPI row |
| `MARKETPLACE.VW_UI_BATCH_LIST` | One row per batch with decision summary |
| `MARKETPLACE.VW_UI_SIMULATION_BASE` | Mutable features per batch for the simulation panel |
| `MARKETPLACE.VW_BATCH_FACT` | Full batch detail for drill-down |

## Application roles

| Role | Access |
|------|--------|
| `APP_ADMIN` | Full dashboard access; inherits APP_VIEWER |
| `APP_VIEWER` | Read-only dashboard access |
