# Outcome Roadmap & Trade-off Memo

## 1. Trade-off memo

Pilot capacity is one cross-functional team of ten. Mobile engineering protects the offline capture slice and reserves contingency for data integrity. Avoid making a separate foreman application a prerequisite for validation.

| Three rocks | Linked outcome | Why this quarter |
|---|---|---|
| Simplify the daily log from 14 required fields to 4 at capture | KR1 | Reduce effort at shift close. Project, work area, status and short note are captured or confirmed at entry. Enterprise-only fields still pass existing validations through defaults or assigned office completion. |
| Offline-first mobile reporting, limited to daily logs | KR2 | Queue a report on site, issue one receipt after sync and make status legible. A narrow workflow tests the adoption thesis before funding a broader mobile build. |
| Photo markup and annotation on field reports | KR3 | Let the foreman point to the problem on the photo, so the office can act without another message. Keep the pilot to one annotation and one linked work item. |

| Three hard nos | Opportunity and trade-off |
|---|---|
| Executive dashboard with custom KPIs | Two renewals are at risk. Use current reports for those meetings. A bespoke visualization does not improve input coverage. Revisit after the week-12 field gate and verified reporting gaps. |
| Automated compliance checklist generator | Three enterprise customers asked. Maintain contractually required controls. Explore a manual checklist or capped prototype with Platform. An open-ended generator would consume scarce engineers. |
| Time tracking | Three prospects want it. It adds a payroll-adjacent workflow before the daily log has won habitual use. Sales should record deal impact and revisit at the next portfolio review. |

## 2. Outcome roadmap

| Horizon | Outcome / bet | Owning teams | Success signal |
|---|---|---|---|
| Now (0–3 months) | We bet four-field entry will increase repeat field use for foremen. We bet offline capture will deliver reports to the office the same day. We bet linked photo annotations will reduce clarification calls. | PM 1 + UX for entry. Mobile + Platform for sync. UX + customer success for evidence. | KR1 55%, KR2 75%, KR3 95% by week 12, with intact enterprise records. |
| Next (3–6 months) | Replicate on a second cohort after the first gate. Test a schedule-change alert only after enough crews use the app for an alert to change behavior. | Customer success + PM 1 for replication. PM 1 + Platform for alerts. | Repeat KR1 ≥55% on the new cohort, and a proposed 15-point increase in acknowledged changes within one shift against a holdout. |
| Later (6–12 months) | Test mid-market expansion once implementation cost and repeat use are predictable. Explore a dedicated foreman app only if research finds repeat barriers the existing mobile entry cannot resolve. | PM 2 + customer success for expansion. PM 1 + UX for the app hypothesis. | A positive contribution per account and a repeatable onboarding playbook. For a separate app, a measured ≥10-point adoption advantage in a prototype test. Unfunded options. |

## 3. Backlog audit

Impact measures contribution to the field OKRs. Effort includes design, engineering and implementation. A contractual defect follows its service owner even if its strategic impact score is low.

| Quadrant | All 14 course backlog items, by original number |
|---|---|
| Do now · high impact, low effort | 4 simplify daily log, 2 photo markup (thin pilot slice). |
| Plan carefully · high impact, high effort | 1 offline-first, 7 separate foreman app (broader overlapping alternative; defer). |
| Fill gaps · low impact, low effort relative to field OKRs | 6 weather in scheduling, 11 schedule-change notifications, 8 repair Procore transfer for two clients (route immediately to enterprise service ownership and triage severity). |
| Avoid or defer · low impact, high effort | 3 multi-project dashboard data migration, 5 automated checklist generator, 9 AI-assisted RFI drafting, 10 custom KPI dashboard, 12 time tracking, 13 broad web refresh, 14 subcontractor portal. |

**Stress test:** Doubling the estimate for offline sync calls for a smaller capture surface: one report type on already provisioned sites. Dropping offline entirely would make the pilot a test of network quality. First cut extra annotation tools, then delay alerts. Keep reliable sync and basic evidence in scope.
