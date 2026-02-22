# Formal Quotation Document Template

Use this structure when generating a professional quotation document via the
`docx` or `pdf` skill.

## Document Sections

### 1. Cover Page

```
[Company Logo / Name]
QUOTATION / 報價單

Quote No.: Q-{YYYY}{MM}{DD}-{sequence}
Date: {date}
Valid Until: {date + 30 days}

Prepared for:
  {Client Name}
  {Client Company}
  {Client Contact}

Prepared by:
  {Your Name}
  {Your Company / Title}
  {Your Contact}
```

### 2. Project Overview

One paragraph describing the project scope, objectives, and expected outcomes.
Keep it in the client's language (business outcomes, not tech jargon).

### 3. Scope of Work

Table format:

| # | Module | Description | Deliverables |
|---|--------|-------------|-------------|
| 1 | ... | ... | ... |
| 2 | ... | ... | ... |

### 4. Timeline

Gantt-style or simple table:

| Phase | Duration | Start | End |
|-------|----------|-------|-----|
| Discovery & Planning | X days | ... | ... |
| Development | X days | ... | ... |
| Testing & QA | X days | ... | ... |
| Deployment | X days | ... | ... |
| Handover & Training | X days | ... | ... |

### 5. Pricing

| # | Item | Amount (NTD) |
|---|------|-------------|
| 1 | Module A: ... | XX,XXX |
| 2 | Module B: ... | XX,XXX |
| 3 | Testing & QA | XX,XXX |
| 4 | Deployment & DevOps | XX,XXX |
| | **Subtotal** | **XXX,XXX** |
| | Tax (if applicable) | XX,XXX |
| | **Total** | **XXX,XXX** |

**Recurring costs (if any):**

| Item | Monthly Cost (NTD) |
|------|-------------------|
| Hosting & infrastructure | X,XXX |
| API usage fees | X,XXX |
| Maintenance & support | X,XXX |

### 6. Payment Terms

Standard options (pick one or customize):

**Option A — Milestone-based (recommended for projects > NTD 100,000):**
- 30% upon contract signing (deposit)
- 40% upon development completion (before testing)
- 30% upon final delivery and acceptance

**Option B — 50/50:**
- 50% upon contract signing
- 50% upon final delivery

**Option C — Monthly billing (for T&M contracts):**
- Invoice at month-end based on hours logged
- Net 15 payment terms

Payment method: Bank transfer to [account details].
Late payment: Interest of 1.5% per month on overdue amounts.

### 7. Exclusions

Clearly state what is NOT included. Common exclusions:

- Content creation (text, images, videos) unless specified
- Domain name registration and renewal fees
- Third-party software licenses
- Server/hosting costs beyond the quoted period
- Requirements changes after scope sign-off (change request process applies)
- Training beyond [X] sessions
- Support beyond [X] months post-launch

### 8. Change Request Process

Any changes to the agreed scope:
1. Client submits written change request
2. Contractor provides impact assessment (timeline + cost) within 3 business days
3. Both parties agree in writing before work proceeds
4. Additional costs are billed separately

### 9. Intellectual Property

Standard clause:
- All custom code and designs become client property upon full payment
- Open-source components retain their original licenses
- Contractor retains the right to use general techniques and knowledge

### 10. Acceptance

```
By signing below, the client agrees to the scope, pricing, and terms outlined
in this quotation.

Client Signature: _______________    Date: _______________
Name: _______________
Title: _______________

Contractor Signature: _______________    Date: _______________
Name: _______________
```

## Formatting Notes

- Use professional fonts: Noto Sans TC (Chinese) + Inter or Arial (Latin)
- Page margins: 2.5cm all sides
- Color scheme: Keep minimal, use one accent color for headers
- Header/footer: Include quote number and page numbers
- File naming: `Q-{YYYYMMDD}-{client-short-name}.{docx|pdf}`
