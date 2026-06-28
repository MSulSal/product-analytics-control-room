# Architecture

```text
Seed events
  -> SQL transformations
  -> KPI tables
  -> quality checks
  -> dashboard API
  -> web dashboard
```

## Boundaries

- Seed data is synthetic.
- Metric definitions must be reviewed before use in decisions.
- The dashboard shows source context and freshness instead of hiding data quality.
