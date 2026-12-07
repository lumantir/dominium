# Example (EN): a logistics company with an agent that changes delivery slots

## Request

> We run 40 warehouses. We built an agent on one provider's API: it reads late shipments from our ERP, emails
> customers and moves their delivery slots. Prompts and tool definitions use that provider's own agent features.
> We log the final email. The business plan says they don't train on our data. Legal wants a sign-off. What's missing?

## What the skill asks first

Nothing essential is missing for a first pass, so it proceeds and marks unknowns as "not shown": where the
computing runs, whether the ERP has a test copy, and what the agent's ERP account may touch.

## Report (abridged)

### Dominium review: late-shipment agent
2026-12-06 · scope: one agent, three actions (read ERP, send email, change slot)

**1. Verdict**

| Workload | Most sensitive data | Route today | Verdict | Basis | Why, in one line |
|---|---|---|---|---|---|
| Late-shipment agent | customer personal data, contract prices | R3 (no-retention not shown) | HUMAN APPROVAL ONLY | design | it writes to the ERP and emails customers without trail or undo |

**2. Scorecard** (the checks that drive the verdict)

| Domain | Check | Score | Evidence |
|---|---|---|---|
| A. Data leaving | A1 Retention and training | 1 | contract: "no training"; retention of prompts and logs not shown |
| | A2 Derived data | 0 | not shown |
| D. Ability to leave | D1 Swap in days | 0 | prompts and tools built on one provider's proprietary agent features |
| | D2 Own test set | 0 | none |
| E. Control | E1 Role-based permissions | 1 | the agent uses an admin ERP account |
| | E2 Full trail | 1 | only the final email is logged; no input, model version or rows read |
| | E3 Undo | 0 | slots change in production directly |

Domain averages: A 0.5 · B 2.0 · C not assessed · D 0.3 · E 0.7

**3. Where control is lost**
1. **An admin account in an agent's hands**: it can read and change far more than a dispatcher can.
2. **No way to reconstruct a decision**: if a customer disputes a moved slot, nobody can show what the agent saw.
3. **Locked to one provider**: moving would mean rebuilding the agent, so there is no leverage at renewal.
4. **Retention unknown**: "no training" is not "not kept"; logs and safety-filter data are not covered in writing.

**4. Routing**

| Workload | Needs a model? | Data class | Recommended route | What is given up |
|---|---|---|---|---|
| Detect late shipments | No: an ERP query does it | internal | ordinary software | nothing |
| Draft the customer email | Yes | personal | R3 with no-retention covering logs | none, if the clause is signed |
| Choose the new slot | Partly: rules first, model only for exceptions | internal | R3, behind approval | some speed |

**5. Plan**

| When | Action | Owner | Closes |
|---|---|---|---|
| 30 days | Agent gets a dispatcher-level ERP role; every slot change goes to a dispatcher for one-click approval | Ops + IT | E1, B3 |
| 30 days | Log input, model and version, rows read and change made, append-only | IT | E2 |
| 90 days | Move prompts and tools behind your own thin layer; keep 300 past cases with the right outcome as a test set | Engineering | D1, D2 |
| 90 days | Run slot changes against an ERP test copy first; promote after checks | IT | E3 |
| 180 days | Store each approved decision and its outcome in your own database, so any future model can learn from it | Data team | E4, D3 |

**6. Questions for the vendor**: the four in the template, plus: are tool-call arguments kept in your logs?

**7. Not assessed**: where the computing runs (C1-C3); email security; legal review of customer notices.
