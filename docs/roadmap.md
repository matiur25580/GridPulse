# GridPulse Delivery Roadmap

> This roadmap separates capabilities described as implemented in the current repository from future hardening. It does not certify production readiness or utility-grade accuracy.

## Current product foundation
- [x] Multi-tenant identity, organization membership, and server-enforced tenant boundaries
- [x] Facility, meter, and portfolio operations
- [x] Manual/batch and secure gateway telemetry ingestion with validation and idempotency
- [x] Energy consumption and data-quality analytics
- [x] Explainable baseline forecasting and anomaly candidates
- [x] Rolling-origin forecast backtesting and evaluation metrics
- [x] Tariff-aware planning and battery scenario simulation
- [x] Renewable generation and demand-response scenario analysis
- [x] Sustainability reporting with explicit calculation assumptions
- [x] Invoice reconciliation and variance review
- [x] Automated alert evaluation and incident lifecycle workflows
- [x] Durable incident notification outbox with email adapter
- [x] Synthetic demo tenant and authenticated browser screenshot workflow

## Reliability and enterprise hardening
- [ ] Validate ingestion throughput, backpressure, retention, and replay behavior under load
- [ ] Expand cross-tenant integration and authorization regression coverage
- [ ] Add operational dashboards for worker health, queue/outbox lag, and integration freshness
- [ ] Add provider-specific utility and meter connectors behind documented adapter contracts
- [ ] Harden secrets rotation, key lifecycle, and deployment configuration for hosted environments
- [ ] Run repeatable performance and recovery tests against representative datasets

## Intelligence quality
- [ ] Expand forecast evaluation across seasonal and sparse-data conditions
- [ ] Add model/version provenance and configurable evaluation windows where missing
- [ ] Improve explainability for missing data, quality exclusions, and anomaly thresholds
- [ ] Validate tariff and invoice edge cases against documented regional tariff rules
- [ ] Add reproducible scenario comparison and reviewer decision history where missing

## Product boundary
GridPulse owns portfolio-level energy intelligence, forecast evaluation, tariff/billing analysis, secure integrations, and incident operations. Facility/asset/device lifecycle workflows remain a supporting data foundation; Voltwise is separately positioned around deeper operational asset/device management. VoltSphere is separately positioned around a future renewable portfolio and sustainability accounting workflow.

## Safety and claims
- Forecasts and optimization remain advisory outputs, not autonomous dispatch.
- Emissions and cost results must expose input factors, tariff assumptions, and data coverage.
- Synthetic demo data must be labelled and must never be presented as customer or utility data.
- Do not claim certification, regulatory compliance, or production-scale validation without evidence.
