# POC Benchmark Document Template

Use this skeleton when generating a platform migration or compute/object benchmark report. Replace bracketed placeholders and remove any section that has no real data.

```markdown
# [Migration / Platform] POC Benchmark: [Scope]

**Audience:** Analytics & Data Engineering | **Baseline:** [Legacy System] | **Data Volume:** [e.g., 50M rows / 18 GB Parquet]

## 1. Executive Verdict

- **Default Stack:** [Recommended Pipeline + Object + Compute for 80% of workloads].
- **Speed Delta:** [e.g., 4.2x faster than legacy baseline on daily batch].
- **Cost Delta:** [e.g., 62% lower compute cost than All-Purpose interactive clusters].
- **Avoid:** [Single biggest cost or maintenance anti-pattern found in testing].

## 2. Decision Tree: When to Use What

```mermaid
flowchart LR
    W["Incoming Workload"] --> Q1{"Incremental or Full Batch?"}
    Q1 -->|Incremental| ST["Streaming Table\n(Lakeflow Serverless)"]
    Q1 -->|Full Batch| Q2{"Downstream BI or Heavy ETL?"}
    Q2 -->|BI / Reporting| MV["Materialized View\n(Serverless SQL)"]
    Q2 -->|Heavy Transform| DT["Managed Delta Table\n(Jobs Compute)"]
```

## 3. Speed & Cost Benchmark

| Pipeline Pattern | Object Type | Compute Tier | Runtime (min) | Units (DBU) | Est. Cost / Run | Cold Start | Ops Effort |
| :--- | :--- | :--- | ---: | ---: | ---: | :--- | :--- |
| Baseline | Permanent Dataset | Legacy Server | 48.0 | — | Fixed Lic. | 0s | High |
| Pattern A | Managed Delta Table | Jobs Compute | 8.5 | 4.2 | \$1.26 | ~3.5m | Medium |
| Pattern B | Materialized View | Serverless SQL | 4.2 | 3.1 | \$2.17 | <5s | Low |

```mermaid
xychart-beta
    title "End-to-End Runtime by Pattern (Minutes - Lower is Better)"
    x-axis ["Legacy", "Jobs + Delta", "Serverless + MV"]
    y-axis "Minutes" 0 --> 55
    bar [48.0, 8.5, 4.2]
```

- **Takeaway 1:** [Explain the largest speed or cost driver without repeating raw table numbers.]
- **Takeaway 2:** [Call out cold-start or idle-time sensitivity.]
- **Takeaway 3:** [Note scaling threshold where the winner changes.]

> [!WARNING]
> [Optional — max 1 callout in entire doc. Reserve strictly for a costly production trap.]

## 4. Object Mechanics & Legacy Mapping

| Legacy Construct | Target Equivalent | Behavioral Difference / Gotcha |
| :--- | :--- | :--- |
| [e.g., SAS WORK table] | Temporary View / CTE | [e.g., Lazy-evaluated; no disk I/O unless cached] |
| [e.g., SAS Permanent Table] | Managed Delta Table | [e.g., ACID transactions + time travel; needs OPTIMIZE/Liquid Clustering] |

## 5. Appendix: Test Harness & References

- **Pricing Basis:** [List rate vs. enterprise discount; mark illustrative if synthetic].
- **Cluster Specs:** [Exact instance types, autoscaling bounds, Photon on/off].

| Artifact | Purpose | Path / Link |
| :--- | :--- | :--- |
| Benchmark Script A | Jobs Compute ETL run | `notebooks/01_jobs_delta.py` |
```
