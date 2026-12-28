# Technology Project Governance & Risk Dashboard

**Risk register, controls, actions and an executive go-live recommendation for an enterprise platform rollout**

Portfolio case study · Power BI · Excel · Technology Risk / GRC

> **Simulated case study.** The organisation, people and figures are fictional. It does not represent employment experience.

> **Key insight:** Controls cut exposure on 5 of 9 risks, but the 4 risks still at critical (16/25) are exactly where mitigation is not yet implemented or depends on the vendor. The recommendation is a **conditional go-live**, not a green light.

![Executive risk dashboard](assets/executive-dashboard.png)

---

## The Scenario

A UAE organisation is replacing email and manual processes across IT, HR, Finance and Operations with one enterprise service-management platform. As integration, UAT and security testing progress, new risks and issues surface: a mismatched HR data feed, a Finance approval defect, a departing vendor engineer, SLA breaches and a budget request that exceeds contingency.

**The question management needs answered:** is the platform ready for production, and what has to happen first?

## My Role

Acting as a **Technology Governance / PMO Risk Analyst**, I:

- Separated current issues from future risks and wrote structured cause → event → impact risk statements
- Scored inherent and residual exposure (Likelihood × Impact, out of 25) and set escalation thresholds
- Assigned risk owners and action owners, and mapped 12 controls to the risks they protect
- Tracked mitigation actions, change requests and control effectiveness
- Built the Power BI dashboard and a one-page management report with a go-live recommendation

## What I Built

| Artefact | Contents |
|---|---|
| **Risk Register** | 9 risks with cause, event, impact, inherent and residual scores, treatment and escalation |
| **Issue Log** | 7 issues (5 open, 2 closed) with owner, priority and action |
| **Controls Library** | 12 preventive and detective controls with evidence and effectiveness rating |
| **Action Tracker** | 10 mitigation actions with owner, priority and status |
| **Change & Escalation Log** | 3 change requests, including an AED 85,000 budget request |
| **KPI Dataset** | 9 governance KPIs with targets and RAG status |
| **Power BI Dashboard** | Executive view plus risk detail and open management actions |
| **Management Report** | One-page status report with decisions required and go-live conditions |

## Findings

- **7 of 9 risks remain active, 4 at critical residual exposure:** HR integration readiness for UAT, additional vendor cost, key-person dependency and vendor SLA performance.
- **Controls are working where they exist.** The Finance workflow defect dropped from 20 to 5 after the fix and regression testing; excessive admin access dropped from 12 to 4 after an access review.
- **Budget pressure is concrete.** The vendor needs AED 85,000 of extra work against AED 70,000 of remaining contingency, a gap of AED 15,000.
- **Vendor dependency is the common thread.** Three of the four critical risks sit with the vendor: cost, people and support.

## Recommendation

**Conditional go-live.** Proceed to production only when:

- The employee-data retention policy is approved or the residual risk is formally accepted
- The remaining medium penetration-test finding has an owner and a deadline
- The HR employee-ID mapping is fixed and retested before UAT
- Management explicitly accepts the remaining residual exposure

![Risk detail and open management actions](assets/risk-detail-actions.png)

## Management Report

A one-page brief written for the project sponsor: status, top risks, progress, decisions required and the go-live position.

<a href="reports/Management_Risk_Report.pdf"><img src="assets/management-report.png" width="600" alt="Management risk report" /></a>

## Skills Demonstrated

Risk Assessment · Risk Registers · Controls & Assurance · Issue Management · Change Control · Vendor Management · Go-Live Readiness · KPI Design · Power BI · Executive Reporting

## Files

| File | Contents |
|---|---|
| `Technology_Project_Governance_Risk_Dashboard.pbix` | Power BI report |
| `Technology_Project_Governance_Risk_Dashboard.pdf` | Static export of the dashboard |
| `Governance_Risk_Data.xlsx` | Risk register, issues, controls, actions, changes and KPIs |
| `reports/Management_Risk_Report.pdf` | One-page management report |

Open the `.pbix` in Power BI Desktop (free, Windows), or view the PDF export.

## License

MIT. See [LICENSE](LICENSE).
