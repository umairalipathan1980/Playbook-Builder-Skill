---
name: professional-services-contract-playbook
description: >
  Negotiation playbook storing pre-approved positions and approved language for
  professional services agreements, consulting contracts, and government procurement
  agreements. Referenced by flag-issues and fallback skills to baseline clause reviews
  against organizational positions rather than generic market standards. Contains tiered
  positions (Preferred → Acceptable → Walk-away) and draft redline language for all
  major negotiated clauses. Lookup keyword: playbook, approved language, positions.
---

# Professional Services Contract Negotiation Playbook

## Purpose

This playbook is a **reference pack** — it does not act on its own. It is read by:

- **`flag-issues`** — uses this playbook as the baseline when scanning a contract for off-position provisions. High/Medium issues surface this playbook's preferred language as proposed redlines.
- **`fallback`** — reads this playbook to retrieve your pre-approved language for a specific clause and proposes it as a redline.

Both skills discover this playbook by scanning `<available_skills>` for descriptions referencing **"playbook"**, **"positions"**, **"approved language"**, or **"negotiation guide"**.

---

## Scope

Applies to:
- Professional services agreements (consulting, advisory, technical)
- Government and public-agency procurement contracts
- Time-and-materials and fixed-fee service contracts
- Any contract containing standard clauses for indemnification, insurance, IP ownership, termination, and payment

---

## How to Populate This Playbook

Each position block in `reference/POSITIONS.md` uses this schema:

```
## [CLAUSE NAME]
Aliases: [alternative names this clause may appear under]
Risk Tier: High | Medium | Low

### Positions
- **Preferred:** [Your ideal outcome — the ask]
- **Acceptable:** [What you can live with after negotiation]
- **Walk-away:** [Condition that is a dealbreaker — do not sign]

### Preferred Language
[Draft text ready to drop in as a redline. Use {{PLACEHOLDER}} for
values that vary by deal — e.g., {{NOTICE_DAYS}}, {{CAP_AMOUNT}},
{{ORG_NAME}}.]

### Fallback Language
[Alternative draft if counterparty rejects Preferred Language.]

### Counterparty Pushback
[Common objections and how to respond.]

### Notes
[Rationale, legal basis, or exceptions.]
```

**Placeholders** (fill at deal time, never hardcode in this playbook):
| Placeholder | Meaning |
|---|---|
| `{{ORG_NAME}}` | Your organization's legal name |
| `{{COUNTERPARTY}}` | The other party's name |
| `{{NOTICE_DAYS}}` | Number of days for notice provisions |
| `{{CAP_AMOUNT}}` | Liability cap dollar figure |
| `{{RETENTION_YEARS}}` | Record-retention period |
| `{{AUDIT_YEARS}}` | Post-termination audit access period |
| `{{SUBCONTRACT_THRESHOLD}}` | Dollar threshold triggering subconsultant rules |
| `{{INS_GL_LIMIT}}` | General liability insurance minimum |
| `{{INS_AUTO_LIMIT}}` | Automobile liability minimum |
| `{{INS_PL_LIMIT}}` | Professional liability minimum |
| `{{INVOICE_DAYS}}` | Days after work performance to submit invoice |
| `{{FINAL_INVOICE_DAYS}}` | Days after acceptance to submit final invoice |

---

## Clause Index

Reading skill: call `read_skill` on `reference/POSITIONS.md`, then look up the clause by its **## heading** or one of its listed **Aliases**.

| # | Clause | Risk Tier | Section in POSITIONS.md |
|---|--------|-----------|--------------------------|
| 1 | Termination for Convenience | High | `## TERMINATION FOR CONVENIENCE` |
| 2 | Termination for Default | High | `## TERMINATION FOR DEFAULT` |
| 3 | Indemnification | High | `## INDEMNIFICATION` |
| 4 | Limitation of Liability | High | `## LIMITATION OF LIABILITY` |
| 5 | Insurance — General Liability | High | `## INSURANCE – GENERAL LIABILITY` |
| 6 | Insurance — Professional Liability | High | `## INSURANCE – PROFESSIONAL LIABILITY` |
| 7 | Insurance — Auto Liability | Medium | `## INSURANCE – AUTO LIABILITY` |
| 8 | Intellectual Property / Work Products | High | `## INTELLECTUAL PROPERTY` |
| 9 | Confidentiality | High | `## CONFIDENTIALITY` |
| 10 | Payment Terms | Medium | `## PAYMENT TERMS` |
| 11 | Invoice Requirements | Low | `## INVOICE REQUIREMENTS` |
| 12 | Dispute Resolution | Medium | `## DISPUTE RESOLUTION` |
| 13 | Audit & Record Retention | Medium | `## AUDIT AND RECORD RETENTION` |
| 14 | Subcontracting | Medium | `## SUBCONTRACTING` |
| 15 | Non-Assignment | Medium | `## NON-ASSIGNMENT` |
| 16 | Key Personnel | Low | `## KEY PERSONNEL` |
| 17 | Scope / Modification of Agreement | Medium | `## MODIFICATION OF AGREEMENT` |
| 18 | Independent Contractor Status | Medium | `## INDEPENDENT CONTRACTOR STATUS` |
| 19 | Governing Law & Disputes | Low | `## GOVERNING LAW` |
| 20 | Equal Employment / Non-Discrimination | Low | `## EQUAL EMPLOYMENT OPPORTUNITY` |

---

## Lookup Protocol (for consuming skills)

1. Call `read_skill` on `reference/POSITIONS.md`.
2. Locate the clause by its `## HEADING` or any listed `Aliases`.
3. Extract the **Preferred Language** block as `new_text`.
4. Extract the **Fallback Language** block as `alternatives[0]`.
5. Read **Walk-away** condition — if the contract provision matches it, escalate as a blocker regardless of risk tier.
6. Substitute `{{PLACEHOLDER}}` values with deal-specific data from context where available; otherwise surface them as `[TBD: {{PLACEHOLDER}}]` for the reviewer to fill in.

---

## Guardrails

- This playbook stores **positions and language templates only**. It does not constitute legal advice.
- Always flag Walk-away conditions as blockers, even if a counterparty calls them "standard."
- Do not use Fallback Language without first attempting Preferred Language.
- If a clause appears in the contract but is not covered in this playbook, flag it as **Uncharted Clause** and apply general market-standard analysis.
- Placeholders (`{{...}}`) must never be submitted to a counterparty unfilled.

---

## References

- `reference/POSITIONS.md` — Full tiered positions and draft language for all clauses
