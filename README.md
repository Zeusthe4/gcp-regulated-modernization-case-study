# 05. Security and compliance

> Regulatory references in this document are general. Confirm current requirements for the institution's charter and examiners with compliance counsel.

## Principles

1. Least privilege and separation of duties.
2. Member data stays in the US and under controls the credit union can show.
3. No long-lived credentials.
4. Guardrails and evidence as code.
5. Every automated decision that affects a member can be explained and audited.
6. Assume the provider could be unavailable, and plan the exit before it is needed.

## Regulatory context

| Area | What it means for the design |
|---|---|
| Safeguards for member financial data | Documented security program, risk assessment, access controls, encryption, monitoring, and vendor oversight |
| Supervisory guidance on IT, outsourcing, and third-party risk | Due diligence, contract terms, ongoing monitoring, concentration risk analysis, and exit planning |
| Credit union supervisory rules on security programs and incident reporting | A tested incident response plan with short regulatory notification timelines. Verify current requirements |
| Card industry data security standard | Keep card data out of Larkspur systems where possible. Tokenization and processor-held data shrink the scope |
| Fair lending and adverse action requirements | Credit-related models must be explainable, tested for disparate impact, and give reasons for adverse actions |
| State privacy and breach laws | Data inventory, retention, deletion processes, and breach notification procedures |

## Controls by area

| Area | Control | Purpose |
|---|---|---|
| Resource hierarchy | Folders and projects separating production, non-production, networking, logging, and keys | Contain blast radius and separate duties |
| Organization policy | US-only resource locations, no service account keys, no external IPs by default, uniform bucket-level access, restricted services | Prevent common misconfigurations |
| Workforce identity | Active Directory synchronized to Cloud Identity, MFA, short sessions, groups for roles | Consistent authentication and auditing |
| Privileged access | Just-in-time elevation with approval and time limits using Privileged Access Manager or an existing tool, with break-glass accounts monitored | Limit standing admin rights |
| Workload identity | Dedicated service accounts, Workload Identity on GKE, Workload Identity Federation for external CI | No keys to leak |
| Network | Private Google Access, Private Service Connect, hierarchical firewall policies, Cloud Armor on public endpoints, no public path to the core | Keep sensitive traffic private |
| Perimeter | VPC Service Controls around BigQuery, Cloud Storage, Vertex AI, and key management | Reduce data exfiltration risk |
| Encryption keys | Cloud KMS with HSM-protected keys for member data, separate key administrators, rotation, and consideration of external key management if policy requires keys outside Google | Credit union control over keys |
| Provider access | Access Transparency and Access Approval, which require an eligible support package (verify) | Visibility and approval of provider staff access |
| Sensitive data | Sensitive Data Protection to find and mask personal data in the warehouse, documents, transcripts, and logs | Privacy compliance |
| Documents | Locked retention policies, legal holds, versioning, CMEK | Tamper-evident retention |
| Secrets | Secret Manager and workload identity | No secrets in code |
| Supply chain | Image scanning, signed images, Binary Authorization on production | Only trusted images run |
| Logging and audit | Admin Activity and Data Access logs on sensitive services, immutable central log bucket, long retention | Evidence for investigations and examiners |
| Posture management | Security Command Center findings and compliance views, Cloud Asset Inventory exports, policy-as-code checks in the pipeline | Continuous evidence and early drift detection |
| Backups | Immutable backup vaults with enforced retention | Ransomware resilience |
| Incident response | Playbooks with regulatory notification steps, quarterly exercises including a ransomware scenario | Meet notification windows |

## Third-party risk and exit plan

| Element | Approach |
|---|---|
| Due diligence | Review Google Cloud's audit reports and certifications, assess control inheritance, and document the results for the board and examiners |
| Contract terms | Audit and examiner access rights, data location commitments, incident notification duties, subcontractor transparency, and exit assistance |
| Concentration risk | Keep the core outside public cloud, use multiple regions and diverse connectivity, and document dependencies on other third parties |
| Portability | Terraform for infrastructure, Kubernetes for workloads, open data formats such as Parquet and standard database exports, and documented API contracts |
| Exit plan | Written steps, owners, timelines, and data export procedures for leaving Google Cloud, tested by a periodic exit exercise that restores a representative workload elsewhere |
| Stressed exit | A shorter plan for an abrupt loss of service, relying on the colocation core, stand-in mode, and backups held in a separate location |

The design deliberately does not adopt multi-cloud for its own sake, because it adds cost and complexity. It relies on portability and a tested exit plan, and revisits the decision if examiners or the board require active multi-provider operation.

## Securing the AI layer

| Risk | Mitigation |
|---|---|
| Unfair outcomes in credit-related models | Fair lending testing before and after deployment, interpretable models, documented rationale for features, and human decision on adverse actions |
| Unexplainable fraud holds | Reason codes with every score, analyst tools showing the top contributing factors, and a documented dispute process |
| False declines harming members | Staged enforcement, monitoring of false-decline rate, and rapid rollback to the rules engine |
| Data leakage through the call center assistant | Redaction before storage and analysis, no authentication secrets in prompts, Model Armor screening, and per-agent access checks on retrieved records |
| Prompt injection or manipulation | Input screening, restricted tools, and an assistant that can only suggest, not act |
| Model drift or silent degradation | Drift monitoring, scheduled revalidation, and alerts when performance drops |
| Tampering with models or pipelines | Restricted deployment permissions, signed artifacts, and the same change control as application code |
| Lack of an audit trail | Immutable decision logs with model version, inputs reference, score, reasons, policy outcome, and human overrides |

## Audit and evidence

- Evidence is collected continuously: infrastructure code history, policy check results, posture reports, access reviews, DR test reports, and model validation reports are stored in a controlled evidence location.
- Quarterly access reviews and annual policy reviews are tracked to completion.
- Each major control is mapped to the requirement it satisfies so an examiner can follow the chain.

## Shared responsibility

Google secures the underlying infrastructure and the managed services. Larkspur remains responsible for identity, configuration, data classification, application security, model risk, vendor oversight, and regulatory obligations. This design assigns each control above to an owner.
