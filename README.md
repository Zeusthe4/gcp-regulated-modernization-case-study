# 04. Migration plan

## Approach

Modernize around the core and not through it. Move workloads in an order that builds trust: foundation and governance first, then lower-risk data workloads, then the member-facing platform, then fraud and AI, and finally the DR relocation that allows the second data center to close. Every phase has a gate and a rollback plan. Change windows (see docs/01) apply throughout.

## Workload disposition

| Workload | Disposition | Rationale |
|---|---|---|
| Core banking platform | Retain and encapsulate | The vendor certifies specific platforms and the risk of moving is high. Protect it behind APIs and revisit at contract renewal |
| Core DR replica | Relocate to a certified colocation facility | Allows the leased data center to close while keeping the core off public cloud |
| Third-party digital banking app | Rehost if certified, otherwise retain until replaced | Vendor support constrains the options |
| Custom digital middleware | Replatform to GKE | Gains autoscaling and zero-downtime releases |
| API layer | Build new with Apigee | Protects the core and enables new features |
| Data warehouse and ETL | Replatform to BigQuery and Dataflow | Managed scaling, lineage, and security |
| Overnight fraud engine | Augment, then partly replace | Keep as fallback while real-time scoring proves itself |
| Document imaging | Rehost the data to Cloud Storage | Retention controls, lower cost, and durability |
| Contact center telephony | Retain now, evaluate later | Telephony risk is high and the AI assistant does not require moving it first |
| Active Directory | Retain and extend with directory sync | Employees keep one identity |
| Backups | Replace with Backup and DR Service | Immutable and tested |
| Monitoring | Replace with Cloud Monitoring and SLOs | Better alerting |

## Phases

Durations are planning estimates, in months from the program start (the lease ends at month 24).

| Phase | Goal | Main activities | Exit criteria | Rollback |
|---|---|---|---|---|
| 0. Governance and assessment (months 1 to 3) | Know the estate and bring examiners along | Third-party risk assessment of Google Cloud, draft exit plan, examiner engagement, data classification, discovery and dependency mapping, vendor certification letters for the core and digital app | Risk assessment approved, examiner briefing done, vendor positions in writing, inventory complete | Nothing to roll back |
| 1. Foundation and connectivity (months 2 to 6) | Secure landing zone | Terraform landing zone, org policies, KMS and HSM keys, identity, logging with immutable sinks, Interconnect and VPN, evidence pipeline, a pilot workload | Controls verified, failover between paths tested, evidence collected automatically | Disable new routes, keep on-premises paths |
| 2. Data and documents (months 5 to 10) | Warehouse and archive in the cloud | Copy documents, rebuild ETL, parallel run of warehouse and regulatory reports, non-core backups to Backup and DR | Documents validated, regulatory reports match for two cycles, retention policies locked after validation | Keep using the on-premises warehouse and archive |
| 3. API layer and digital banking (months 8 to 16) | Dependable member channel | Apigee facade, stand-in mode, middleware on GKE, shadow traffic, cohort-based cutover, load tests at 3 times payday peak | Two payday cycles with targets met at each cohort stage, rollback rehearsed | Route members back to the legacy platform at the load balancer |
| 4. Fraud, AI, and service (months 12 to 18) | Real-time risk decisions and agent assistance | Event streaming, features, model training, shadow mode, staged enforcement, model governance, contact center pilot | Shadow results beat the rules engine, fair lending tests passed, validation signed off, pilot controls verified | Switch back to the rules engine, disable the assistant |
| 5. DR relocation and closure (months 16 to 24) | Close the second data center | Install core replica in colocation, replicate, run failover tests, cloud DR drills for other tiers, decommission, optimize | Core failover test passed with evidence, cloud DR drills met targets, leased site emptied before lease end | Keep the leased site under a short extension until tests pass |

Checkpoint at month 20: review the core banking strategy options and decide what to do at renewal (see docs/07).

## Transfer sizing

Transfer time depends on capacity and realistic utilization:

```
transfer time = data size in bits / (link speed in bits per second x utilization)
```

Assume bulk copies use half of one 10 Gbps circuit (5 Gbps) at 70 percent efficiency, which is 3.5 Gbps effective.

| Dataset | Size | Time at 3.5 Gbps | Time at 0.7 Gbps (a 1 Gbps link at 70 percent) |
|---|---|---|---|
| Document images | 120 TB (about 9.6 x 10^14 bits) | About 3 days | About 16 days |
| Data warehouse | 25 TB (about 2 x 10^14 bits) | About 16 hours | About 3.3 days |

Bandwidth is not the constraint for this migration. The constraints are validation, regulatory sign-off, parallel runs, and change windows. That is the point of recording the math: it shows where the effort really goes.

## Cutover patterns

### Digital banking: canary by member cohort

1. **Shadow.** Copy live read traffic to the new platform and compare responses.
2. **Staff and friendly cohort.** Employees and volunteer members first.
3. **Percentage rollout.** 1 percent, 5 percent, 25 percent, then 100 percent of members, each held through at least one payday unless metrics are clean for a full week.
4. **Rollback.** Move traffic back at the load balancer in minutes.
5. **Legacy retained.** Keep the old platform available for two pay cycles after 100 percent.

### Data warehouse: parallel run

Run both warehouses and compare regulatory reports and key business reports each cycle. Investigate every difference. Switch only after two consecutive clean cycles, and keep the old warehouse read-only for a defined period.

### Fraud: shadow, then staged enforcement

1. Score in shadow mode and measure what the model would have done.
2. Enforce on low-risk actions first, for example step-up authentication.
3. Enable holds for high-risk actions with analyst review capacity confirmed.
4. Always keep the rules engine as the fallback path.

### Core DR relocation: test before closing

Install and synchronize the replica in the colocation facility, then run a failover test with real members' traffic routed through stand-in mode. The leased data center is only decommissioned after a passed test with evidence. A short lease extension is negotiated in advance as insurance.

## Validation

- Compare record counts, balances, and checksums between source and destination for every data migration.
- Reconcile regulatory reports line by line during parallel runs.
- Load test the digital platform at three times the payday peak, including a stand-in mode test.
- Measure fraud model precision, recall, false-decline rate, and latency in shadow mode.
- Test restore from immutable backups, and test full failover for each DR tier.
- Run penetration tests and a control review before each go-live.

## Governance and examiner engagement

- Brief examiners before material outsourcing decisions and share the exit plan.
- Document due diligence on Google Cloud using its compliance reports, and keep contractual terms for audit rights, data location, incident notification, and exit assistance on file.
- Keep a regulatory change log of every material cutover, with approvals and test evidence.

## Licensing and financial impact

- Review vendor terms for the core, the digital banking app, and the card processor interfaces for any restrictions on cloud connectivity or replicas.
- Check licensing for databases and other software that may change when moved.
- Plan the shift from capital to operating expense, align hardware depreciation with decommission dates, and check termination terms on the leased site and carrier circuits.

## People and change management

- Train staff on Kubernetes, infrastructure as code, and SRE practices before phase 3, and pair them with experienced engineers.
- Name an executive sponsor, a migration lead, and a risk and compliance lead, and hold a weekly review.
- Update incident and DR runbooks before each cutover, and run tabletop exercises with the operations and member service teams.
- Brief branch and contact center staff before each member-facing change so they can handle questions.
