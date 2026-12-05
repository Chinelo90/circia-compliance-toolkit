# 03 — CIRCIA Reporting Workflow

**Purpose:** A step-by-step workflow for meeting CIRCIA's reporting obligations on time. Assign the roles *before* an incident; during one, the clock is the enemy.

> Timelines reflect CIRCIA and CISA's rulemaking. Confirm against the current CISA rule at <https://www.cisa.gov/circia>.

---

## Assign these roles now (before any incident)

| Role | Named owner | Backup |
| --- | --- | --- |
| Incident lead (runs the response) | | |
| CIRCIA reporting owner (files with CISA) | | |
| Legal / counsel (reviews reportability) | | |
| Executive sign-off | | |

---

## The clocks

| Trigger | Deadline | Clock starts |
| --- | --- | --- |
| Covered substantial cyber incident | **72 hours** | When you *reasonably believe* the incident occurred |
| Ransom payment (ransomware) | **24 hours** | When the payment is made |
| Supplemental report | As material new info emerges | On discovery of new facts / on resolution |

---

## Workflow

### Step 1 — Detect and timestamp (Hour 0)
- [ ] Record detection time and believed-occurrence time (carry over from `02`).
- [ ] Open an incident record and assign the incident lead.

### Step 2 — Assess reportability (first hours)
- [ ] Run `02-substantial-incident-checklist.md`.
- [ ] If reportable or uncertain, notify the CIRCIA reporting owner and counsel immediately.
- [ ] Note which clock(s) apply (72-hour incident, 24-hour ransom payment, or both).

### Step 3 — Start the report draft in parallel (do not wait)
- [ ] Open `04-incident-report-template.md` and begin filling what is known.
- [ ] Do **not** delay filing to achieve completeness — CIRCIA anticipates evolving facts and provides for supplemental reports. File on time with what you have.

### Step 4 — Legal and confidentiality review (before filing)
- [ ] Counsel confirms reportability and reviews for:
  - [ ] Sensitive information to flag for CISA's disclosure protections (e.g., FOIA exemptions).
  - [ ] Cross-border conflicts if multinational (e.g., GDPR data-transfer tension with U.S. reporting).
  - [ ] Overlapping obligations triggered by the same incident (HIPAA, GLBA, state law, NYDFS).

### Step 5 — File with CISA (within the deadline)
- [ ] Submit the report through CISA's official channel.
- [ ] Record the submission date/time and any confirmation/reference number.
- [ ] If a ransom payment was made, confirm the **24-hour** payment report is filed (separately tracked).

### Step 6 — Open the retention record
- [ ] Create an entry in `05-records-retention-tracker.md`.
- [ ] Set the **2-year** retention review date from the most recent report date.

### Step 7 — Supplemental reporting (ongoing)
- [ ] File a supplemental report when material new facts emerge, when a ransom payment occurs after the initial report, or when the incident is resolved.
- [ ] Update the retention record's "most recent report date" each time — the 2-year clock resets to the latest report.

---

## Filing log

| Report | Type (initial / ransom / supplemental / resolution) | Date/time filed | CISA reference | Filed by |
| --- | --- | --- | --- | --- |
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
