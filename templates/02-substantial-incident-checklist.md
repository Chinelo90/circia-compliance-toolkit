# 02 — Substantial Cyber Incident Checklist

**Purpose:** Decide quickly whether an event is a **reportable "substantial cyber incident"** under CIRCIA. Use this the moment an incident is suspected — the reporting clock is short, and the hardest part of CIRCIA in practice is the ambiguity of what counts.

> Based on CISA's substantial-incident criteria. "Substantial" is not precisely defined in the statute; when in doubt, document your reasoning and lean toward consulting counsel early. Under-reporting a covered incident carries more risk than an over-cautious consultation.

---

## Incident quick-capture

| Field | Entry |
| --- | --- |
| Internal incident ID | |
| Date/time first detected | |
| Date/time you reasonably believe it occurred | |
| Assessed by | |

> **Why the dates matter:** the 72-hour clock runs from when you *reasonably believe the incident occurred*. Record both the detection time and your believed-occurrence time, with reasoning — the "moment of discovery" is itself a known gray area.

---

## Part A — Is it a "substantial cyber incident"?

Check any that apply. **One or more checked → treat as likely reportable.**

- [ ] **Significant loss** of confidentiality, integrity, or availability of our information systems or networks.
- [ ] **Serious impact** on the safety or resilience of our operational systems or processes.
- [ ] **Disruption** of our ability to conduct business operations, carry out industrial activities, or deliver goods or services.
- [ ] **Unauthorized access** to our systems or sensitive, nonpublic information caused by:
  - [ ] a compromise of a **cloud service provider, managed service provider, or other third-party data host**; or
  - [ ] a **supply-chain compromise**.

### Judgment notes (document your reasoning)

The terms "substantial" and "covered" are not objectively defined. Record *why* you reached your conclusion — this protects you either way:

```
Reasoning:


```

- [ ] If scope or severity is unclear, we have flagged this for legal review **before** the 72-hour deadline, not after.

## Part B — Is there a ransom payment to report?

- [ ] A **ransom payment** was made in response to a ransomware attack (money, property, or other assets — **including virtual currency such as Bitcoin**).

If checked, note:

| Field | Entry |
| --- | --- |
| Date/time of payment | |
| Amount and form (fiat / crypto) | |

> **Separate, shorter clock:** a ransom payment must be reported within **24 hours**. If the payment is tied to a broader covered incident, the **72-hour** incident timeline applies to the incident itself — but the payment-reporting duty is independent. When in doubt, meet the shorter deadline.

---

## Determination

- [ ] **REPORTABLE** — proceed immediately to `03-reporting-workflow.md`. Start the clock.
- [ ] **NOT reportable under CIRCIA** — document the basis, retain this assessment, and check whether another regime (HIPAA, GLBA, state law) still requires notification.
- [ ] **UNCERTAIN** — escalate to counsel now; do not let uncertainty consume the 72-hour window.

> **Rule of thumb:** the cost of an unnecessary early legal consult is small; the cost of missing a covered-incident deadline is not.
