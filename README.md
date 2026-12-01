# Customer Success AI Analytics Platform

A live Customer Success, Sales, and Finance analytics platform built on Claude, HubSpot MCP, and Databricks, with three AI agents that diagnose issues, fix routine problems on their own, and escalate larger issues to the right person.

---

## Results at a Glance

| Outcome | Before | After |
|---|---|---|
| CFO monthly audit of sales, savings, and commissions | Two weeks of manual work every month | Eliminated, reviews run automatically in the background |
| Customer health diagnosis | Days, one customer at a time | The whole portfolio in minutes |
| Sales plan for a customer | Days of reconciling SQL tables with HubSpot | Drafted on demand in minutes, in a standard format |
| Outreach pilot (75 test accounts) | At-risk D and F health grades | **63 accounts (84%) rose to A and B**, only 2 churned |

**Users:** the Customer Success team of 8, 6 to 8 managers, the CFO, the sales team, and several engineers. The Databricks pipelines and metric views behind it powered self-serve analytics for the whole company.

---

## Tech Stack Showcased

![Claude Cowork](https://img.shields.io/badge/Claude-Cowork-D97757?style=for-the-badge)
![Claude Agents](https://img.shields.io/badge/Claude-Agents-D97757?style=for-the-badge)
![HubSpot MCP](https://img.shields.io/badge/HubSpot-MCP-FF7A59?style=for-the-badge&logo=hubspot)
![Databricks](https://img.shields.io/badge/Databricks-FE492C?style=for-the-badge&logo=databricks)
![Google Drive](https://img.shields.io/badge/Google%20Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)

---

## The AI Agents

Three Claude agents worked on live data from HubSpot, Databricks, and Google Drive. Each could be triggered from a chat and also ran on an automated schedule. Routine problems were fixed automatically. Anything needing human judgment was escalated to the person who owned it.

| Agent | What it did on its own | What it escalated, and to whom | Impact |
|---|---|---|---|
| **CFO Audit Agent** | Reviewed every sale monthly, checked commitment burndown and realized savings against what was sold, calculated sales commissions, and traced variances back through the data to find the root cause | Variances, with the root-cause diagnosis, to the CFO | Eliminated a two-week monthly manual process for commission and board revenue reviews |
| **CS Health Checker** | Ran health checks across every customer, followed up automatically with low-touch customers who wanted warnings and cautions, and fixed missing data between HubSpot and Databricks | QBRs, sales recommendation meetings, and at-risk accounts, to the assigned CS or sales owner | Portfolio-wide health checks in minutes instead of days |
| **Sales Recommendation Agent** | Built savings plan recommendations from Databricks and HubSpot data, checked them against savings plan and ticket summaries in Google Drive, and drafted a standardized sales plan from the rep's dropdown selections | Final plans went to the sales rep to review and offer | Sales plans in minutes instead of days, with no data engineer needed |

### How the agents decided what to fix versus escalate

- **Fixed automatically:** missing or mismatched data between HubSpot and Databricks, and routine warnings for low-touch customers.
- **Escalated to a person:** anything involving a customer conversation, money, or judgment, such as QBRs, sales meetings, at-risk accounts, and audit variances.
- **Why:** fixing data is low risk and easy to verify, while customer and financial decisions need a human owner. Every escalation went to a named person with the diagnosis attached, so they could act right away.

The sales recommendation agent launched as a prototype with the sales team and was being refined from their feedback when my role ended.

---

## Measuring Impact

The Historical Snapshot Engine records each customer's health grade every day, so the platform can compare an account before and after outreach. We tested this with a pilot group of 75 accounts.

| Outcome | Accounts | Share |
|---|---|---|
| Grade rose from at-risk (D/F) to healthy (A/B) | 63 | 84% |
| Stable, preferred low-touch reporting only | 10 | 13% |
| Churned during the test period | 2 | 3% |

**What we learned:** not every customer wants more contact. About one in eight accounts mainly valued our cloud spend visibility reports and preferred to be left alone. That led to segmenting accounts by engagement preference, so high-touch outreach goes where it helps and low-touch customers get automated reports and warnings instead, which the CS Health Checker then handled.

**How it was measured:**

1. The Priority Rubric flags at-risk accounts and recommends an action.
2. The CSM completes the outreach, and the action is logged in HubSpot.
3. The snapshot engine captures each account's health grade before and after.
4. Grade changes and churn are compared across the pilot group.

**Limitations and next steps:** these results are observational. Accounts were not randomly assigned to receive outreach, so some improvement may come from other factors. A natural next step is a holdout group, where a small random set of at-risk accounts gets no outreach, to measure the true effect.

---

## Business Problem

Customer Success, Sales, and Finance relied on multiple systems to answer questions such as:

- Which customers are currently at risk?
- Which CSMs have overdue Quarterly Business Reviews (QBRs)?
- Which accounts have increasing unused commitment spend?
- Which customers have declining Reserved Instances and Savings Plans coverage?
- What should each CSM focus on today?
- Do realized savings and commissions match what was sold?

Answering these required manually combining CRM information with financial reporting, which led to inconsistent reports, duplicated effort, and slow decisions. This platform brought those answers into one place and automated the work behind them.

---

## Data Sources

### HubSpot MCP
- Customer health grades and flags
- Customer opportunity segment
- QBR history
- Reported sales

### Databricks Metric Views
- Used and unused commitment fees
- Historical daily billing metrics
- Coverage rate and Estimated Savings Rate (ESR)
- Revenue metrics (MRR/ARR)

### Google Drive
- Savings plan summaries
- Sales ticket summaries

HubSpot customer records are joined to Databricks metric views at the client level, so customer health and financial commitment data can be analyzed together without extra engineering.

---

## Customer Health Dashboard

A single live view of customer health for Customer Success leadership, combining HubSpot customer data with Databricks commitment metrics.

*Executive view of customer health, operational KPIs, and CSM performance.*
![Customer Health Artifact](assets/CustomerHealth1a.png)

**Includes:** executive KPI summary, AI-generated health insights, health grade distribution, CSM leaderboard, QBR schedules, used and unused commitment fee trends, at-risk customer trends, an interactive customer table, dark and light mode, and saved filters.

### Historical Snapshot Engine
HubSpot doesn't keep the history of fields that change. To fix that, the platform takes a daily snapshot of customer metrics, so health trends reflect real history instead of today's values. Commitment trends come straight from Databricks, which keeps full billing history.

---

## Daily CSM Priority Rubric

A ranked list of the accounts each CSM should act on today, generated from live HubSpot data. Every recommendation shows its estimated health impact in points, which turns data cleanup into a clear, measurable task. Users can ask the artifact directly in chat what a metric means or what drives it.

*Prioritized daily work queue for Customer Success Managers.*
![Daily CSM Priority Rubric Artifact](assets/CSMPriorityRubric2a.png)

### Prioritization logic
Accounts are ranked by four rules in order:
1. Customer segment
2. Health grade (worst to best)
3. Business priority flags
4. Annual Recurring Revenue (ARR)

The ranking criteria were defined with the CS team, based on what actually signaled risk to them, and later became the basis for grading the agents' recommendations.

### Example recommended actions
- Schedule a QBR
- Schedule a customer meeting
- Assign a Customer Success Manager
- Update the renewal date
- Improve Reserved Instances and Savings Plans coverage
- Review ESR

---

## Business Impact

- One source of truth for Customer Success, Sales, and Finance reporting
- AI agents that fix routine data issues and escalate the rest to the right owner
- Two weeks a month of manual CFO audit work eliminated
- Portfolio-wide customer health checks in minutes instead of days
- Standardized sales plans in minutes instead of days
- 84% of at-risk pilot accounts recovered to healthy grades after outreach
- Consistent health scoring across the CS team
- Interactive dashboards that always reflect current data
