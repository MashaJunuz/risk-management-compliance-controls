# Risk and control review methodology

## Risk assessment

1. Define the process and its objectives. Describe each potential event, its possible consequences and accountable risk owner.
2. Rate inherent likelihood and impact before considering controls. Use the workbook's illustrative 1–5 definitions consistently.
3. Identify existing controls and evaluate the available evidence. Rate residual likelihood and impact separately after considering their effectiveness.
4. Calculate each score using likelihood × impact. Identify the severity band and appropriate response.
5. Document an action, responsible owner and next review date. Refer unresolved high and critical risks to the appropriate management decision-maker according to the organization's approved risk governance.

A numerical score is a prioritization aid, not a decision to accept risk. Review the underlying impact and likelihood, including risks with severe impact but low likelihood. The portfolio's example scoring bands are illustrative and can be adapted with appropriate approval.

## Internal controls testing

| Stage | What to document |
| --- | --- |
| Scope | Control objective, process, risk, control owner and testing period |
| Design review | Does the described control address the identified risk? |
| Test plan | Population, sampling rationale, criteria, evidence source and reviewer |
| Test execution | Test date, work performed, sample evidence, exceptions and result |
| Remediation | Root-cause investigation, corrective action, owner and due date |
| Closure | Evidence of implementation and independent follow-up where appropriate |
| Reporting | Passed and failed tests, overdue reviews, open/late actions and data-quality exceptions |

Use synthetic identifiers in portfolio demonstrations. Do not copy customer information, account numbers or confidential working papers into a public repository.

## Dashboard definitions

- **Test pass rate:** Passed / (passed + failed), for completed assessable tests. When no tests have been completed, the rate is not applicable.
- **Overdue test:** Valid control without completed test date/result whose due date is before the selected reporting date. Due today is not overdue.
- **Not due:** Untested control with a due date on or after the reporting date.
- **Late completion:** Completed test date after its scheduled test due date.
- **Overdue remediation:** Failed test with a valid action deadline before the reporting date, with no closure date.
- **Open remediation:** Failed test with complete action details, no closure date, and an action deadline on or after the reporting date.
- **Closed remediation:** Failed test with a valid closure date recorded. The original failed result remains visible.
- **Check action:** Valid failed test but a missing or inconsistent remediation action, deadline or closure date; remains included in failed test counts and is separately flagged.
- **Records needing correction:** Duplicate IDs, missing IDs, incomplete or invalid tests, and failed tests needing action details. Review these flags before interpreting KPIs.

The current snapshot expects test and closure dates to be on or before the editable reporting date. Moving the date backward can flag records with future completions, so preserve dated copies for historical review.

## Validation performed

The native Excel workbooks were recalculation-tested by changing residual likelihood, clearing or invalidating ratings, introducing duplicate IDs, completing remediation, clearing an action deadline, and advancing the reporting date. Independent counts and heatmap reconciliation were checked. Saved workbooks reopened without cached formula errors, and validation rules, conditional formatting and the native compliance chart were inspected. Desktop Excel was not available for a separate interactive test.

This is generic, illustrative management reporting and does not establish legal or regulatory compliance.
