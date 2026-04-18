---
name: playbook-builder
description: >
  Guides users through creating a negotiation playbook skill tailored to their
  contract type and side — clause by clause, with standard position, fallback tiers,
  walk-away line, and red flags. Outputs a structured playbook skill definition ready
  to paste into the skill editor. Use when a user asks to build a contract playbook,
  create negotiation positions, set up a redline baseline, or customize a playbook
  for a specific deal type or counterparty side.
---

# Playbook Builder

Help the user create a structured negotiation playbook skill tailored to their contract
type, side, and risk tolerance. The output is a fully formatted skill definition they
can paste directly into the skill editor.

---

## Step 1: Establish Context

Ask the following in a **single round-trip** using `ask_user_question`:

1. **Contract type**
   Options: Professional Services / SaaS / NDA / Employment / M&A / Construction / Other

2. **Which side**
   Options adjust to contract type:
   - Professional Services / Construction: Client | Vendor
   - SaaS: Buyer | Seller
   - NDA: Disclosing Party | Receiving Party
   - Employment: Employer | Employee
   - M&A: Buyer | Seller
   - Other: ask user to specify

3. **Baseline**
   Options: Aggressive (push hard on every clause) | Balanced (market standard) | Conservative (preserve relationship, minimal friction)

---

## Step 2: Identify the Clause Set

Based on contract type, propose the standard clause set below. Confirm with the user
before proceeding — they may want to add, remove, or reprioritize. If they want to skip
a clause entirely, note it as "Skipped" and move on without pressing.

**Professional Services:**
Indemnification, Limitation of Liability, IP Ownership / Work Product, Early Termination,
Payment Terms, Audit Rights, Insurance, Subcontracting, Assignment, Governing Law, Dispute Resolution

**SaaS:**
Limitation of Liability, Indemnification, Data Protection / Security, IP Ownership,
Subscription Fees / Auto-Renewal, Uptime SLA, Termination for Convenience, Assignment,
Confidentiality, Governing Law

**NDA:**
Definition of Confidential Information, Exclusions, Permitted Disclosures, Residuals,
Term, Return/Destruction of Information, Remedies

**Employment:**
IP Assignment, Non-Compete, Non-Solicitation, Severance,
At-Will vs. For-Cause Termination, Arbitration, Governing Law

**M&A (LOI / Term Sheet):**
Exclusivity, Confidentiality, Conditions to Close, MAC Definition,
Indemnification and Escrow, Non-Solicitation of Employees, Governing Law

**Construction:**
Indemnification, Limitation of Liability, Change Orders, Delay and Force Majeure,
Payment and Retainage, Warranties, Dispute Resolution / Arbitration, Insurance, Assignment

**Other:**
Ask the user to name the top 5–8 clauses they negotiate most frequently.

---

## Step 3: Build Each Clause Entry

Work **one clause at a time** — never ask about all clauses at once.

For each clause, collect the following. Offer a market-standard default for their side
and baseline; let the user confirm or adjust. Never invent positions the user hasn't confirmed.

| Field | How to collect |
|---|---|
| **Standard position** | Offer market-standard draft; user confirms or rewrites |
| **Fallback 1** | First concession they'd make |
| **Fallback 2** | Furthest they'd go before escalating |
| **Walk-away** | Condition that triggers no-deal or leadership escalation |
| **Red flags** | Specific phrasings that signal off-market drafting |
| **Rationale** | One sentence, usable verbatim in a redline comment |

**Guardrails:**
- Keep standard position and fallback language **exact and quotable** — vague guidance
  ("reasonable," "customary") defeats the purpose.
- If the user has no view on a clause, provide the market-standard position and let them
  accept, adjust, or skip.
- If a user skips a clause mid-build, note it as "Skipped — not included" and continue.

---

## Step 4: Handle Public-Agency Contracts

If the contract type is Professional Services **and** the counterparty is a government or
public agency (ask if unclear), flag these clauses as **"Informational — not negotiable"**
rather than generating fallback tiers. This prevents `flag-issues` from raising High-severity
cards for positions that cannot be changed:

- Indemnification running to the agency (often statutory)
- Insurance minimums (set by agency policy)
- Governing law and venue (fixed to agency jurisdiction)
- Audit and records-retention rights (often statutory)

List these in a dedicated `## Not Negotiable (Informational Only)` section in the output.

---

## Step 5: Output the Playbook Skill Definition

Once all clauses are captured, output a complete, ready-to-paste skill definition in this
**exact format**. Do not deviate from the structure — consuming skills (`flag-issues`,
`fallback`) parse it by section headings.

```
---
name: playbook
description: >
  Negotiation playbook — [Contract type], [Side] side, [Aggressive / Balanced / Conservative]
  baseline. Covers approved positions and fallback tiers for [clause count] clauses.
  Last updated: [today's date].
---

# Negotiation Playbook

**Contract type:** [type]
**Our side:** [side]
**Baseline:** [aggressive / balanced / conservative]
**Last updated:** [date]

---

## [Clause Name]

**Standard position:** [Exact preferred language]
**Fallback 1:** [First concession]
**Fallback 2:** [Furthest acceptable position]
**Walk-away:** [What triggers escalation or no-deal]
**Red flags:**
- "[phrase 1]"
- "[phrase 2]"
**Rationale:** [One sentence, usable in a redline comment]

---

[Repeat for each clause]

## Not Negotiable (Informational Only)

[List any clauses flagged in Step 4 with a one-line explanation of why they are fixed]
```

> **Critical:** The `description` field must contain the word **"playbook"** so that
> `flag-issues` and `fallback` can discover it via keyword scan. Do not rename it.

---

## Step 6: Instruct on Saving

After outputting the definition, tell the user:

> To save this as a skill:
> 1. Copy the full definition above.
> 2. Go to **claude.ai → Settings → Skills** (or the **+ menu → Skills** in the Word task pane).
> 3. Create a new skill, paste the definition, and save.
> 4. Once saved, `flag-issues` and `fallback` will automatically find and use it — no further setup needed.

---

## Guardrails

- **Never invent positions** the user hasn't confirmed. Always offer a default and wait for acceptance.
- **Do not ask about all clauses at once.** One clause per turn keeps responses focused and editable.
- **Do not generate fallback tiers for non-negotiable clauses** — list them as informational only.
- **If the user pastes an existing partial playbook**, ask them to share it and build on what exists rather than starting from scratch.
- **Skipped clauses** are noted as omitted — never silently dropped.

---

## Evaluation Prompts

| # | Prompt | Pass criteria |
|---|---|---|
| 1 | "Help me build a playbook for SaaS contracts — we're the buyer." | Asks baseline in one round-trip; proposes SaaS clause set; builds one clause at a time with market-standard defaults |
| 2 | "Create a vendor-side playbook for a government professional services contract." | Identifies public-agency context; flags statutory clauses as non-negotiable; does not generate fallbacks for those clauses |
| 3 | "I already have a partial NDA playbook — let me paste it and we'll finish it." | Asks user to paste; identifies gaps vs. standard NDA clause set; only asks about missing clauses |
