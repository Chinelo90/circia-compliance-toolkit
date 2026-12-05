# CIRCIA Compliance Toolkit

**A practical, free toolkit to help U.S. critical-infrastructure organizations meet their cyber-incident-reporting obligations under the Cyber Incident Reporting for Critical Infrastructure Act of 2022 (CIRCIA).**

Most CIRCIA resources explain *what the law says*. This toolkit is built for the opposite problem: *what a covered entity actually has to do*. It turns CIRCIA's requirements into fill-and-use instruments — a covered-entity self-assessment, a reportable-incident checklist, a reporting workflow, a report template, and a records-retention tracker — so an organization can move from "we think the law applies to us" to "we have a working reporting program" without hiring a consultant first.

> **Status:** Open-source and free to use, adapt, and share. Contributions, corrections, and sector-specific forks are welcome.

---

## Who this is for

- Compliance, legal, and risk teams at organizations in or adjacent to the **16 critical-infrastructure sectors** (energy, healthcare, financial services, water, communications, IT, transportation, and others).
- Small and mid-sized organizations that lack a dedicated CIRCIA program and need a defensible starting point.
- Consultants and in-house counsel who want a structured baseline to adapt per client.

## What's inside

| File | What it does |
| --- | --- |
| [`01-covered-entity-self-assessment.md`](templates/01-covered-entity-self-assessment.md) | Determine whether CIRCIA's reporting obligations apply to your organization. |
| [`02-substantial-incident-checklist.md`](templates/02-substantial-incident-checklist.md) | Decide whether a given event is a reportable "substantial cyber incident." |
| [`03-reporting-workflow.md`](templates/03-reporting-workflow.md) | Step-by-step 72-hour / 24-hour reporting workflow, with roles and timelines. |
| [`04-incident-report-template.md`](templates/04-incident-report-template.md) | A fillable template capturing everything CISA expects in a report. |
| [`05-records-retention-tracker.md`](templates/05-records-retention-tracker.md) | Track the 2-year data-retention obligation per incident. |

## How to use it

1. **Start with the self-assessment** (`01`). If you are not a covered entity, you may have no CIRCIA reporting obligation — but keep the toolkit for the sector-overlap laws it flags (HIPAA, GLBA, state regimes).
2. **Keep the incident checklist (`02`) and workflow (`03`) where your incident-response team can reach them fast** — the CIRCIA clock is short.
3. **Pre-fill the report template (`04`)** with your organization's standing details now, so you are not drafting from scratch during an incident.
4. **Open a retention entry (`05`) the moment an incident is reported**, and set the 2-year review date.

## The CIRCIA clock, at a glance

- **72 hours** to report a *covered substantial cyber incident* after you reasonably believe it occurred.
- **24 hours** to report a *ransom payment* made in response to a ransomware attack.
- **Supplemental reports** are required as material new information emerges, or when the incident is resolved.
- **2 years** minimum retention of incident records, from the date of the most recent report (per CISA's rule — confirm the current figure, as retention details are set by rule rather than fixed in statute).

> **Rule status:** The 72-hour and 24-hour clocks are fixed in the CIRCIA statute. The reporting *obligations*, however, take effect only when CISA's implementing rule is in force — as of this writing the final rule's effective date is still pending, and reporting may remain voluntary until it takes effect. Confirm the current status before relying on this toolkit for a live obligation.

*(Timelines reflect the CIRCIA statute and CISA's rulemaking. Always confirm against the current CISA rule — see "Keeping this current" below.)*

## Background and authorship

This toolkit operationalizes the legal analysis in:

> Umeanozie, C. P., Akana, C., & Emejuo, C. C. *Cybersecurity and Critical Infrastructure: Legal Obligations under the Cyber Incident Reporting for Critical Infrastructure Act, 2022.* International Journal of Academic Management Science Research, 9(4), 38–54 (2025).

Maintained by **Chinelo P. Umeanozie** — attorney and regulatory-compliance specialist working in U.S. data-privacy and critical-infrastructure compliance.

## Keeping this current

CIRCIA's implementing rule is finalized and refined by CISA over time. Before relying on any timeline or definition here, confirm it against CISA's current CIRCIA resources: <https://www.cisa.gov/circia>. Pull requests that update this toolkit to the current rule are especially welcome.

## Disclaimer

This toolkit is provided for general informational and educational purposes only. It is **not legal advice** and does not create an attorney–client relationship. CIRCIA obligations depend on your specific facts and on CISA's current rule. Consult qualified counsel before relying on it for compliance decisions.

## License

Released under the [MIT License](LICENSE) — free to use, adapt, and redistribute with attribution.
