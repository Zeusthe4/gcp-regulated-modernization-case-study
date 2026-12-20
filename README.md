# 06. Cost and risk

## Cost model

Prices change, so this document deliberately contains no price figures. Use it as a worksheet: fill it from the Google Cloud Pricing Calculator and a 60-day measured baseline (assumption A13), and record the date of each quote.

### Cost drivers

| Category | Main drivers | Notes |
|---|---|---|
| Connectivity | Interconnect ports and attachments, provider fees, HA VPN, SD-WAN licenses and circuits | Fixed costs, partly offset by retiring MPLS |
| Compute | GKE nodes, Cloud Run usage, Compute Engine for rehosted VMs | Autoscaling and committed use discounts reduce spend |
| API management | Apigee edition and API traffic | Priced differently from compute, so model it separately |
| Streaming and AI | Pub/Sub volume, Dataflow workers, online prediction endpoints, training jobs, feature serving | Endpoints incur cost while running, so right-size them |
| Analytics | BigQuery storage and compute, using on-demand or capacity-based pricing | Choose based on predictable load |
| Storage | Cloud Storage by class and location, backups, snapshots | Document retention drives long-term growth |
| Security and compliance | HSM keys, Security Command Center tier, Access Transparency support package, logging volume and retention | Long audit retention raises log storage cost |
| Colocation | Space, power, and cross-connects for the core replica | Replaces the leased data center cost |
| Migration project | Labor, parallel running, training, and testing | Temporary overlap cost is real and should be budgeted |
| Retained on-premises | Primary data center, core platform support, telephony | Continues until the core strategy changes |

### Five-year total cost of ownership worksheet

Compare staying in two data centers with moving as designed.

| Line item | Stay (5 years) | Move (5 years) | Notes |
|---|---|---|---|
| Leased DR data center | | | Lease renewal versus closure |
| Hardware refresh | | | Servers, storage, network |
| Colocation for the core replica | | | Move scenario only |
| Cloud run costs | | | Compute, data, AI, security |
| Connectivity | | | MPLS versus SD-WAN and Interconnect |
| Software licenses and support | | | Including any changes from moving |
| Staffing and training | | | Retraining and new skills |
| Migration project | | | One-time |
| Outage and fraud loss impact | | | Estimate using baseline incident and loss data |
| Compliance and audit effort | | | Manual versus continuous evidence |

### Optimization levers

| Lever | Effect |
|---|---|
| Committed use discounts for steady compute | Lower unit cost for baseline load |
| Autoscaling with scheduled scale-up before paydays | Pay for peak capacity only when needed |
| Cache read traffic at the API layer | Fewer requests to the core and the cloud backend |
| Storage lifecycle and retention-aware tiering | Cheaper classes for older documents, within retention rules |
| BigQuery partitioning, clustering, and capacity commitments | Lower query cost |
| Right-sizing prediction endpoints and batch-scoring non-urgent analytics | Control AI spend |
| Log exclusions for noisy data and tiered log retention | Reduce logging cost without losing audit logs |
| Budgets, labels per workload, and monthly FinOps reviews | Early detection of overruns |
| Retiring MPLS circuits as SD-WAN is adopted | Network savings |

## Success metrics (KPIs)

| Objective | Metric | Target |
|---|---|---|
| Availability | Digital banking availability and payday error rate | Set with the business, for example 99.95 percent monthly |
| Speed | Release frequency and lead time | Weekly releases |
| Resilience | DR test recovery time versus target per tier | Meets or beats each tier target |
| Fraud | Fraud loss rate, false-decline rate, time from event to decision, analyst review time | Improvement against baseline, measured in shadow mode before enforcement |
| Model risk | Models with current validation, drift alerts handled, fair lending test results | 100 percent of production models validated |
| Compliance | Time to produce audit evidence, open examiner observations | Evidence in hours, observations closed |
| Member service | Average handle time and member satisfaction | Improvement against baseline |
| Cost | Cost per active member and total cost against the TCO model | Savings target set after baseline |

## Risk register

| ID | Risk | Likelihood | Impact | Mitigation | Contingency |
|---|---|---|---|---|---|
| R1 | Examiners raise concerns about the cloud approach or exit plan | Medium | High | Early engagement, documented due diligence, tested exit plan | Adjust scope or sequence, add compensating controls |
| R2 | Core vendor will not certify the replica or integration approach | Medium | High | Get written positions in phase 0 | Keep the leased site longer or select another certified hosting option |
| R3 | Digital banking cutover causes member-facing incidents | Medium | High | Shadow traffic, cohort rollout, payday-aware windows, rehearsed rollback | Route back to the legacy platform |
| R4 | Regulatory reports differ between old and new warehouses | Medium | High | Parallel runs for two cycles, line-by-line reconciliation | Keep reporting on the old warehouse |
| R5 | Fraud model increases false declines or misses new fraud patterns | Medium | High | Shadow mode, staged enforcement, rules fallback, drift monitoring | Roll back to the rules engine |
| R6 | Fair lending or bias finding on a credit-related model | Low to medium | High | Interpretable models, pre-deployment testing, human decisions on adverse actions | Withdraw or retrain the model |
| R7 | Core DR failover test fails near the lease end | Medium | High | Early test schedule, a pre-negotiated short extension | Extend the lease until the test passes |
| R8 | Provider outage or concentration risk | Low | High | Multi-region, diverse connectivity, stand-in mode, colocation core | Invoke the stressed exit plan procedures |
| R9 | Cost overrun from parallel running and AI endpoints | Medium | Medium | Budgets and alerts, right-sizing, phased AI rollout | Throttle non-critical workloads |
| R10 | Skills gap in Kubernetes, IaC, and SRE | Medium | Medium | Training, pairing, phased scope | Temporary specialist support |
| R11 | Data leakage through contact center AI | Low | High | Redaction, access checks, advisory-only assistant, Model Armor | Disable the assistant |
| R12 | Audit evidence gaps | Medium | Medium | Continuous evidence pipeline, control owners | Manual evidence collection for the affected period |
| R13 | Interconnect or provider failure isolates the cloud from the core | Low | High | Diverse paths and provider diversity, HA VPN, stand-in mode | Operate in stand-in mode while restoring connectivity |
| R14 | Stand-in mode shows stale balances and causes member confusion | Medium | Medium | Clear timestamps, limited actions, member communications | Disable stand-in actions beyond read-only |

## Rollback summary

Each phase keeps the previous state operational until its gate is met. Data migrations leave the source untouched, the digital cutover can route back at the load balancer, fraud scoring can fall back to the rules engine, and the leased data center stays available until the core failover test passes.
