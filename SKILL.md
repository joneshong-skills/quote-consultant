---
name: quote-consultant
description: >-
  This skill should be used when the user asks to "estimate a project quote",
  "how much should I charge", "help me price this project", "create a quotation",
  "evaluate pricing", "報價", "估價", "怎麼報價", "這個案子要報多少", "報價單",
  "定價策略", "接案報價", mentions project pricing, freelance rates, quotation
  generation, or discusses how to price software, design, marketing, or other
  professional services.
version: 0.1.0
---

# Quote Consultant

Pricing consultant for freelancers and solo developers. Decompose project scope,
research current market rates, recommend pricing strategy, and optionally produce
a professional quotation document.

## Workflow

### Step 1 — Gather Project Brief

Collect from the user (ask if missing):

| Required | Info |
|----------|------|
| **What** | Project description, feature list |
| **Who** | Target client type (startup, SME, enterprise, individual) |
| **When** | Timeline / deadline |
| **How** | Solo or team? Ongoing maintenance included? |

Optional but helpful:
- Client's budget range (if known)
- Similar past projects for reference
- Geographic market (default: Taiwan)

### Step 2 — Decompose into Modules

Break the project into quotable modules. Each module should be independently
estimable. Use this decomposition framework:

```
Project
├── Module A: [Name]
│   ├── Sub-task A1: [description] — [effort estimate]
│   └── Sub-task A2: [description] — [effort estimate]
├── Module B: [Name]
│   └── ...
├── Deployment & DevOps
├── Testing & QA
└── Post-launch Support (if applicable)
```

Effort estimate format: `X 人天` (person-days) or `X 小時` (hours).

### Step 3 — Research Market Rates

Use `/smart-search` to fetch **current** market rates relevant to the project type
and geographic market.

Search queries to run (adapt to project type):

```
台灣 {project-type} 外包 接案 報價 行情 {current-year}
freelancer {project-type} pricing rates {market} {current-year}
{specific-tech} development cost estimate {market}
```

Cross-reference results with the baseline rates in `references/market-rates.md`.
If search results show significant deviation from baseline, trust the fresher data
and note the discrepancy.

### Step 4 — Calculate & Recommend Pricing

#### Pricing Models

| Model | When to Use | Formula |
|-------|-------------|---------|
| **Fixed Price** | Clear scope, defined deliverables | Total effort x daily rate + risk buffer |
| **Time & Materials** | Evolving scope, R&D heavy | Hourly/daily rate x estimated hours + cap |
| **Value-Based** | High-impact projects, clear ROI | % of client's expected value gain |

#### Calculation

```
Base = Sum(module effort in days) x daily rate
Risk Buffer = Base x 15-30% (scope ambiguity factor)
Operational Costs = hosting, API fees, licenses (pass-through)
---
Quote = Base + Risk Buffer + Operational Costs
```

Risk buffer guidelines:
- 15%: Well-defined scope, familiar tech stack
- 20%: Moderate unknowns, some new tech
- 30%: Vague requirements, cutting-edge tech, first-time domain

#### Rate Selection

Read `references/market-rates.md` for baseline daily/hourly rates by category.
Adjust based on:
- **Experience premium**: Senior (+30-50%), Expert/niche (+50-100%)
- **Urgency premium**: Rush job (+20-50%)
- **Volume discount**: Large ongoing engagement (-10-15%)
- **Complexity premium**: AI/ML, real-time, high-availability (+20-40%)

### Step 5 — Present the Estimate

Output a structured Markdown estimate:

```markdown
# Project Quote Estimate

## Project Overview
[One-paragraph project description]

## Module Breakdown

| Module | Description | Effort (days) | Cost (NTD) |
|--------|-------------|--------------|------------|
| Module A | ... | X | XX,XXX |
| Module B | ... | X | XX,XXX |
| Testing & QA | ... | X | XX,XXX |
| Deploy & DevOps | ... | X | XX,XXX |
| **Subtotal** | | **X** | **XX,XXX** |

## Risk Buffer
[X%] — [justification]

## Recurring Costs (monthly)
| Item | Cost/month |
|------|-----------|
| ... | ... |

## Quote Summary

| Item | Amount |
|------|--------|
| Development (incl. risk buffer) | NTD XXX,XXX |
| Monthly maintenance (optional) | NTD X,XXX/mo |

## Pricing Strategy
[Fixed / T&M / Value-based recommendation with rationale]

## Quotation Tips
- [Contextual tips for this specific project]

## Market Rate References
[Summary of smart-search findings with sources]
```

### Step 6 — Formal Document (Optional)

If the user wants a professional quotation document:

1. Ask for: company name, contact info, client name, validity period
2. Use the `docx` or `pdf` skill to generate the document
3. Include: cover page, scope table, payment terms, exclusions, validity

Read `references/quote-structure.md` for the formal document template.

## Pricing Psychology Tips

- **Anchor high**: Present premium option first, then standard
- **Bundle wisely**: Package related items to avoid line-item negotiation
- **Separate one-time vs recurring**: Make the ongoing cost transparent
- **Show value, not hours**: Frame deliverables by business outcome
- **Define exclusions**: Clearly state what's NOT included to prevent scope creep

## Common Pitfalls

- Underpricing to "win" the project — leads to resentment and cut corners
- Forgetting API/hosting/license costs — erodes margin
- No scope change process — scope creep eats profit
- Quoting before understanding requirements — inaccurate estimate

## Additional Resources

### Reference Files
- **`references/market-rates.md`** — Baseline rates for Taiwan freelance market by category
  (software, design, marketing, content). Refresh via smart-search when data feels stale.
- **`references/quote-structure.md`** — Formal quotation document template with sections,
  payment terms, and legal boilerplate
