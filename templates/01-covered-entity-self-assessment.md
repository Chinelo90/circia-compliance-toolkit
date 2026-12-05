# 01 — Covered-Entity Self-Assessment

**Purpose:** Determine whether your organization is a "covered entity" with CIRCIA reporting obligations. Work through the questions in order. Record your answers and the reasoning — this assessment is itself a compliance record worth keeping.

> Based on the covered-entity criteria in 6 CFR § 226.2 and CISA's Covered Entity Fact Sheet. Confirm against CISA's current rule before relying on the result.

---

## Organization details

| Field | Entry |
| --- | --- |
| Legal entity name | |
| Primary sector(s) of operation | |
| Assessment completed by | |
| Date of assessment | |
| Date for next review | |

---

## Step 1 — Do you operate in a critical-infrastructure sector?

CIRCIA applies to entities in the **16 critical-infrastructure sectors**. Check every box that applies:

- [ ] Chemical
- [ ] Commercial Facilities
- [ ] Communications
- [ ] Critical Manufacturing
- [ ] Dams
- [ ] Defense Industrial Base
- [ ] Emergency Services
- [ ] Energy
- [ ] Financial Services
- [ ] Food and Agriculture
- [ ] Government Facilities
- [ ] Healthcare and Public Health
- [ ] Information Technology
- [ ] Nuclear Reactors, Materials, and Waste
- [ ] Transportation Systems
- [ ] Water and Wastewater Systems

**If no box is checked:** you are likely outside CIRCIA's primary scope — but continue to Step 2, because an entity can qualify by *function* even without a clear sector label.

## Step 2 — Do you meet a sector-based criterion?

An entity may be covered if it performs functions essential to national security, economic stability, or public health and safety — **regardless of how it self-identifies or what industry label it uses.**

- [ ] My organization performs a function essential to national security, economic stability, or public health/safety.
- [ ] My organization meets one or more of the specific sector-based criteria in 6 CFR § 226.2 for the sector(s) checked above.

> **Note:** Record *which* criterion. CISA's sector-specific criteria are the controlling detail — cite the exact provision you relied on.

## Step 3 — The small-business exemption (and its big exceptions)

Entities meeting the **Small Business Administration (SBA) size standard** are generally exempt. **But the exemption does not apply across the board.** Answer carefully:

- [ ] My organization is below the SBA small-business size standard for its industry.

If you checked the box above, you may still be covered if **any** of these apply — especially in the IT sector:

- [ ] We provide products or services to the **federal government**.
- [ ] Our products or services involve **privileged access** to another entity's systems.
- [ ] We operate in **operational technology (OT)** environments.
- [ ] We are connected to **domain name services (DNS)**.
- [ ] We otherwise meet a sector-specific criterion that overrides the size exemption.

> **Key point from the underlying analysis:** a wide range of IT hardware and software companies fall under CIRCIA *regardless of size* when they serve the federal government, involve privileged access, operate in OT environments, or are linked to DNS.

---

## Result

Based on the above:

- [ ] **Likely a COVERED ENTITY** — CIRCIA reporting obligations probably apply. Proceed to `02-substantial-incident-checklist.md` and stand up the reporting workflow (`03`).
- [ ] **Likely NOT covered** — CIRCIA reporting may not apply. **Still review sector-overlap laws** (see below), which may impose their own reporting duties.
- [ ] **Unclear — seek counsel.** The definitions of "covered entity" are genuinely ambiguous in places; document the ambiguity and get a legal opinion.

## Don't stop at CIRCIA — overlapping obligations

Even if CIRCIA applies, you are likely also subject to overlapping regimes. Note which apply, because they carry their own (sometimes conflicting) reporting duties:

- [ ] **HIPAA** (healthcare)
- [ ] **GLBA** (financial institutions)
- [ ] **State breach/reporting laws** (e.g., NY SHIELD Act, California CCPA/CPRA, Virginia CDPA)
- [ ] **NYDFS Part 500** (financial services operating in New York)
- [ ] **GDPR / other international** (if multinational — note the cross-border data-sharing tension with CIRCIA reporting)

> Managing these overlapping, sometimes conflicting frameworks is itself a compliance task. Map them now rather than during an incident.
