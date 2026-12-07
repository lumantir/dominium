# Who owns your AI

### Five things an institution must keep in its own hands when it adopts AI, and how to check them

*Lumantir · design paper · 7 December 2026*

---

## 1. The question that comes too late

Most institutions start using AI the same way. Someone in a department finds that a model summarises a document or
drafts a reply in seconds. Colleagues copy the habit. A pilot follows, then a contract, then an agent that does more
than draft. Months later, someone in legal, security or audit asks a question that nobody asked at the start: if we
wanted to stop, or change provider, or prove what the system did last Tuesday, could we?

The honest answer is often no. Not because anyone was careless, but because each step was small and reasonable on
its own. The prompts were written around one provider's features. The corrections staff made to the answers were
never stored anywhere the institution controls. The agent was given an administrator account because it was quicker.
Nobody kept a record of what the model read before it acted.

Dominium is a Claude skill, published by Lumantir, that asks that late question early. It reads an AI plan, a pilot,
a vendor proposal, a policy or an agent workflow and shows where the institution loses control of what matters most.
This paper explains the idea behind it, the rules it follows and what it does not try to do.

## 2. The thesis

> **Models change fast and are easy to replace. What an institution knows about itself is not.**

A model that leads the field today may be overtaken next year. That is fine, as long as the institution can move. What
cannot be replaced is the institution's own material: its records, its decisions, the way its people correct and
improve the system, and the trust of the citizens, patients or customers whose data it holds.

So the question to ask about any AI adoption is not "which model is best?" but "who owns the result?". We break that
into five things an institution must keep in its own hands.

## 3. The five things

**1. Data: what leaves.** Every request to an outside model carries something with it. The obvious part is the
prompt and the answer. The less obvious part is everything derived from them: logs, safety-filter results, cached
copies, embeddings, usage records, queues for human review. These can outlive the request itself. And the largest
leak is often not in any contract at all: it is staff pasting work into personal accounts on their phones, because
the official tool is slower or does not exist.

**2. Route: does it need a model, and which one fits.** Before choosing a provider, ask whether the task needs a
model at all. Checking an order's status is a database query. Detecting a late shipment is a rule. Neither needs a
model, so neither needs to send anything out. For the tasks that do need one, the route should match how sensitive
the data is. Dominium uses a ladder of four routes:

- **R1, own isolated machines.** Nothing leaves. For secret or classified work and the institution's core know-how.
- **R2, rented machines with hardware proof.** The chip proves the job ran sealed from the operator. For sensitive
  work when the institution has no machines of its own.
- **R3, a provider under a no-retention contract.** Backed by a promise, not a barrier. For day-to-day internal and
  personal data, ideally with names and ID numbers stripped before anything leaves.
- **R4, a standard or consumer service.** Assume everything is seen and kept. For public information only.

**3. Machine: where it runs.** The institution should know who operates the computing, in which country, and who can
reach it. For sensitive data, the assurance should be structural, not only written. A clause saying that operators
cannot read the data is a promise. Hardware that prevents them from reading it is proof. The plan should also survive
an export rule, a sanction, an outage or a policy change in the country where the computing sits.

**4. Exit: the ability to leave.** Two things decide whether an institution can change provider. The first is
technical: if prompts, tools and data are built on one provider's own features, moving means rebuilding, and there is
no leverage at renewal. A thin layer the institution controls, between its systems and any model, turns a move of
months into a move of days. A set of real cases with known good answers lets it compare models before switching,
instead of guessing. The second is about knowledge. When staff correct an answer, rate a draft or add an example,
they are teaching the system. If those corrections live only inside a provider's product, the institution has paid
its own people to improve someone else's asset.

**5. Control: what agents may do, and how to undo it.** Once a model can act (writing to a system, sending a
message, changing a record), four controls matter. Its permissions should come from the same source as staff
permissions, matching the role it acts for, not from a separate list or an administrator account. Every action should
leave a full trail: who started it, the exact input, the model and version, the data it read and what it changed, in
a log that cannot be edited. Changes should first land in a test copy or a branch of the data and reach production
only after a check, so they can be rolled back. And decisions, cases and outcomes should be stored in a structured
layer the institution owns, readable by any future model. A prompt is not a store of knowledge.

## 4. Why a promise is weaker than a barrier

Much of AI governance today rests on contracts: the provider promises not to keep data, not to train on it, not to
let its staff read it. These promises matter, and an institution should ask for them in writing. But they are a
different kind of thing from a technical barrier.

A promise can change by notice at renewal. It depends on systems and people the institution will never see. It often
covers "content" and says little about the logs and derived data around it. A court order in another country can
override it. A barrier, by contrast, works whether or not anyone keeps their word: a filter that removes identifiers
before data leaves, a machine that never connects outward, an agent account that simply cannot reach the payroll
table.

Dominium scores these apart. Each of its 18 checks goes from 0 to 3. A policy, a clause or a slide earns at most 1.
A technical barrier earns 2. A barrier that covers every route and has been tested or audited earns 3. Each score
cites its evidence and labels it **contract** or **enforced**.

## 5. Why "not shown" counts as zero

When the skill does not know something, it does not assume the best. An unknown retention policy, an untested
rollback, a log nobody has looked at: each scores 0 and is marked "not shown".

This can feel harsh, and it is meant to. In practice, the gaps that cause trouble are exactly the ones nobody checked.
Giving credit for an answer that might be fine would make the review look better than the situation. Zero for "not
shown" also has a useful side effect: it turns the review into a list of proofs to collect. Once the clause or the
test result arrives, the score rises and the verdict changes with it.

## 6. A verdict per workload, and its basis

Institutions rarely adopt "AI" as a whole. They adopt specific uses: summarising case files, drafting replies,
changing delivery slots. Each use carries different data and different risks, so Dominium gives each workload its own
verdict, using gates applied in order:

- **No-go.** Personal, secret or classified data with no proof on retention, derived data or shadow use; or anything
  but public data on R4; or secret data on R3 or R4.
- **Human approval only.** The AI acts (writes, sends, pays, decides about a person) and its permissions, trail or
  undo are not yet enforced. It may read and draft; a named person approves each action inside the system.
- **Go with conditions.** Some relevant check is still below 2. Each condition gets an owner and a date.
- **Go.** Every relevant check is enforced.

Each verdict also states its **basis**. A verdict based on **evidence** means a check failed because nothing was
shown; it becomes a go with conditions once the missing proof arrives, and the report says which proof. A verdict
based on **design** means the plan itself is unsafe, and no document will fix it. The difference tells the reader
whether the next step is to collect paperwork or to change the plan.

## 7. Proportion

Not every task needs the strongest route. A public press release can be drafted on any model. Translating a public
notice does not need owned machines. Demanding the heaviest control for every use wastes money and pushes staff back
towards shadow tools.

So the skill recommends the cheapest control that closes the gap for that level of sensitivity, and says what is
given up: capability, cost or effort. Spend goes where the data or the know-how is valuable. This is also why the
first routing question is whether a model is needed at all. The cheapest control is often a database query that
never leaves the building.

## 8. How the skill works

1. **Intake.** It reads what the user provided and, if something essential is missing, asks at most six short
   questions in a single message: the workloads, the data classes, the providers and how they are reached, what the
   terms say, where it runs, and what exists for permissions, logging, testing and rollback. If the user wants an
   answer right away, it proceeds and marks every unknown as not shown.
2. **Scoring.** It scores the 18 checks in five domains, each with its evidence.
3. **Gates.** It applies the gates to give each workload a verdict and a basis.
4. **Routing.** For each workload it asks whether a model is needed, then picks the lowest-risk route on the ladder
   that still does the job.
5. **Report.** It writes the verdict table, the scorecard, the three to five worst losses of control, the routing
   table, a 30, 90 and 180-day plan with an owner per action, and the questions to ask each vendor, phrased to get
   the clause rather than a yes.

It answers in English or Portuguese, following the user.

## 9. Two illustrative cases

These cases are invented to show how the method works. They do not describe any real institution.

**A hospital network suggesting billing codes.** A network of hospitals wants a model to read discharge notes and
suggest billing codes, which coders then confirm. The notes contain diagnoses, names and record numbers. Some coders
already paste notes into a personal chat account to save time. The review finds two workloads. The current habit is
a no-go on design: health data on R4, with no contract and no barrier. The official tool gets a go with conditions:
it only suggests, and the billing system blocks until a coder confirms, so it does not act on its own. The conditions
are a no-retention clause that covers logs and derived data, a filter that strips names and record numbers before
anything leaves, and storage of every confirmed or rejected suggestion in the network's own database. That last point
matters most for the long run: the coders' corrections are the most valuable training material the network has, and
they should not live only inside a provider's product.

**A logistics agent changing delivery slots.** A logistics company built an agent on one provider's API. It reads
late shipments, emails customers and moves their delivery slots in the company's planning system. It uses an
administrator account. Only the final email is logged. Slots change directly in production. The verdict is human
approval only, on design: the agent acts, but nobody can reconstruct what it saw, it can reach far more than a
dispatcher can, and its changes cannot be rolled back. The routing table shows that detecting late shipments needs no
model at all. The 30-day plan gives the agent a dispatcher-level role, puts each slot change behind a one-click
approval and starts an append-only log. The 90-day plan moves prompts and tools behind the company's own layer and
builds a test set from past cases, so that the next contract renewal is a real choice.

## 10. What this does not do

- **It is not legal advice.** Contract terms and privacy law vary by country and sector. The skill flags those points
  for the institution's counsel and does not interpret them as final.
- **It states no vendor facts from memory.** Terms change. The skill says which clause to find and what a good answer looks like; the user reads the current version.
- **It recommends capabilities, not products.** An abstraction layer, a test set, an append-only log. It names no
  brand and sells nothing.
- **A review is a snapshot.** It reflects what was shown on the day. A new provider, a new agent permission or a
  changed contract can move a verdict, so the review should be repeated when the plan changes.
- **It depends on what it is told.** The skill cannot inspect a network or read a contract it was not given.

## 11. From diagnosis to remedy

Dominium is a diagnosis. It says where control leaks, how serious each leak is, and the cheapest fix. For the first
of the five, what leaves, Lumantir also builds a remedy: **VelumOS**, an open layer that replaces identifiers with
codes before anything goes out, runs the analysis on the real records where they are, and puts the names back only on
the person's own screen. Its first version runs in the browser; its thesis and architecture are in a companion paper.

The two are meant to work together. A Dominium review that finds personal data on R3 without stripping points to the
kind of control VelumOS provides. A VelumOS deployment is the kind of evidence that moves a Dominium score from 1 to 2.

## 12. Tell us where it falls short

This is a first version. The 18 checks, the gates and the route ladder are our current best judgement, and they will
improve with use. If you run AI, data, security or audit for a company or a public body and you try Dominium on a real
plan, we want to hear where the verdict felt wrong, which check was missing and which question you wished it had
asked.

---

*Lumantir · lumantir.com · contact@lumantir.com · Support the work: https://lumantir.com/en/donate/*
