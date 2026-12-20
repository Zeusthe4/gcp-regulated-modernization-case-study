# 00. Larkspur Community Credit Union: the case study

> This is a fictional scenario that I wrote for this project. It is not an official Google case study.

## Company overview

Larkspur Community Credit Union is a member-owned financial institution in the US Midwest. It serves about 450,000 members through 62 branches, a contact center of about 150 agents, and online and mobile banking used regularly by roughly 250,000 members. It has about 2,200 employees. It is regulated by federal and state authorities and is examined regularly.

## Solution concept

Larkspur runs from two data centers: one it owns and one it leases as a disaster recovery site. The lease on the second site ends in 24 months. Digital banking has suffered three significant outages in the past year, mostly on paydays and at month-end. Fraud losses are rising, and the current fraud engine applies fixed rules in an overnight batch. Examiners have asked for more rigorous disaster recovery testing and clearer documentation of third-party risk, including how Larkspur would exit a provider. Larkspur wants to use Google Cloud to modernize its member experience, strengthen its resilience, improve fraud detection, and close the leased data center, while keeping its core banking system safe.

## Existing technical environment

- **Core banking.** A vendor-supplied core runs on a midrange platform that the vendor certifies only for specific configurations. It is the system of record for accounts and transactions. The vendor contract renews in 36 months. The core is replicated to the leased data center, but failover is slow and has only been partially tested.
- **Digital banking.** A third-party online and mobile banking application plus custom middleware, all on virtual machines in the owned data center. Member-facing capacity is fixed, so it struggles under payday and month-end load.
- **Card processing.** Handled by a third-party processor. Larkspur does not store full card numbers.
- **Data warehouse.** About 25 TB in an on-premises relational warehouse, fed by nightly ETL jobs. It produces regulatory reports and business reports.
- **Fraud detection.** A rules-based engine that scores activity overnight. Analysts review alerts the next day.
- **Document imaging.** About 120 TB of loan documents, check images, and statements, with retention requirements of up to ten years and a need for tamper-evident storage and legal holds.
- **Contact center.** On-premises telephony, with agents using several separate screens to find member information.
- **Network.** MPLS links connect the data centers and all 62 branches.
- **Identity.** On-premises Active Directory for employees, and a third-party service for member sign-in.
- **Monitoring.** A mix of legacy tools, with alerts by email to a small operations team.
- **Cloud footprint.** A small Google Cloud environment used by the data team for experiments, with no production workloads.

## Business requirements

- Improve digital banking availability, especially on paydays and at month-end.
- Meet regulators' expectations for operational resilience, third-party risk management, and exit planning.
- Reduce fraud losses through faster detection without increasing false declines for members.
- Modernize without putting the core banking system at risk.
- Close the leased data center when its lease ends, and lower infrastructure and disaster recovery costs.
- Ship new member features weekly instead of quarterly.
- Improve member service, including in the contact center, using AI while protecting member data.
- Protect member data and remain audit-ready for examinations, financial audits, and card industry assessments.
- Use analytics responsibly, including explainable decisions and fair treatment of members.

## Technical requirements

- Provide private, resilient connectivity among the data centers, the 62 branches, and Google Cloud.
- Expose core banking functions through secure, rate-limited APIs without modifying the core.
- Stream transaction and login events for real-time analysis.
- Replace overnight fraud scoring with near-real-time scoring that does not slow member transactions.
- Move the digital banking platform to a scalable platform with zero-downtime deployments.
- Move the data warehouse to a managed platform while keeping regulatory reports accurate and traceable.
- Store document images in tamper-evident storage with retention controls and legal hold support.
- Use the cloud for disaster recovery with tested recovery objectives for each tier of system.
- Give Larkspur control over encryption keys and keep member data in US regions.
- Collect compliance evidence continuously instead of assembling it before each audit.
- Centralize monitoring with service level objectives and alerts that reach an on-call rota.
- Govern AI models with an inventory, validation, explainability for credit and fraud decisions, and human oversight.

## Executive statement

"Our members trust us with their paychecks and their savings. They do not care how modern our technology is; they care that it works on the first of the month. I want a plan that makes digital banking dependable, helps us catch fraud sooner, and gives our examiners confidence, without betting the core of the credit union on a risky move. And I want to know how we would leave any provider we choose, before we choose it."
