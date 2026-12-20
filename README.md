# 02. Current state

## Existing environment

| Area | Today | Source |
|---|---|---|
| Core banking | Vendor core on a certified midrange platform in the owned data center. Replica in the leased data center with slow, partly tested failover | Case study |
| Digital banking | Third-party app and custom middleware on VMs with fixed capacity | Case study |
| Card processing | Third-party processor | Case study |
| Data warehouse | About 25 TB on-premises with nightly ETL, feeding regulatory and business reports | Case study |
| Fraud | Rules-based engine run as an overnight batch | Case study |
| Documents | About 120 TB of imaging with long retention needs | Case study |
| Contact center | On-premises telephony and several separate screens per agent | Case study |
| Network | MPLS to the data centers and 62 branches | Case study |
| Identity | Active Directory for employees, third-party service for members | Case study |
| Monitoring | Legacy tools with email alerts | Case study |
| Cloud | Small experimental environment only | Case study |

```mermaid
flowchart LR
  subgraph DC1["Primary data center (owned)"]
    CORE["Core banking platform"]
    DIG["Digital banking: vendor app and middleware on VMs"]
    DW["Data warehouse and nightly ETL"]
    FR["Overnight rules-based fraud engine"]
    IMG["Document imaging: 120 TB"]
    TEL["Contact center telephony"]
  end
  subgraph DC2["Secondary data center (leased, DR)"]
    DR["Core and application replicas, slow failover"]
  end
  BR["62 branches over MPLS"]
  CARD["Third-party card processor"]
  REG["Regulatory reports"]

  CORE --> DIG
  CORE --> DW
  DW --> REG
  CORE --> FR
  CORE -.->|"replication"| DR
  BR --> DC1
  CARD --> CORE
```

## Pain points

| Pain point | Evidence | Impact |
|---|---|---|
| Fixed capacity for digital banking | Three significant outages in a year, mostly on paydays and month-end | Member trust and call volume (BR1) |
| Slow, partly tested disaster recovery | Replica failover is slow and tests are partial | Examiner observations and real risk (BR2) |
| Overnight fraud detection | Batch rules reviewed the next day | Losses occur before detection (BR3) |
| Second data center lease | Lease ends in 24 months | Forces a decision on DR (BR5) |
| Document retention burden | 120 TB with long retention and legal holds | Storage cost and audit risk |
| Manual audit evidence | Evidence assembled before audits | Effort and gaps (BR8) |
| Contact center fragmentation | Several screens per agent | Slower service (BR7) |
| Weak alerting | Email alerts to a small team | Slow detection of problems |
