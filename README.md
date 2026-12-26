# Risk Management, Compliance & Internal Controls

**Professional portfolio project | Banking operations · Operational risk · Control assurance · Compliance monitoring**

This self-directed case study demonstrates how a financial services operations team could identify and prioritize risks, assess control performance and monitor corrective actions using practical Excel templates. All records, control outcomes, dates and evidence references are **fictional**. The project is not a real audit, regulatory assessment, or statement about any employer or bank.

## Download the Excel templates

| Workbook | Features | Download |
| --- | --- | --- |
| Operational Risk Register | Inherent and residual risk scores, four severity bands, a live 5×5 heatmap, ownership, mitigation actions and review dates | [Operational_Risk_Register.xlsx](workbooks/Operational_Risk_Register.xlsx?raw=true) |
| Compliance & Controls Dashboard | Test schedule, pass/fail results, evidence references, overdue tests, remediation closure, live KPI summary and column chart | [Compliance_Controls_Dashboard.xlsx](workbooks/Compliance_Controls_Dashboard.xlsx?raw=true) |

Download and open in Microsoft Excel. Each workbook contains 12 fictional example records and 12 unused prepared rows, with formulas, validations and conditional formatting. Replace or add records in the yellow input cells. No macros or external data connections are required.

## 1. Operational risk register

![Operational risk dashboard with residual likelihood and impact heatmap](previews/risk-heatmap.png)

Each risk has an owner, process, risk description, inherent likelihood and impact, residual likelihood and impact, response and next review date. The risk score is likelihood × impact (each rated 1–5). Residual assessment represents the risk remaining after controls, based on the reviewer’s separate ratings.

| Residual score | Tier | Illustrative response |
| --- | --- | --- |
| 1–4 | Low | Routine monitoring |
| 5–9 | Moderate | Assign and monitor an action |
| 10–16 | High | Prioritize mitigation and owner review |
| 17–25 | Critical | Escalate promptly for management decision |

The dashboard automatically counts valid risk records at each likelihood/impact intersection, with cell colors representing severity, not the number of records. In the example, 12 risks consist of **1 critical, 5 high, 4 moderate and 2 low** risks. Invalid or duplicate records are flagged and excluded from scoring and heatmap totals. The scoring guide explains the illustrative scale; it is not a prescribed regulatory risk matrix.

**Tabs:** Dashboard, Risk Register, Scoring Guide.

## 2. Compliance and internal controls dashboard

![Control monitoring dashboard with test result counts, remediation status and native Excel chart](previews/compliance-dashboard.png)

The editable reporting date is 26 December 2026 in the example. Test status and action status are calculated from test deadlines, actual test dates, results, evidence references, action deadlines and closure dates.

| Sample metric | Result |
| --- | ---: |
| Assessable controls | 12 |
| Tests passed | 5 |
| Tests failed | 3 |
| Overdue tests | 2 |
| Tests not yet due | 2 |
| Pass rate (completed tests only) | 62.5% |
| Overdue remediation | 1 |
| Open remediation, not overdue | 1 |
| Closed remediation | 1 |
| Tests completed late | 2 |

A pass rate measures test outcomes among completed assessable tests, not overall regulatory compliance. Failed tests remain visible even if remediation information is missing; the record receives a Check action flag. Incomplete test records are flagged separately and excluded from the test counts.

**Tabs:** Dashboard, Control Testing, Guide.

## 3. Management interpretation

The sample critical risk concerns delayed financial crime alert review. A reasonable illustrative management response is to review queue aging, confirm ownership and capacity, and assess the effectiveness of corrective actions. The control tracker independently identifies overdue access and reconciliation reviews, with one overdue remediation action. The objective is to document evidence, prioritize exceptions and follow up on resolution rather than assume that all processes are effective.

## Using the workbooks

1. Download a clean copy of each file.
2. On Risk Register, enter unique risk IDs and valid whole-number ratings (1–5). Check the residual tier and heatmap.
3. On the compliance workbook Dashboard, set the reporting date. On Control Testing, enter control IDs, owners and test due dates. Record an actual test date, result and evidence reference only after testing.
4. For failed tests, enter a corrective action and due date. Record the closure date after completion. Review the dashboard as data changes.
5. Check every flagged record and coverage reconciliation before drawing conclusions. Use the prepared 24 rows or deliberately extend formulas, validation, conditional formatting and dashboard ranges when expanding the workbook.
6. For scenario testing, increase a residual likelihood rating, change a control result, or record a remediation closure, then observe the dashboard changes.

The two workbooks are independent examples, without live links between them. The control workbook is a current reporting snapshot, not a historical archive; retain dated copies for historical reporting.

## Supporting resources

- [Risk and control review methodology](docs/risk-and-control-review.md)
- [Illustrative KYC and AML process assessment](docs/kyc-aml-assessment.md)
- [Operational incident record template](templates/incident-record.md)

## Skills demonstrated

Operational risk assessment · Risk scoring and visualization · Internal controls testing · Compliance monitoring · KYC/AML process awareness · Exception tracking · Remediation management · Excel formulas and dashboards · Governance reporting

## Related portfolio projects

[Project Management Toolkit](https://github.com/MashaJunuz/project-management-toolkit) · [Banking Operations & Process Improvement](https://github.com/MashaJunuz/banking-operations-improvement) · [Digital Banking Transformation](https://github.com/MashaJunuz/digital-banking-transformation) · [Business Performance & KPI Dashboard](https://github.com/MashaJunuz/business-performance-dashboard)
