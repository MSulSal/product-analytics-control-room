# Product Analytics Control Room

Product Analytics Control Room is a metrics workspace for turning raw product events into tested KPI definitions, quality checks, and a decision-ready dashboard.

## Current Status

This repository starts with the product contract and first implementation target. Runtime code will be added in small, testable slices.

## Product Boundaries

- Metric definitions must be explicit and versioned.
- Source freshness and quality checks are first-class outputs.
- Recommendations must show the data, denominator, and known uncertainty.

## First Slice

1. Define a product event model.
2. Add a reproducible seed dataset.
3. Build tested SQL transformations for three KPIs.
4. Expose quality checks for missing, duplicate, and stale events.
5. Render a small dashboard with source and freshness context.
