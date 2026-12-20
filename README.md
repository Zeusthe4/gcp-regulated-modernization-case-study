# 01. Requirements, change windows, and assumptions

The scenario is in [00-case-study.md](https://github.com/Zeusthe4/gcp-regulated-modernization-case-study/tree/docs/00-case-study) This document gives each requirement an ID so the design can be traced back to it.

## Business requirements

| ID | Requirement (summarized) |
|---|---|
| BR1 | Improve digital banking availability on paydays and at month-end |
| BR2 | Meet expectations for resilience, third-party risk management, and exit planning |
| BR3 | Reduce fraud losses without raising false declines |
| BR4 | Modernize without putting the core banking system at risk |
| BR5 | Close the leased data center at lease end and lower infrastructure and DR cost |
| BR6 | Deliver new member features weekly |
| BR7 | Improve member service, including AI assistance, while protecting data |
| BR8 | Protect member data and stay audit-ready |
| BR9 | Use analytics responsibly, with explainable and fair decisions |

## Technical requirements

| ID | Requirement (summarized) |
|---|---|
| TR1 | Private, resilient connectivity among data centers, branches, and Google Cloud |
| TR2 | Expose core functions through secure, rate-limited APIs without modifying the core |
| TR3 | Stream transaction and login events in real time |
| TR4 | Replace overnight fraud scoring with near-real-time scoring |
| TR5 | Move digital banking to a scalable platform with zero-downtime deployments |
| TR6 | Move the data warehouse to a managed platform with accurate, traceable regulatory reports |
| TR7 | Tamper-evident document storage with retention controls and legal holds |
| TR8 | Cloud-based disaster recovery with tested objectives per tier |
| TR9 | Member-controlled encryption keys and US data residency |
| TR10 | Continuous compliance evidence collection |
| TR11 | Central monitoring with SLOs and on-call alerting |
| TR12 | AI governance with inventory, validation, explainability, and human oversight |

## Change windows

Change windows matter as much as technical choices. No production cutover happens:

- On the last three business days or first two business days of any month
- On common paydays (the 1st and 15th) and the business days before them
- During the two weeks around a regulatory examination or annual audit
- During the final two weeks of the year

## What the scenario leaves open

- Real transaction volumes and the load profile on paydays
- Whether the core vendor will certify a replica in a colocation facility, and what integration options it offers
- The regulators' specific expectations for this institution
- Existing recovery objectives and the results of past DR tests
- Existing model governance practices
- Budget figures

## Assumptions used in this design

These are illustrative and would be confirmed in a real engagement.

| ID | Assumption | Why it matters |
|---|---|---|
| A1 | A carrier-neutral colocation facility in the region offers Dedicated Interconnect, and the core vendor will certify a replica there | Makes the DR data center closure possible |
| A2 | About 1.5 million scorable events per day (transfers, ACH, wires, logins), with payday peaks about 10 times the average | Sizes streaming and scoring |
| A3 | The scoring latency budget is 150 ms at the 99th percentile | Shapes the fraud architecture |
| A4 | Primary US region is us-central1 and secondary is us-east1 (placeholders) | Drives DR and storage location choices |
| A5 | Recovery targets are tiered (see docs/03): core 4 hours, digital banking 30 minutes, fraud scoring fallback within 1 minute, warehouse 24 hours | Drives DR design |
| A6 | The core vendor provides an integration layer (APIs or message interfaces) that an API facade can use | Makes retain-and-encapsulate feasible |
| A7 | Card data is handled by the processor, so the cardholder data environment is small | Limits PCI scope |
| A8 | Examiners expect advance engagement on material outsourcing and a tested exit plan | Drives governance work in phase 0 |
| A9 | The IT team is strong in VMware and Windows and new to Kubernetes and infrastructure as code | Drives training |
| A10 | Basic model governance exists but has never covered real-time models | Drives AI governance work |
| A11 | Fair lending and adverse action requirements apply to credit-related models | Drives explainability and testing |
| A12 | Dedicated and Partner Interconnect options can be combined for path diversity | Drives the connectivity design |
| A13 | No cost baseline exists, so savings targets are set after a 60-day measurement | Avoids inventing savings numbers |

## Questions I would ask the client

1. What did the last DR test actually prove, and what was skipped?
2. Which examiner observations are open, and what evidence would close them?
3. What does the core vendor support, in writing, for replicas, APIs, and cloud connectivity?
4. What happens operationally during a payday outage, and which failure modes hurt members most?
5. How are fraud losses split between card, ACH, wire, and account takeover?
6. Which credit and fraud models exist today, and who validates them?
7. What would the board accept as an exit plan for a cloud provider?
