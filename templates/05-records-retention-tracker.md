# 05 — Records-Retention Tracker

**Purpose:** Track CIRCIA's data-retention obligation for each reported incident. Under CISA's rule, covered entities preserve records and data related to a reported cyber incident for a minimum period (the proposed rule set **2 years**).

> **Confirm the current figure.** Unlike the 72-hour and 24-hour reporting clocks (which are fixed in the CIRCIA statute), the retention period is set by CISA's rule and can change as the rule is finalized. Verify the current minimum against CISA before relying on the "2 years" used in this tracker.

> The retention clock begins on the date the entity reasonably believes the incident occurred **or** the date a ransom payment was made — **whichever comes first** — and runs at least the required minimum from the date of the **most recent** report (initial or supplemental). Each supplemental report extends the clock.

---

## How to use

1. Open a row the moment an incident is reported (Step 6 of the workflow).
2. Each time you file a supplemental report, update "Most recent report date" and recompute the review date.
3. Do not dispose of records before the review date, and confirm no litigation hold or other regime (HIPAA, GLBA, state law) requires longer retention.

---

## Retention log

| Incident ID | Retention-clock start (occurrence or payment, whichever first) | Most recent report date | Earliest disposal / review date (≥ 2 yrs from most recent report) | Records location | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- |
| | | | | | | ☐ Active hold ☐ Eligible for review |
| | | | | | | ☐ Active hold ☐ Eligible for review |
| | | | | | | ☐ Active hold ☐ Eligible for review |

## What to preserve (per incident)

- [ ] The incident report(s) filed with CISA and confirmation numbers
- [ ] The completed substantial-incident assessment (`02`) and reasoning
- [ ] Logs, forensic artifacts, and indicators of compromise
- [ ] Communications related to the incident and response
- [ ] Ransom-payment records, if any
- [ ] Mitigation and remediation documentation

## Retention cautions

- [ ] **Two years is a floor, not a ceiling.** Check whether an overlapping regime (HIPAA, GLBA, state law, NYDFS) or a litigation hold requires longer retention.
- [ ] **The clock resets with each supplemental report.** Always compute from the *most recent* report date.
- [ ] **Do not dispose on the review date automatically** — confirm no holds remain, then document the disposal decision.
