# Engineering Metrics · DORA · SRE · Business Continuity

> **External-facing evidence register — 29 November 2026.** GitHub activity is not the same as deployment performance. This report separates observed repository data, illustrative targets, and unmeasured production outcomes. No private EPOC sources are disclosed.

## GitHub activity — verified repository sample

```mermaid
pie showData
    title Accessible repositories (n=51)
    "Public" : 41
    "Private" : 10
```

```mermaid
xychart-beta
    title "Commits by sampled repository (all authors, default branch)"
    x-axis ["Lakehouse", "AI-LLM", "Picking", "Portfolio", "RAG"]
    y-axis "Commits" 0 --> 40
    bar [38, 36, 22, 9, 3]
```

| Indicator | Observed snapshot | Evidence and qualification |
| --- | ---: | --- |
| Accessible repositories | **51** | 41 public, 10 private; includes forks |
| Sampled commits | **108** | Sum of five repository histories; **not** authored commits |
| `cloud-lakehouse-labs` | 38 commits | Repo-wide default-branch history |
| `Repo-AI-LLM-Solutions-Architect-Project` | 36 commits | Repo-wide default-branch history |
| `picking-route` | 22 commits | Fork/third-party attribution must remain visible |
| `portfolio` | 9 commits | Default branch before executive portfolio PR |
| `rag_basico` | 3 commits | Repo-wide default-branch history |
| Portfolio PRs | **1 open draft** | [Executive portfolio refresh #1](https://github.com/guillermo-gomez/portfolio/pull/1), **not merged** |
| `RAG_DeepSeek` | Empty repository | Not a demonstration of completed implementation |

**Do not conflate commits, PR activity, software deployments, individual authorship, quality, ROI or customer impact.** These observed counts cover a sample, not all 51 accessible repositories.

## DORA software delivery performance

| Metric | Definition | Verified production result |
| --- | --- | --- |
| **Deployment frequency** | Successful production deployments per service per period | **Not measured** |
| **Lead time for changes** | Commit-to-production interval, distribution / percentiles | **Not measured** |
| **Change failure rate** | Deployments resulting in production impairment, rollback or urgent fix / production deployments | **Not measured** |
| **Failed deployment recovery time** | Production deployment failure to service restoration | **Not measured** |
| **Deployment rework rate** | Deployments requiring unplanned corrective work / total deployments | **Not measured** |

To obtain credible results, join **commit SHA → PR → CI execution → deployment ID → production environment → incident and recovery record**. Compute by service and observation window; forks and tests in lab environments do not count as production deploys.

## SRE: SLI, SLO, SLA and error budgets

| Reliability area | Service-level indicator (SLI) | Potential service-level objective (SLO) | Actual performance |
| --- | --- | --- | --- |
| Availability | Healthy eligible minutes / eligible minutes | 99.9% / month — **illustrative** | **Not measured** |
| API success | Successful valid responses / eligible responses | 99.9% — **illustrative** | **Not measured** |
| Latency | p50 / p95 / p99 end-to-end time | Service-specific; establish from workload | **Not measured** |
| AI response quality | Valid evaluated responses / all evaluated responses | Evaluation-set dependent | **Not measured** |
| Finance agent controls | Human-approved sensitive actions / all sensitive writes | 100% approval **design target** | **Not measured** |
| Data freshness | Source event → validated reporting layer | Source-specific | **Not measured** |
| FinOps | Cost per completed agent task, tokens / successful run | Approved task unit-cost limit | **Not measured** |

**SLI:** observed indicator. **SLO:** internal reliability target. **SLA:** negotiated contractual commitment (not established by this GitHub portfolio). A chosen target is not proof of an achieved uptime.

### Availability target vs. permissible downtime — scenario only

```mermaid
xychart-beta
    title "Illustrative 30-day downtime budgets (minutes)"
    x-axis ["99.9%", "99.95%", "99.99%"]
    y-axis "Minutes" 0 --> 45
    bar [43.2, 21.6, 4.32]
```

| Hypothetical SLO | Error-budget minutes in 30 days |
| --- | ---: |
| 99.9% | 43.20 |
| 99.95% | 21.60 |
| 99.99% | 4.32 |

No numbers in the chart are claimed actual uptime, contracted SLA, or production SLO.

## RTO, RPO, DR / BCP readiness

| Control | Meaning | Required verification | Status |
| --- | --- | --- | --- |
| **RTO** | Business-approved maximum acceptable recovery elapsed time | Business impact analysis and timed restore exercises | **Not verified** |
| **RPO** | Business-approved maximum acceptable loss of recent data | Replication/backup age and recovered data consistency | **Not verified** |
| **MTTR** | Actual restoration duration per incident | Pager/event chronology with timestamps | **Not measured** |
| **Disaster Recovery (DR)** | Capability to recover critical services in a tested disruption scenario | Dependency order, failover/restore exercise, evidence, remediation | **Not verified** |
| **Business Continuity (BCP)** | Continuity of business functions during prolonged disruption | Business impact analysis, alternatives, simulations | **Not verified** |
| **High Availability (HA)** | Resilience and avoidance of single points of failure | Redundancy design, fault injection and failure-mode tests | **Not verified** |

### Evidence-driven monitoring sequence

```mermaid
flowchart TD
    A[Business services and impact analysis] --> B[SLIs, SLOs, RTO and RPO targets]
    B --> C[Telemetry and release identifiers]
    C --> D[Dashboards and alert thresholds]
    D --> E{Breach detected?}
    E -->|Yes| F[Incident response and approval]
    F --> G[Restore service and validate]
    G --> H[RCA / QRQC / PDCA]
    H --> B
    E -->|No| I[Continue monitoring]
```

**Publication rule:** Every realized KPI requires source, environment, measurement window, method, owner, sample count, run/release identifier, supporting evidence and permission to disclose. Lab/reference results and enterprise historical outcomes should be reported in separately labeled sections.

*This evidence register does not certify production-level SRE/DORA performance or client contract fulfillment.*
