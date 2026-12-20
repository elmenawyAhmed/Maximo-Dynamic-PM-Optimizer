# How the report makes a recommendation

## Inputs

The original report uses an ASSET application selection, a start date, an end date and an optional site filter. It reads active plans attached directly to assets. Location-only PMs are outside this version.

| Source | Purpose |
|---|---|
| ASSET, LOCATIONS | Site, asset identity, operating status, priority and location |
| PM, PMMETER | Active plans, frequency, units and meter triggers |
| WORKORDER, WOSTATUS | Parent orders selected by report date and evidence of completion |
| ASSETSTATUS | Elapsed down-state hours clipped to the observation window |
| LABTRANS, MATUSETRANS | Direct labor and material postings aggregated separately by asset |

The completion rate divides completed linked orders by issued linked orders. It does not measure schedule adherence. Complete downtime coverage requires a known starting state and assumes subsequent changes were recorded. Posted amounts can include later transactions on selected orders. Costs exclude tools, services and task-level postings. Do not add asset totals across multiple plan rows or currencies.

## Score

Add 15 points per corrective order up to 45, 40 for any emergency order, 15 for at least 24 observed down hours, and 10 for any unfinished linked PM. Cap at 100. Low is 0–14, medium 15–39 and high 40–100. These configurable design assumptions prioritize investigation. They do not estimate failure probability.

## First matching rule wins

1. **Review PM Plan** for multiple plans, meter triggers, unsupported frequency, non-operating status, fewer than 90 days of observation, no completed PM or unfinished PM work.
2. **Reduce PM Interval** for at least one EM or three CM orders after the preceding checks. A shorter interval means more frequent work. Confirm the task can prevent the failure.
3. **Review PM Plan** for at least 24 hours down, two CM orders, unclassified non-PM work or incomplete downtime history.
4. For zero CM, zero EM and zero downtime, **Increase PM Interval** only with a known numerical priority above 2, at least 365 days, at least three completions and at least the estimated number of whole cycles. Otherwise review. Cycle estimates use 7 days per week, 30.44 per month and 365.25 per year.
5. **Keep Current PM** for remaining eligible plans.

Validate local priority direction, status synonyms and work types before use. In particular, the reduction rule precedes the downtime coverage check. Require independent engineering review for every proposed change.

## Hypothetical acceptance tests

Assume one operating asset per plan, a 30-day calendar interval, priority 4, 365 days, 12 of 12 PMs completed, full downtime coverage and no unclassified work unless stated otherwise.

| Scenario | Expected result |
|---|---|
| No events or downtime | Increase PM Interval |
| One corrective order and zero downtime | Keep Current PM |
| Three corrective orders and zero downtime | Reduce PM Interval |
| One emergency order but no completed PM | Review PM Plan |
| Zero events and missing downtime history | Review PM Plan |

These examples exercise the rules separately from the published demo results.
