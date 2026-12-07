# Checklist: 18 checks in 5 domains

## Scale (per check)

| Score | Meaning | PT |
|---|---|---|
| 0 | Absent, or **not shown** (no evidence given) | Ausente ou não comprovado |
| 1 | Promised only: a policy, a contract clause, a slide | Só prometido (contrato ou política) |
| 2 | Enforced by a technical barrier, but partial or untested | Garantido por barreira técnica, mas parcial |
| 3 | Enforced, covering every route, and tested or audited | Garantido em todas as rotas e testado |

Domain score = average of its checks, one decimal, leaving out checks marked n/a. Do not average across domains into
one number: the gates decide.

Two checks are judgements, not promises versus barriers, so they use their own wording:
- **B1**: 0 = nobody asked; 1 = asked, but the answer is a guess; 2 = the parts that need a model are separated from
  the parts that rules or ordinary software can do; 3 = and the non-model parts are already built that way.
- **D4**: 0 = not looked at; 1 = looked at, conflict found and not handled; 2 = conflict found and limited by contract
  or by keeping the core work elsewhere; 3 = no material conflict, or it is limited and reviewed every year.

## A. Data leaving / Saída de dados

- **A1. Retention and training, in writing, on every route.** Each provider path (app, API, reseller) has terms that
  forbid keeping prompts and outputs beyond processing and forbid training on them. Ask for: the clause, its scope,
  whether it can change by notice, and what happens under a court order.
- **A2. Derived data covered.** The same protection reaches logs, safety-filter results, embeddings, caches, usage
  metadata and human review queues. A clause that protects only "content" scores at most 1.
- **A3. No shadow routes.** Staff cannot (or do not) use personal accounts, consumer apps or browser extensions for
  work data. Evidence: blocked domains, a sanctioned tool that is better than the shadow one, usage data.
- **A4. Data classes defined.** The institution has a short list of data classes (public, internal, personal,
  secret) and each workload is labelled with its most sensitive class.

## B. Need and routing / Necessidade e rota

- **B1. A model is really needed.** For each workload, would rules, search, a form or ordinary software do the job?
  If yes, build that instead: nothing leaves, nothing to audit in a model.
- **B2. Route matches sensitivity.** Each workload runs on a route from the ladder below that fits its data class.
- **B3. Humans approve what cannot be undone.** Actions that send, pay, publish, delete or decide about a person need
  a named human approval until checks E2 and E3 reach 2.

### Route ladder (strongest to weakest)

| Route | What backs it | Fits |
|---|---|---|
| R1. Own isolated machines | Physical separation; nothing leaves | Secret, classified, core know-how |
| R2. Rented machines with hardware proof | The chip proves the job ran sealed from the host | Sensitive work without own machines |
| R3. Provider under a no-retention contract | A contract, not a barrier | Day-to-day internal and personal data |
| R4. Standard or consumer service | Nothing; assume it is seen and kept | Public information only |

**Strip before sending.** On R3 (and R2 when practical), a filter the institution controls removes names, ID
numbers and other identifiers before anything leaves, and puts them back inside. This turns many personal-data
workloads into lower-risk ones; record it as part of the route (for example "R3 + stripping").

An open-weight model can run on R1 or R2; a closed model normally sits on R3. Pick the lowest route that the data
class allows, and say what is given up (capability, cost, effort).

## C. Where it runs / Onde roda

- **C1. Visibility.** The institution knows where the computing runs, who operates it and who can access it.
- **C2. Assurance type.** For sensitive classes the assurance is structural (R1/R2), not only contractual.
- **C3. Jurisdiction and exposure.** The countries of the provider and of the computing are known, and the plan
  survives an export rule, a sanction, a conflict, an outage or a policy change there. (If live tools are connected,
  add the current reading here.)

## D. Ability to leave / Capacidade de sair

- **D1. Swap in days, not months.** Calls go through a layer the institution controls; prompts, tools and data do
  not depend on one provider's proprietary features. Test: how long to move the main workload to another model?
- **D2. Own test set.** A set of real cases with known good answers lets the institution compare models on quality,
  cost and speed before switching. Without it, every switch is a guess.
- **D3. The learning stays home.** Corrections, ratings and examples produced by staff are stored by the institution.
  Check whether the terms let it train or tune its own models on outputs; if not, note that the most valuable
  know-how needs an open-weight model or another route.
- **D4. Incentives checked.** Does the provider (or its owner) compete, or plan to compete, with the institution or
  serve its rivals with the same capability? Pricing that grows with the institution's best workflows is a signal.

## E. Control layer / Camada de controle

- **E1. Agents get role-based permissions.** An AI agent can read, call and change only what the role it acts for may
  (down to rows, columns and purpose). The rules come from the same source as staff permissions, not a separate list.
- **E2. Full trail.** Each AI action logs: who started it, the exact input, model and version, the data it read,
  what it returned or changed, with timestamps, in a log that cannot be edited. Bonus: planted markers that only the
  institution knows, to detect its material showing up in outside models.
- **E3. Undo.** Agents act first in a sandbox or a branch of the data; changes reach production only after a check,
  and can be rolled back.
- **E4. Knowledge outside the model.** Decisions, cases, entities and outcomes are stored in a structured layer the
  institution owns (a database or knowledge graph), which any future model can read. Prompts alone are not a store.
- **E5. Security keeps pace.** Continuous testing of the AI-facing systems (dependencies, exposed tools, prompt
  injection), with a release cadence that is not slowing down.

## Gates (verdict per workload)

**When does an AI "act"?** It acts when it writes, sends, pays, publishes, deletes or decides about a person and
the change happens without a named person confirming that specific item **inside the system** (a barrier, not a
habit). An AI that only suggests, with the system blocking until a person confirms, does not act; B3 then scores
that barrier.

Apply in order; the first gate that fires decides.

1. **NO-GO / NÃO SEGUE**: the workload touches personal, secret or classified data and A1, A2 or A3 is 0; or its
   route is R4 for anything but public data; or secret or classified data goes to R3 or R4.
2. **HUMAN APPROVAL ONLY / SÓ COM APROVAÇÃO HUMANA**: the agent acts (writes, sends, pays) and E1, E2 or E3 is below 2.
   It may read and draft; a named person approves every action.
3. **GO WITH CONDITIONS / SEGUE COM CONDIÇÕES**: any check relevant to the workload is below 2, or health or other
   especially sensitive personal data runs on R3 without stripping. List each condition with an owner and a date.
4. **GO / SEGUE**: every relevant check is 2 or more.

**Basis of the verdict.** Say whether the verdict rests on **evidence** (a check is 0 because nothing was shown) or
on **design** (the plan itself is unsafe). A no-go on evidence turns into a go with conditions once the proof
arrives; say which proof.

Checks that do not apply to a workload (for example E3 for a read-only assistant) are marked "n/a" and skipped.
