# Dynamic PM Optimizer

**IBM Maximo 7.6 · Eclipse BIRT · DB2 · JavaScript**

Should a maintenance planner extend a preventive maintenance interval when few failures appear in the history? In this demo, 1,032 plans scored low, yet **none of the 1,036 plans had enough evidence for an interval change**.

[Read the case study](Case-Study.md) · [Download the 34-page report](report/DynamicPMOptimizer-Public.pdf) · [Inspect the decision rules](Rules.md)

> Demo data only. The report uses explicit business rules and never edits PM records. The numbers cannot establish equipment reliability or financial savings.

## Executive dashboard

[![Demo report covering 1,035 assets and 1,036 active plans](images/summary.png)](images/summary.png)

## What a planner sees

The first row has an emergency order and a high score. Its missing PM history explains why the planner should investigate before changing the interval.

<details>
<summary>Open the plan review table</summary>

[![Anonymized plan review table](images/details.png)](images/details.png)

</details>

The public PDF preserves the dashboard and all plan results. The detail pages use new row numbers and summarize fields that were unavailable throughout. Branded templates, connections and internal identifiers are excluded.
