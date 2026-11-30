# Customer Success AI Analytics Platform

---

## Project Overview

This project delivers a live Customer Success analytics platform that combines CRM health data from HubSpot with financial commitment-management data from Databricks into a single source of truth for Customer Success Managers (CSMs) and leadership.

The platform eliminates manual reporting by automatically identifying at-risk customers, tracking operational KPIs, monitoring commitment management metrics, and prioritizing daily customer outreach through an intelligent recommendation engine.

Built as a collection of live **Claude Cowork interactive artifacts**, the platform queries HubSpot MCP and Databricks Metric Views each time it is opened, ensuring every dashboard, chart, and recommendation reflects the most current data available rather than relying on exported reports.

---

## Business Problem

Customer Success teams previously relied on multiple systems to answer questions such as:

- Which customers are currently at risk?
- Which CSMs have overdue Quarterly Business Reviews (QBRs)?
- Which accounts have increasing unused commitment spend?
- Which customers have declining Reserved Instances and Savings Plans coverage?
- What should each CSM focus on today?

Answering these questions required manually combining CRM information with financial reporting, resulting in inconsistent reporting, duplicated effort, and slower decision-making.

This platform centralized those insights into a single interactive experience.

---

## Tech Stack Showcased

![Claude Cowork](https://img.shields.io/badge/Claude-Cowork-D97757?style=for-the-badge)
![Interactive Artifacts](https://img.shields.io/badge/Interactive-Artifacts-6C63FF?style=for-the-badge)
![HubSpot MCP](https://img.shields.io/badge/HubSpot-MCP-FF7A59?style=for-the-badge&logo=hubspot)
![Databricks](https://img.shields.io/badge/Databricks-FE492C?style=for-the-badge&logo=databricks)

---

## Data Sources

### HubSpot MCP

Customer Success and CRM data including:

- Customer Health Grades & Flags
- Customer Opportunity Segment
- Quarterly Business Review (QBR) History

### Databricks Metric Views

Operational and financial metrics including:

- Used Commitment Fees
- Unused Commitment Fees
- Historical Daily Billing Metrics
- Coverage Rate and Estimated Savings Rate (ESR)
- Revenue Metrics (MRR/ARR)

HubSpot customer records are joined to Databricks Metric Views at a client level via Claude Cowork, removing the need for over-engineering and allowing operational customer health metrics and financial commitment data to be analyzed together.

---

# Customer Health Dashboard

## Purpose

The Customer Health Dashboard provides Customer Success leadership with a single live view of customer health by combining HubSpot customer data with Databricks commitment-management metrics.

Rather than switching between multiple systems, users can analyze customer health, operational KPIs, commitment trends, and customer engagement from one centralized dashboard.

*Executive view of customer health, operational KPIs, and CSM performance.*
![Customer Health Artifact](assets/CustomerHealth1a.png)

---

## Key Features

The dashboard includes:

- Executive KPI Summary
- AI-generated Customer Health Insights
- Customer Health Grade Distribution
- Customer Success Manager Leaderboard
- Quarterly Business Review (QBR) Schedules
- Used & Unused Commitment Fee Trends
- At-Risk Customer Trends
- Interactive Customer Table
- Dark Mode / Light Mode Toggle
- Persistent Filter and Dashboard State Memory

---

## Artifact Workflow

1. Retrieve live customer health information through HubSpot MCP.
2. Query commitment management metrics from Databricks Metric Views.
3. Apply centralized filtering across every dashboard component.
4. Calculate customer health metrics and operational KPIs.
5. Generate historical trend visualizations.
6. Present insights through live Claude Cowork interactive artifacts.

---

### Historical Snapshot Engine

HubSpot MCP does not expose historical values for fields that are changed.

To overcome this limitation, I framed Claude to take daily snapshots of customer metrics as it is opened. These snapshots allow historical trends to be reconstructed over time while continuing to retrieve current customer information directly from HubSpot.

As additional snapshots accumulate, historical trend accuracy continually improves.

---

### Databricks Historical Trending

Unlike HubSpot, Databricks Metric Views provide complete historical billing data.

Commitment management trends are generated directly from Databricks, allowing accurate daily historical reporting without relying on locally stored snapshots. Because the dashboard queries Databricks each time it loads, these visualizations remain synchronized with the latest available financial data.

---

# Daily CSM Priority Rubric

## Purpose

The Daily CSM Priority Rubric provides Customer Success Managers with a prioritized list of customer accounts requiring immediate attention.

Rather than relying on manual review or individual judgment, the rubric evaluates every customer using standardized business rules and recommends the highest-impact actions for the day.

Every recommendation is generated directly from live HubSpot data, with data issues being quantified by the points they result in, gamifying the process and ensuring CSM's have full visibility into task impact.

The artifact is built to accurately respond to user prompts and queries so there is no wait time for responding to user questions. If a user does not understand a metric or what drives it, all they need to do is ask the artifact via chat.

*Prioritized daily work queue for Customer Success Managers.*
![Daily CSM Priority Rubric Artifact](assets/CSMPriorityRubric2a.png)

---

## Artifact Workflow

1. Select a Customer Success Manager.
2. Retrieve that manager's active customer accounts from HubSpot.
3. Evaluate customer health, business flags, and account attributes.
4. Rank accounts according to business priority.
5. Display actionable recommendations with estimated health impact.
6. Allow filtering by Customer Segment, Grade, Priority, Customer Flag, or Customer Name.

---

## Prioritization Logic

Accounts are ranked using four sequential rules:

1. Customer Segment
2. Health Grade (Worst → Best)
3. Business Priority Flags
4. Annual Recurring Revenue (ARR)

Each recommendation includes:

- Recommended Action
- Business Priority
- Estimated Health Impact
- Customer Flags

---

## Example Recommended Actions

- Schedule Quarterly Business Review (QBR)
- Schedule Customer Meeting
- Assign Customer Success Manager
- Update Renewal Date
- Improve Reserved Instances and Savings Plans Coverage
- Review ESR

---

# Measuring Impact

## Did the outreach work?

Because the Historical Snapshot Engine records each customer's health grade every day, the platform can compare an account's grade before and after a CSM acts on a recommendation. We tested this with a pilot group of 75 accounts.

## Results

| Outcome | Accounts | Share |
|---|---|---|
| Grade rose from at-risk (D/F) to healthy (A/B) | 63 | 84% |
| Stable, preferred low-touch reporting only | 10 | 13% |
| Churned during the test period | 2 | 3% |

Simply reaching out at the right time, to the right accounts, moved the large majority of at-risk customers back to healthy.

## What we learned

Not every customer wants more contact. About one in eight pilot accounts saw the most value in our cloud spend visibility reports and preferred to be left alone on a customer service level. That response pointed to a better design where I started to segment accounts by engagement preference. High-touch outreach only goes to customers that find the value in it, and low-touch customers receive automated reporting access and full account autonomy instead.

## How it was measured

1. The Priority Rubric flags at-risk accounts and recommends an action.
2. The CSM completes the outreach, and the action is logged in HubSpot.
3. The snapshot engine captures each account's health grade before and after outreach.
4. Grade changes and churn are compared across the pilot group.

## Limitations and next steps

These results are observational. Accounts were not randomly assigned to receive outreach, so some improvement may come from other factors. A natural next step is a holdout group, specifically targeted to a blend of high-touch and low-touch customers where we withhold outreach from a small set of at-risk accounts to measure the true effect of reaching out. 
The process was then published to the rest of the customer base on a schedule to limit any issues from snowballing and avoid overstressing CSM bandwidth.

---

## Business Impact

The Customer Success Analytics Platform provides:

- A single source of truth for Customer Success reporting
- Live customer health reporting powered by HubSpot MCP and Databricks
- Automated prioritization of customer outreach
- Consistent customer health scoring across Customer Success teams
- Integrated CRM and financial commitment analytics
- Faster identification of customer risk
- Improved Quarterly Business Review tracking
- Executive visibility into operational KPIs and customer health
- Elimination of manual spreadsheet reporting
- Interactive, filterable dashboards that always reflect current operational data
- CSM's can interact through Claude for immediate assistance and analytics
