# 03. Target architecture

## Overview

```mermaid
flowchart TB
  subgraph ONP["Colocation facilities and branches"]
    CORE["Core banking platform (retained)"]
    CDR["Core DR replica in colocation"]
    BRN["62 branches: SD-WAN edge"]
  end

  subgraph CONN["Connectivity"]
    DIC["Dedicated Interconnect"]
    PIC["Partner Interconnect, second metro"]
    VPN["HA VPN: emergency path"]
    NCC["Network Connectivity Center"]
  end

  subgraph GC["Google Cloud landing zone, US regions only"]
    subgraph EDGE["Edge"]
      GLB["Global load balancer with Cloud Armor"]
      APG["Apigee: core API facade"]
    end
    subgraph APP["Applications"]
      GKE["GKE regional: digital banking middleware"]
      CR["Cloud Run: new stateless services"]
      CACHE["Stand-in cache for read-only mode"]
    end
    subgraph DATA["Data and AI"]
      PS["Pub/Sub: transaction events"]
      DF["Dataflow: streaming features"]
      VX["Vertex AI: fraud and risk models"]
      BQ["BigQuery with Dataplex governance"]
      GCS["Cloud Storage: retention-locked documents"]
    end
    subgraph SEC["Security and resilience"]
      KMS["Cloud KMS with HSM keys"]
      BKP["Backup and DR Service"]
      SCC["Security Command Center"]
    end
    OBS["Cloud Monitoring, Logging, audit evidence"]
  end

  CORE --> DIC
  CDR --> DIC
  CORE -.-> PIC
  DIC --> NCC
  PIC --> NCC
  VPN -.-> NCC
  BRN --> NCC
  NCC --> APG
  GLB --> GKE
  GKE --> APG
  GKE --> CACHE
  APG --> PS
  PS --> DF
  DF --> VX
  PS --> BQ
  GKE --> GCS
  KMS -.-> GCS
  KMS -.-> BQ
  GKE --> OBS
```

## Design by layer

### Landing zone and foundation

A resource hierarchy with folders for shared services, production, non-production, and security and audit. Separate projects for networking, centralized logging with an immutable log bucket, key management, data, and applications. Organization policies restrict resource locations to US regions, block service account keys, and enforce private access. Everything is managed with Terraform and reviewed through pull requests, as in the `gcp-landing-zone-terraform` repository. Evaluate Assured Workloads if the institution wants additional data residency and personnel controls.

### Connectivity (TR1)

| Option | Role in this design |
|---|---|
| Dedicated Interconnect at the colocation facility | Primary path for core replication and API traffic |
| Partner Interconnect in a second metro with a different provider | Path diversity so one provider or facility failure does not isolate the cloud |
| HA VPN | Emergency path over the internet, tested but not relied on |
| SD-WAN at branches with Network Connectivity Center | Replaces MPLS in phases, giving branches direct and policy-controlled access to Google Cloud |

Verify the combination against the SLA topology requirements and the institution's own availability target before committing.

### Core protection: retain and encapsulate (BR4, TR2)

The core is not migrated. Instead, **Apigee** exposes controlled APIs in front of it:

- Read APIs for balances and history, backed by a cache so most member reads never reach the core.
- Write APIs pass through with idempotency keys, strong authentication, rate limits, and per-client quotas, so a traffic spike in the digital channel cannot overwhelm the core.
- Mutual TLS and allow-listing between the API layer and the vendor integration layer.
- Every request is logged for audit.

### Stand-in mode (BR1)

If the core is unavailable, the digital channel switches to a degraded mode: members can still see recently cached balances and transactions, clearly labeled with a timestamp, and risky actions such as transfers are paused or limited by policy. This turns a core outage from a total digital outage into a partial one. Stale-balance risk is accepted for read-only display only.

### Digital banking platform (TR5, BR6)

- Custom middleware on **regional GKE** with autoscaling, tested to at least three times the current payday peak.
- New stateless services on **Cloud Run**.
- CI/CD with Cloud Build, Artifact Registry, vulnerability scanning, Binary Authorization, blue/green releases, and feature flags, as in the `gcp-cicd-pipeline` repository.
- The third-party digital banking application is rehosted on Compute Engine only if the vendor certifies it, otherwise it stays on its supported platform until replaced.

### Fraud and risk scoring (BR3, TR3, TR4)

```mermaid
flowchart LR
  M["Member action: transfer, ACH, wire, login"] --> A["API facade"]
  A --> E["Event to Pub/Sub"]
  A --> S["Scoring request"]
  E --> F["Dataflow: streaming features"]
  F --> O["Online feature store"]
  O --> S
  S --> V["Vertex AI endpoint: fraud score and reason codes"]
  V --> D{"Decision policy"}
  D -->|"low risk"| P["Allow"]
  D -->|"medium risk"| C["Step-up authentication"]
  D -->|"high risk"| H["Hold and route to analyst queue"]
  V --> L["Decision log in BigQuery"]
  H --> L
  P --> L
```

Design points:

- **Latency budget.** Scoring must fit within about 150 ms at the 99th percentile so it does not slow member transactions (assumption A3). At about 1.5 million events per day the average is roughly 17 per second and a payday peak roughly 170 per second, which is modest for the platform. The harder problem is feature freshness, not throughput.
- **Fail-safe behavior.** If scoring is unavailable or slow, the decision policy falls back to the existing rules engine within a minute, instead of blocking members or allowing everything.
- **Interpretable models.** Gradient-boosted tree models on tabular features, with reason codes for each score so analysts and members' disputes can be handled.
- **Shadow mode first.** New models score live traffic without affecting outcomes, and are compared with the rules engine for several weeks before any enforcement, starting with low-risk actions.
- **Champion and challenger.** A new model must beat the current one on loss reduction and false-decline rate before replacing it.
- **Drift monitoring.** Track feature and prediction drift and alert when it passes thresholds.

### Data and analytics (TR6, BR9)

- **BigQuery** replaces the on-premises warehouse, with column-level security and data masking on sensitive fields, row-level security where needed, and **Dataplex** for catalog and lineage so every regulatory figure can be traced to its source.
- Regulatory reporting datasets use table snapshots so a filed report can be reproduced exactly later.
- Warehouse ETL is rewritten as BigQuery SQL and Dataflow, and run in parallel with the old warehouse until the reports match for at least two reporting cycles.
- Sensitive Data Protection discovers and classifies personal information.

### Documents (TR7)

- **Cloud Storage** in a US dual-region, with retention policies locked to prevent shortening, object holds for legal holds, object versioning, and customer-managed encryption keys.
- Document metadata in BigQuery, with access through the application tier and not directly by users.
- Optional later step: document processing for loan applications to cut manual keying, with the same controls.

### Disaster recovery and backup (TR8, BR2, BR5)

Closing the leased data center requires a new home for the core's replica and a cloud DR design for everything else.

| Tier | System | Strategy | RPO | RTO |
|---|---|---|---|---|
| 0 | Core banking | Replica in a certified colocation facility, tested failover, stand-in mode in the digital channel | 5 minutes | 4 hours |
| 1 | Digital banking | Two US regions in active/passive configuration, automated health checks and failover | Near zero (the core is the record) | 30 minutes |
| 1 | Fraud scoring | Rules engine fallback, regional redundancy | Not applicable | Fallback within 1 minute |
| 2 | Data warehouse | BigQuery with time travel and scheduled snapshots, cross-region copy of critical datasets | 24 hours | 24 hours |
| 2 | Documents | Dual-region storage with versioning and immutable backups | Near zero | 4 hours |
| 3 | Contact center tools | Human agents continue with reduced tooling | Best effort | 8 hours |

Backups use **Backup and DR Service** with immutable backup vaults so ransomware cannot delete them. Restore drills run quarterly, and a full failover test runs at least annually, with the results kept as audit evidence. The leased data center is closed only after the core failover test passes in the colocation facility.

### Member service and contact center (BR7)

- Contact center AI capabilities summarize calls and suggest next steps to agents. Product names change, so verify current options.
- Transcripts pass through Sensitive Data Protection to redact account numbers and other identifiers before storage or analysis.
- The assistant is **advisory**: a human agent approves any action on an account, and the assistant cannot move money or change member data.
- Model Armor screens prompts and responses, and authentication secrets are never sent to a model.

### Observability (TR11)

- SLOs for digital banking availability, API latency, fraud scoring latency, and fallback rate, with burn-rate alerts routed to an on-call tool and not email alone, as in the `gcp-observability-sre` repository.
- Synthetic checks that simulate logins and balance lookups, run more often around paydays and month-end.
- Dashboards for payday load, with runbooks linked from alerts.

### AI governance (BR9, TR12)

| Control | Approach |
|---|---|
| Model inventory | Every model recorded with owner, purpose, data, version, and risk tier |
| Validation | Independent validation before production and on a schedule afterward |
| Explainability | Feature attributions and reason codes for fraud and credit-related models, so adverse decisions can be explained |
| Fair lending testing | Disparate impact analysis before deployment and periodically afterward for credit-related models |
| Human oversight | Analysts review high-risk holds, and humans decide on adverse credit actions |
| Decision logging | Model version, input reference, score, reason codes, policy outcome, and any human override are logged for every automated decision |
| Change control | Models are promoted through the same pipeline and approval process as code |

## Well-Architected Framework mapping

| Pillar | How the design addresses it |
|---|---|
| Operational excellence | Infrastructure as code, CI/CD, SLOs, runbooks, tested DR |
| Security, privacy, and compliance | HSM-backed keys, US-only locations, VPC Service Controls, retention locks, continuous evidence |
| Reliability | Protected core, stand-in mode, diverse connectivity, tiered DR, fraud fallback |
| Performance optimization | Autoscaling digital tier, caching, low-latency feature serving |
| Cost optimization | Closing the second data center, autoscaling, committed use discounts, storage lifecycle, FinOps reviews |
| Sustainability | Autoscaling, consolidating data centers, efficient regions |
