# When a low score is not enough to extend a PM interval

## The management decision

A planner wants to free up maintenance capacity without increasing emergency work. A fixed calendar schedule can outlast the operating conditions that justified it. But a quiet work history can mean reliable equipment, low utilization, or missing records. The first decision is whether the evidence supports a schedule review.

**Recommendation for this demonstration:** leave schedules unchanged pending verification. Investigate the emergency event first, then repair the evidence gaps in batches. The report issued no Keep, Increase or Reduce recommendations.

## Scope and approach

The [public report](report/DynamicPMOptimizer-Public.pdf) covers 1,035 assets with 1,036 active asset plans. The selected range began on 1 January 2026 and ended on 1 January 2027. The run stopped at 20 December 2026. The observation period therefore falls short of the 365 days required for an extension.

The Maximo report joins assets and plans within each site. It links preventive orders by PM number and aggregates corrective and emergency activity at asset level. A rule assigns a review priority and a separate recommendation. The dashboard summarizes the population, while each detail row explains the first applicable reason. No machine learning or automatic write-back is involved.

## Evidence from the demo

| Signal | Observation | Interpretation |
|---|---:|---|
| PM completion | 0 of 1 issued | One order cannot establish fleet-wide compliance. |
| Corrective and emergency work | 3 CM and 1 EM | Check the underlying failure modes before attributing them to a PM task. |
| Full downtime coverage | 0 of 1,035 assets | Downtime and availability cannot be estimated reliably. |
| High / medium / low scores | 1 / 3 / 1,032 | Sparse records can suppress scores. |
| Recorded cost | Unavailable | The export cannot support a savings claim. |

The review reasons below were counted across all 33 detail pages. Each plan contributes one displayed reason. A plan may have additional issues.

| First reason | Plans | Share | Owner and first action |
|---|---:|---:|---|
| No linked completed PM | 985 | 95.08% | Planner checks generation history, plan links, completion dates and work order statuses. |
| Meter trigger or unsupported interval | 49 | 4.73% | Maximo analyst validates units, meter triggers and reading quality. |
| Multiple plans on one asset | 2 | 0.19% | Reliability engineer maps each task to its failure mode. |

## Three decisions in the weekly meeting

1. **R0001, high priority.** An emergency order contributes 40 points. The plan shows a three-month interval and no linked completion. Inspect the emergency diagnosis and the last service record. If a component outside the task scope failed, increasing task frequency may add cost without preventing recurrence.
2. **R0005, low priority.** An unfinished PM contributes 10 points. The asset has multiple plans. Identify which task generated the order and whether the two plans cover different components. Counting the same event against both plans would distort the review.
3. **R0007, zero points.** A zero-day frequency requires a meter or configuration check. Verify the trigger and usage readings before interpreting the calendar interval.

## Pilot and evaluation

| Period | Work | Evidence required |
|---|---|---|
| Days 1–30 | Select a site and comparable asset class. Reconcile PM generation, asset utilization, downtime and costs against source records. | Baseline by asset class and a signed list of valid status mappings. |
| Days 31–60 | Run in advisory mode. Have a planner and engineer independently classify a sample from each reason group. | Record agreement, overrides, rationale, owner and due date. |
| Days 61–90 | Review eligible trials against manufacturer limits, criticality and mandatory inspection requirements. | Approve only documented changes with a review date and rollback criteria. |
| After sufficient cycles | Compare with similar unchanged assets at comparable utilization. | Track emergency events, downtime, direct cost and task hours across full service cycles. |

A 90-day pilot can evaluate review quality. Longer intervals may require much longer observation to judge reliability. Pause a trial if a relevant failure recurs or an inspection finds unacceptable deterioration.

## Expected value and how to measure it

- **Planning capacity.** Compare median review minutes per plan before and after introducing the ranked list. Multiply time saved by plans reviewed to estimate hours released.
- **Data quality.** Track the fraction of active plans with verified service history and the fraction of assets with complete downtime records.
- **Reliability.** Compare emergency orders per 1,000 operating hours and downtime per 1,000 operating hours. Obtain validated operating hours separately.
- **Economics.** Compare avoided PM labor and material spend with incremental corrective work and implementation costs. Report a financial benefit only after reconciling actual postings. Do not count released staff hours twice.

The immediate deliverable is a prioritized review queue. The demo provides no measured reduction in cost, downtime or failures.
