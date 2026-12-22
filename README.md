# GCP Regulated Modernization Case Study: Larkspur Community Credit Union

![Google Cloud](https://img.shields.io/badge/Google%20Cloud-Regulated%20Modernization-4285F4?logo=googlecloud&logoColor=white)
![Type](https://img.shields.io/badge/type-architecture%20documentation-lightgrey)
![Scenario](https://img.shields.io/badge/scenario-fictional-orange)

A modernization design for **Larkspur Community Credit Union**, a fictional regional credit union that must close its disaster recovery data center in 24 months, stop its digital banking outages, replace overnight fraud detection with near-real-time scoring, and satisfy examiners on resilience and third-party risk, all **without putting its core banking system at risk**. The design covers hybrid connectivity, an API layer around a retained core, real-time fraud scoring with governed AI, a managed analytics platform, retention-controlled document storage, cloud-based disaster recovery, and an exit plan for the cloud provider itself.

> **About this repository.** Larkspur Community Credit Union is a fictional organization that I invented for this portfolio project. It is **not** an official Google exam case study and has no affiliation with Google. Any resemblance to a real organization is coincidental. I wrote the scenario in [docs/00-case-study.md](https://github.com/Zeusthe4/gcp-regulated-modernization-case-study/blob/docs/00-case-study/README.md) in the style of the exam case studies, then analyzed it as an architect would. The scenario states some facts and leaves others open on purpose, so every figure I added beyond those facts is a **labeled assumption** (see [docs/01-requirements-and-assumptions.md](https://github.com/Zeusthe4/gcp-regulated-modernization-case-study/blob/docs/01-requirements-and-assumptions/README.md)). Regulatory references are general and must be confirmed with compliance counsel. Product details were written in December 2026 and should be verified against current Google Cloud documentation.


---

## The scenario in brief

Larkspur serves about 450,000 members through 62 branches. Its core banking platform runs on a vendor-certified midrange system in an owned data center, with a slow-to-fail-over replica in a second, leased data center whose lease ends in 24 months. Online and mobile banking fails on paydays and at month-end. Fraud detection runs overnight on fixed rules while losses rise. Examiners have asked for better disaster recovery testing and clearer third-party risk and exit documentation. Leadership wants to modernize, but not at the expense of the core.

## Recommendation at a glance

| Area | Decision |
|---|---|
| Core banking | Retain the core and protect it behind an API layer, instead of migrating or replacing it now. Revisit at contract renewal using documented criteria |
| Core disaster recovery | Move the core's replica from the leased data center to a carrier-neutral colocation facility with Interconnect access, so the leased site can close |
| Connectivity | Redundant, diverse Interconnect paths with HA VPN as an emergency path, and Network Connectivity Center with SD-WAN to replace MPLS at 62 branches |
| API layer | Apigee in front of the core, with rate limiting, authentication, and a stand-in mode that keeps balances readable if the core is unavailable |
| Digital banking | Replatform the middleware to GKE with canary cutover by member cohort and zero-downtime releases |
| Fraud | Event streaming with Pub/Sub and Dataflow, interpretable models on Vertex AI, shadow mode before enforcement, and the existing rules engine kept as a fallback |
| Analytics | BigQuery with column-level security, Dataplex lineage, and parallel runs until regulatory reports match |
| Documents | Cloud Storage with locked retention policies, legal holds, and customer-managed keys |
| Security | Customer-managed keys backed by HSM, US-only locations, Access Transparency, VPC Service Controls, and continuous compliance evidence |
| Third-party risk | A documented exit plan, open data formats, portable workloads, and no multi-cloud for its own sake |
| AI governance | Model inventory, explainability, fair lending testing, human review, and full decision logging |

## Documents

| Document | What it covers |
|---|---|
| [00 The case study](https://github.com/Zeusthe4/gcp-regulated-modernization-case-study/blob/docs/00-case-study/README.md)| The fictional scenario, written in the style of the exam case studies |
| [01 Requirements and assumptions](https://github.com/Zeusthe4/gcp-regulated-modernization-case-study/tree/docs/01-requirements-and-assumptions) | Requirements with IDs, gaps, change windows, and my assumptions |
| [02 Current state](https://github.com/Zeusthe4/gcp-regulated-modernization-case-study/tree/docs/02-current-state) | Existing environment, pain points, and a diagram |
| [03 Target architecture](https://github.com/Zeusthe4/gcp-regulated-modernization-case-study/tree/docs/03-target-architecture) | Diagrams, service choices, recovery targets, AI governance, and Well-Architected mapping |
| [04 Migration plan](https://github.com/Zeusthe4/gcp-regulated-modernization-case-study/tree/docs/04-migration-plan) | Dispositions, phases, cutover patterns, validation, and rollback |
| [05 Security and compliance](https://github.com/Zeusthe4/gcp-regulated-modernization-case-study/tree/docs/05-security-compliance) | Regulatory alignment, controls, third-party risk and exit planning, and AI security |
| [06 Cost and risk](https://github.com/Zeusthe4/gcp-regulated-modernization-case-study/tree/docs/06-cost-and-risk) | Total cost of ownership model, KPIs, and risk register |
| [07 Design decisions](https://github.com/Zeusthe4/gcp-regulated-modernization-case-study/tree/docs/07-design-decisions) | Why each service was chosen over its alternatives, and the open core decision |

## Requirements traceability

| Requirement | Design element | Where |
|---|---|---|
| BR1 Digital banking availability | GKE, canary releases, stand-in mode, SLOs | docs/03 |
| BR2 Resilience, third-party risk, exit planning | DR design, exit plan, evidence pipeline | docs/03, docs/05 |
| BR3 Reduce fraud losses | Streaming features, Vertex AI scoring, shadow mode | docs/03 |
| BR4 Modernize without risking the core | Retain and encapsulate behind Apigee | docs/03, docs/07 |
| BR5 Close the DR data center | Core replica in colocation, cloud DR for everything else | docs/03, docs/04 |
| BR6 Faster feature delivery | CI/CD, blue/green, feature flags | docs/03, docs/04 |
| BR7 Better member service | Contact center assistant with human oversight | docs/03, docs/05 |
| BR8 Data protection and audit readiness | Controls, keys, continuous evidence | docs/05 |
| BR9 Responsible analytics | AI governance, explainability, fair lending testing | docs/03, docs/05 |
| TR1 Connectivity | Diverse Interconnect, HA VPN, SD-WAN | docs/03 |
| TR2 Protect the core with APIs | Apigee facade | docs/03 |
| TR3, TR4 Streaming and near-real-time fraud | Pub/Sub, Dataflow, Vertex AI | docs/03 |
| TR5 Digital banking platform | GKE with autoscaling and zero-downtime deploys | docs/03, docs/04 |
| TR6 Data warehouse | BigQuery with lineage and parallel runs | docs/03, docs/04 |
| TR7 Documents with retention | Locked retention, holds, CMEK | docs/03, docs/05 |
| TR8 Cloud disaster recovery | Backup and DR, two US regions, tested failover | docs/03 |
| TR9 Key control and US residency | Cloud KMS and HSM, location policy | docs/05 |
| TR10 Compliance as code | Terraform, policy checks, evidence collection | docs/05 |
| TR11 Observability | SLOs, burn-rate alerts, on-call | docs/03, docs/06 |
| TR12 AI governance | Inventory, validation, explainability, oversight | docs/03, docs/05 |

## Objective coverage

| Guide objective | Where it shows up |
|---|---|
| 1.1 Business requirements, workload disposition, KPIs, cost | docs/01, docs/04, docs/06 |
| 1.2 Technical requirements, HA, backup and recovery | docs/03 |
| 1.3 Network, storage, and compute design | docs/03, docs/07 |
| 1.4 Migration plan, license and financial impact | docs/04, docs/06 |
| 2.1 Hybrid networking | docs/03 |
| 3.1 and 3.2 Security, compliance, and securing AI | docs/05 |
| 4.1 and 4.2 DR, change management, CI/CD | docs/03, docs/04 |
| 6.2 Observability and alerting | docs/03, docs/06 |

## Notes on accuracy

Product capabilities, limits, and names change, and regulatory expectations depend on the institution's charter and examiners. Verify anything you rely on in current documentation and with compliance counsel. Prices are intentionally left out and replaced with a cost model to be filled from the Google Cloud Pricing Calculator on the date of use.

## License

Copyright (c) 2026 Brandon Mitchell. Released under the [MIT License](LICENSE).
