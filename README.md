# 07. Design decisions

A record of the main decisions, the alternatives considered, and what would make me revisit each one.

| # | Decision | Alternatives considered | Why this choice | Trade-off accepted | Revisit when |
|---|---|---|---|---|---|
| 1 | Retain the core and encapsulate it with an API layer | Rehost the core in the cloud, replace the core now | The core is vendor-certified and the member-impact risk is highest there. Encapsulation delivers most of the benefit without touching it | The core stays on a legacy platform, and the integration layer adds a dependency | At contract renewal, using the criteria below |
| 2 | Move the core DR replica to a certified colocation facility | Keep the leased data center, run core DR in the cloud | Allows the lease to end while staying within vendor support | Colocation cost and an additional facility to manage | The vendor certifies a cloud-hosted replica |
| 3 | Apigee as the API facade | A custom gateway, direct exposure of vendor interfaces | Provides quotas, authentication, analytics, and policy without custom code, and shields the core from spikes | Licensing cost and another platform to operate | API needs are small enough for a simpler gateway |
| 4 | Stand-in mode with a read-only cache | Treat core outages as total digital outages | Turns a core outage into a partial one and improves member experience | Stale-balance risk during outages | Compliance or fraud concerns rule out any stale display |
| 5 | Pub/Sub and Dataflow for event streaming | A self-managed Kafka cluster | Managed, scales with payday peaks, and has low operations burden | Different semantics from Kafka and skills to build | Existing Kafka investment or ecosystem needs emerge |
| 6 | GKE for custom digital middleware, Cloud Run for new stateless services | Cloud Run for everything, VMs | Existing container-style workloads and portability for the exit plan, with simpler serverless for new services | Cluster operations overhead | Middleware is simple enough for Cloud Run |
| 7 | Interpretable tabular models with reason codes for fraud and credit-related decisions | Deep neural networks, vendor black-box scoring | Explainability and fair lending requirements, and easier analyst trust | Possibly lower accuracy than complex models | Complex models show a material gain that can still be explained and tested |
| 8 | Shadow mode and staged enforcement for fraud | Direct cutover to real-time blocking | Limits member harm from false declines and builds evidence for validation | Slower benefit realization | Not expected |
| 9 | Keep the rules engine as the fraud fallback | Retire it immediately | Fail-safe behavior if scoring is unavailable | Maintaining two systems for a while | The new system proves reliable over time |
| 10 | BigQuery with Dataplex lineage and parallel runs | Lift the warehouse to VMs, Cloud SQL | Managed scale and traceability for regulatory reporting | Cost control discipline and ETL rewrite effort | Query costs outgrow expectations |
| 11 | Cloud Storage with locked retention and legal holds | File shares, a third-party archive | Tamper-evident retention and lower cost | Locked policies are hard to undo, so validate before locking | Retention rules change |
| 12 | Cloud KMS with HSM-protected keys | Google-managed keys, external key management for everything | Meets key control expectations with manageable complexity | Operational overhead for key management | Policy or examiners require keys outside Google |
| 13 | Access Transparency and Access Approval | No visibility into provider access | Visibility and control over provider staff access, which examiners value | Support package cost | Not expected |
| 14 | Two US regions in active/passive for non-core workloads | Active/active, single region | Meets recovery targets at lower complexity and cost | Failover has a short gap | Targets tighten for a tier |
| 15 | Diverse Interconnect paths with HA VPN as an emergency path | A single provider, VPN only | Avoids a single point of failure to the core | Higher connectivity cost | Usage or SLA needs change |
| 16 | A tested exit plan and portability, not multi-cloud | Active multi-cloud | Addresses examiner concerns at far lower cost and complexity | Not active redundancy across providers | Examiners or the board require multi-provider operation |
| 17 | Canary cutover of digital banking by member cohort | Big-bang cutover over a weekend | Limits exposure and allows measured rollback | Longer timeline and temporary double running | Not expected for a member-facing channel |
| 18 | Terraform, policy-as-code, and continuous evidence | Manual configuration and assembled evidence | Repeatable controls and audit-ready evidence | Learning curve | Not expected |
| 19 | AI assistant is advisory, with human approval | Autonomous actions by the assistant | Member protection and regulatory comfort | Less automation | Strong evidence and controls justify limited autonomy |

## Open decision: core banking strategy at renewal

The vendor contract renews in 36 months. The decision should be made around month 20 using explicit criteria.

| Option | Strengths | Weaknesses |
|---|---|---|
| Stay on the current platform with a new term | Lowest immediate risk and cost | Ongoing legacy constraints and platform aging |
| Move to a vendor-hosted or cloud-certified edition of the same core | Familiar functions with a modern hosting model | Depends on vendor roadmap and may increase lock-in |
| Replace with a cloud-native core | Greatest long-term flexibility | Highest cost, risk, and disruption, and a long timeline |

Criteria: member impact risk, vendor roadmap and certification, total cost of ownership, regulatory view, API layer readiness, staff capability, and the exit plan's ability to cover the new arrangement.

## Future improvements

- Move the contact center telephony to a cloud-based platform once the AI assistant is proven.
- Add document processing for loan applications, with the same controls.
- Expand real-time scoring to additional use cases, such as account takeover and early delinquency signals, with full model governance.
- Add multi-burn-rate SLO alerts and synthetic monitoring across all member journeys.
- Run an annual exit exercise and publish the results to the board.
