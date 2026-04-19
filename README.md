# Contract Negotiation Playbook Skills

A set of Claude Code skills for building and using contract negotiation playbooks. These skills help legal and procurement teams standardize their negotiation positions, streamline contract reviews, and maintain consistent redline language across deals.

**For a detailed explanation of the design and development of this code, see the related article on [*AI Advances*](https://ai.gopubby.com/how-i-used-claude-for-word-add-in-to-review-legal-contracts-7950ae27c0fa?sk=d1c90b442a6a36ac9706953a34f35c74).**

---

## Skills Overview

| Skill | Purpose | Type |
|-------|---------|------|
| **playbook-builder** | Interactive wizard that walks you through creating a custom negotiation playbook for any contract type | Generator |
| **professional-services-contract-playbook** | Ready-to-use playbook with 20 pre-approved clause positions for professional services agreements | Reference |

---

## Playbook Builder

An interactive, step-by-step skill that guides users through creating a negotiation playbook tailored to their specific contract type, side, and risk tolerance. The output is a fully structured skill definition ready to paste into the Claude Code skill editor.

### Supported Contract Types

- Professional Services
- SaaS
- NDA
- Employment
- M&A (LOI / Term Sheet)
- Construction
- Custom

### How It Works

```mermaid
flowchart LR
    A["Context\n& Baseline"] --> B["Clause\nSelection"]
    B --> C["Position\nBuilding"]
    C --> D["Playbook\nOutput"]

    style A fill:#4A90D9,stroke:#2C5F8A,color:#fff,rx:12
    style B fill:#7B68EE,stroke:#5A4CB5,color:#fff,rx:12
    style C fill:#E8913A,stroke:#B06D2B,color:#fff,rx:12
    style D fill:#50C878,stroke:#3A9A5C,color:#fff,rx:12
```

| Step | What Happens |
|------|-------------|
| **Context & Baseline** | Select contract type, your side, and risk posture (Aggressive / Balanced / Conservative) |
| **Clause Selection** | Review the standard clause set for your contract type — add, remove, or reprioritize |
| **Position Building** | Define each clause one at a time: standard position, fallback tiers, walk-away line, red flags, and rationale |
| **Playbook Output** | Generates a complete skill definition you can save and reuse across deals |

### Special Handling

- **Public-agency contracts** — Statutory clauses (indemnification, insurance minimums, governing law, audit rights) are flagged as non-negotiable instead of generating fallback tiers.
- **Partial playbooks** — If you already have a partial playbook, paste it in and the builder fills in the gaps.

---

## Professional Services Contract Playbook

A reference playbook containing pre-approved negotiation positions and draft redline language for professional services agreements. It does not act on its own — it is consumed by other skills (`flag-issues`, `fallback`) to baseline clause reviews against your organization's positions.

### How It Works

```mermaid
flowchart LR
    P["Playbook\n20 Clauses"] --> F["flag-issues\nContract Scan"]
    P --> R["fallback\nRedline Proposal"]
    F --> O["Issues &\nRedlines"]
    R --> O

    style P fill:#4A90D9,stroke:#2C5F8A,color:#fff,rx:12
    style F fill:#E8913A,stroke:#B06D2B,color:#fff,rx:12
    style R fill:#7B68EE,stroke:#5A4CB5,color:#fff,rx:12
    style O fill:#50C878,stroke:#3A9A5C,color:#fff,rx:12
```

### Clause Coverage

20 clauses organized by risk tier:

| Risk Tier | Clauses |
|-----------|---------|
| **High** | Termination for Convenience, Termination for Default, Indemnification, Limitation of Liability, Insurance (GL & PL), Intellectual Property, Confidentiality |
| **Medium** | Insurance (Auto), Payment Terms, Dispute Resolution, Audit & Record Retention, Subcontracting, Non-Assignment, Modification of Agreement, Independent Contractor Status |
| **Low** | Invoice Requirements, Key Personnel, Governing Law, Equal Employment Opportunity |

### Position Structure

Every clause follows a three-tier negotiation structure with ready-to-use contract language:

```
Preferred  →  Your ideal outcome and draft language
Acceptable →  What you can live with after negotiation
Walk-away  →  Dealbreaker — do not sign
```

Each clause also includes **fallback language**, **counterparty pushback responses**, and `{{PLACEHOLDER}}` markers for deal-specific values (e.g., `{{CAP_AMOUNT}}`, `{{NOTICE_DAYS}}`).

---

## How the Skills Work Together

```mermaid
flowchart TB
    U(["User"]) --> PB["playbook-builder"]
    PB -->|generates| PL["Custom Playbook\n(saved as skill)"]
    PL --> FI["flag-issues"]
    PL --> FB["fallback"]
    PS["professional-services-\ncontract-playbook"] --> FI
    PS --> FB
    FI -->|surfaces| IS["Issues & Proposed Redlines"]
    FB -->|proposes| RL["Fallback Language"]

    style U fill:#6C757D,stroke:#495057,color:#fff,rx:20
    style PB fill:#4A90D9,stroke:#2C5F8A,color:#fff,rx:12
    style PL fill:#7B68EE,stroke:#5A4CB5,color:#fff,rx:12
    style PS fill:#7B68EE,stroke:#5A4CB5,color:#fff,rx:12
    style FI fill:#E8913A,stroke:#B06D2B,color:#fff,rx:12
    style FB fill:#E8913A,stroke:#B06D2B,color:#fff,rx:12
    style IS fill:#50C878,stroke:#3A9A5C,color:#fff,rx:12
    style RL fill:#50C878,stroke:#3A9A5C,color:#fff,rx:12
```

1. Use **playbook-builder** to create a custom playbook for your contract type, or use the included **professional-services-contract-playbook** out of the box.
2. The **flag-issues** skill scans contracts against the playbook and surfaces off-position clauses with proposed redlines.
3. The **fallback** skill retrieves pre-approved alternative language when the counterparty rejects your preferred position.

---

## Getting Started

1. **Install the skills** — Copy each skill's `SKILL.md` into your Claude Code skill editor.
2. **Use the pre-built playbook** — The professional services playbook works immediately for consulting, advisory, and government procurement contracts.
3. **Build a custom playbook** — Invoke `playbook-builder` and follow the prompts to create a playbook for any other contract type.
4. **Review contracts** — Once a playbook is saved, `flag-issues` and `fallback` will automatically discover and use it.

---

## Repository Structure

```
playbook-skills/
├── README.md
├── playbook-builder/
│   └── SKILL.md              # Interactive playbook creation wizard
└── professional-services-contract-playbook/
    ├── SKILL.md               # Playbook skill definition & clause index
    └── POSITIONS.md           # Full negotiation positions for 20 clauses
```

---

## Customizing for Your Organization

These skills are designed as starting points — adapt them to match your contracting standards.

- **Swap in your positions** — Edit `POSITIONS.md` to replace the sample language with your organization's approved terms, liability caps, and notice periods.
- **Add or remove clauses** — Delete clause blocks you don't negotiate, or add new ones following the same `## CLAUSE NAME` block structure.
- **Fill in placeholders** — Replace `{{PLACEHOLDER}}` defaults (e.g., `{{CAP_AMOUNT}}`, `{{NOTICE_DAYS}}`) with your standard values, or leave them as prompts for deal-by-deal entry.
- **Adjust risk tiers** — Re-tag clauses as High, Medium, or Low to match your organization's risk appetite. `flag-issues` uses these tiers to set severity.
- **Build new playbooks** — Run `playbook-builder` for each contract type you handle (SaaS, NDA, Employment, etc.) and save the output as a new skill. Each playbook is independent.
- **Extend the clause schema** — Add fields like `Approval Authority` or `Escalation Contact` to clause blocks if your review workflow requires them. Consuming skills will ignore fields they don't recognize.

---

## End-to-End Flow

```mermaid
flowchart LR
    subgraph BUILD ["BUILD"]
        PB["playbook-\nbuilder"]
    end

    subgraph PLAYBOOKS ["PLAYBOOKS"]
        PS["Professional\nServices"]
        SA["SaaS"]
        ND["NDA"]
        OT["..."]
    end

    subgraph REVIEW ["REVIEW"]
        FI["flag-issues"]
        FB["fallback"]
    end

    DOC(["Contract\nDocument"])
    OUT(["Reviewed &\nRedlined"])

    PB -- generates --> PS
    PB -- generates --> SA
    PB -- generates --> ND
    PB -- generates --> OT

    DOC --> FI
    DOC --> FB
    PS -.-> FI
    PS -.-> FB
    SA -.-> FI
    SA -.-> FB
    ND -.-> FI
    ND -.-> FB
    OT -.-> FI
    OT -.-> FB
    FI --> OUT
    FB --> OUT

    style BUILD fill:none,stroke:#4A90D9,stroke-width:2px,color:#4A90D9
    style PLAYBOOKS fill:none,stroke:#7B68EE,stroke-width:2px,color:#7B68EE
    style REVIEW fill:none,stroke:#E8913A,stroke-width:2px,color:#E8913A
    style PB fill:#4A90D9,stroke:#2C5F8A,color:#fff,rx:10
    style PS fill:#7B68EE,stroke:#5A4CB5,color:#fff,rx:10
    style SA fill:#7B68EE,stroke:#5A4CB5,color:#fff,rx:10
    style ND fill:#7B68EE,stroke:#5A4CB5,color:#fff,rx:10
    style OT fill:#7B68EE,stroke:#5A4CB5,color:#fff,rx:10
    style FI fill:#E8913A,stroke:#B06D2B,color:#fff,rx:10
    style FB fill:#E8913A,stroke:#B06D2B,color:#fff,rx:10
    style DOC fill:#6C757D,stroke:#495057,color:#fff,rx:20
    style OUT fill:#50C878,stroke:#3A9A5C,color:#fff,rx:20
```

The **playbook-builder** generates tailored playbooks for any contract type. During contract review, **flag-issues** scans the document against the relevant playbook and surfaces off-position clauses, while **fallback** proposes pre-approved alternative language. Solid lines show data flow; dashed lines show which playbooks inform the review skills.

---

## Disclaimer

These playbooks store **positions and language templates only**. They do not constitute legal advice. Always consult qualified legal counsel before executing contracts.
