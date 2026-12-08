---
title: "I Built a Software Factory. Its First Act Was to Refuse Its Own Work."
excerpt: "MAMBO is an AI software factory: mostly autonomous, managed build orchestration. The best thing it ever did was say no."
date: "2026-12-07"
author: "Mario Guerra"
category: "AI"
tags: ["AI", "Software Factory", "Agents", "Rust", "Governance"]
blogpost: true
coverImage: "/images/blog/i-built-a-software-factory/sparky-loves-mambo.jpeg"
---

> **A coding agent is a power tool. [MAMBO](https://mambo.build) is the factory that operates it, and merges its own work when the evidence bar clears.**

The first time my software factory ran end-to-end on live models, it was supposed to plan its own next feature. The pipeline came up clean: streaming transport worked, budgets metered, every step landed on a hash-chained evidence record.

Then the critique gate (the adversarial stage that decides whether a plan is good enough to build) refused to pass the plan. Three times. Then it escalated to me and stopped.

It was right. The critique stage's instructions demanded source-level verification: *read the code, trace the call sites, don't approve claims you haven't checked*. But the frozen contract feeding that stage supplied only the plan and a symbol map.

No source. No tools. A model honestly following its instructions had exactly one correct move: refuse, write down why, and wake a human. That's what it did, with a cryptographic receipt.

Most "I built an agent pipeline" posts end with *and it worked*. Mine ends with the system declining to lie about what it could verify. That refusal is the whole thesis, so let me back up.

---

## Why build a factory at all

Two years of AI-assisted development taught me a pattern I published as the [SOLO Protocol](https://marioguerra.xyz/solo-protocol/): a manual loop (`architect → critique → revise → gate → tickets → code → review → fix → test`) that one person drives by hand. It works. It also doesn't scale past the person driving it.

So the question behind **MAMBO** (*Mostly Autonomous, Managed Build Orchestration*) was never "can a model write code?" It obviously can.

The question was: **what happens when the human leaves the inner loop, but stays on the governance loop?** Can you build a *process* around probabilistic workers that produces output you can trust, not because you watched every step, but because the process proves what it did?

That's a manufacturing question, not a prompting question. Real factories don't trust their machines; they measure them. They run on lot traceability, QA gates, andon cords, and calibrated equipment.

And the enterprise blockers to agentic development were never about code quality either. They're these five questions:

1. **Who approved this?**
2. **What did it cost?**
3. **What did it touch?**
4. **How do I audit it?**
5. **How do I turn it off?**

> **Your agent harness has no answer to those five questions.** Those questions *are* this product.

---

## What MAMBO is

MAMBO is a governed, evidence-producing pipeline that turns a work ticket into a draft pull request. It plans, builds, reviews, tests, and publishes changes while humans supervise *through policy* rather than reviewing every step.

Under the hood, it's a Rust control plane (durable workflows on Restate, Postgres for evidence) driving disposable execution sandboxes. It consumes coding agents rather than competing with them; the builder stage can be any agent.

Asking "why not just use a coding agent?" is like asking "why would I need CI when I have a compiler?"

| Agent harness | MAMBO |
|---|---|
| Transcript you can scroll | **Hash-chained, tamper-evident evidence:** every verdict, artifact, and model call replayable |
| "Watch your API bill" | **Enforced spend governance:** daily ceiling, atomic reservations, fail-closed |
| Agent grades its own homework | **Adversarial pipeline:** separate stages and verdicts; evaluating model provably differs from authoring model |
| You are the safety system | **Policy-governed autonomy:** risk tiers, human-approval escalations, audited kill switch |
| Vendor's product, vendor's models | **Model independence:** swappable commodity models behind a metered gateway |
| Needs a human driving | **Runs when nobody's watching:** operator-by-exception; escalates only when policy demands it |

A few design choices do disproportionate work:

### Every probabilistic step runs inside a deterministic envelope

Between stages: typed JSON-Schema contracts, budget clamps, checkpoints, and a defined failure path. This is also why the factory is built in Rust, and why it builds itself in Rust.

Rust's strictness is a factory feature, not a taste preference. Ownership, exhaustive matching, and `clippy` with warnings promoted to errors mean the sloppy-but-runs code a model can sneak past a dynamic language simply does not compile. And because `cargo test` ships with the toolchain, "write the tests" isn't an instruction a model can quietly skip.

The compiler is a free, instant, incorruptible first reviewer that runs before any model or human spends a cent. The same pattern repeats at every layer:

- **Schema** around the stage envelope
- **Clamp** around spend
- **Hash chain** around history
- **Gate** around every verdict

### Autonomy is earned, not configured

A written policy computes how much human approval each change needs from two inputs: its risk tier (derived from declared blast radius; no declared paths means the strictest tier, fail-closed) and the factory's measured track record.

The factory earns reduced supervision the way a new hire does:

- **Loosens one notch at a time:** only after thirty straight outcomes with zero reverts and zero policy violations.
- **Snaps back immediately** on any failure.
- **Never drops to zero:** a permanent 10% human spot-check floor stays in place.

No workflow hardcodes "a human approves here."

### Everything fails closed, and failure is cheap

- **Missing context:** died deterministically before a single model token was spent (`$0.00`, honest `abandoned` outcome on the chain).
- **Ungrounded plan:** held by critique four consecutive times and escalated (`$0.68` total).

Compare that to what your harness spends before you notice it's going sideways.

### When doubt or risk spikes, it parks and wakes a human

Every escalation arrives with a cryptographic receipt. Escalation isn't failure; it's the supervised half of supervised autonomy doing its job.

> **And it's real: MAMBO builds itself.** Its own features are planned, critiqued, built, reviewed, and published through its own pipeline, with every verdict and dollar on the evidence chain. More than three hundred ticket-tagged commits on main carry code written by mid-tier models operating under its rules.

---

## What it taught me

Seven phases of build (specs frozen through adversarial critique, then the planning loop, execution loop, publication guards, operations, and governance) produced a [field guide's worth of lessons](https://github.com/mario-guerra/mambo/blob/main/docs/software-factory-field-guide.md). Here are the six that cost the most.

### 1. Adversarial critique converges, if the freeze criterion is mechanical

Before any factory code existed, the architecture package went through ten rounds of adversarial review with one hard rule: frozen only at *zero material findings in a round*.

```text
Findings per round: 10 → 8 → 10 → 8 → 6 → 6 → 5 → 8 → 3 → 0
```

The recurring meta-defect was that **each round's flaws lived in the text the previous round's fixes added**: confident prose describing enforcement nothing enforced. The reviewer also caught the architecture citing platform features that don't exist (a GitHub idempotency API, per-tier branch protection).

LLMs will confidently encode capabilities your platform doesn't have. Adversarial review is how you find out before production does.

### 2. A cheap model's best behavior is knowing when not to act

The build rule for every ticket: *when blocked, stop and escalate; never interpret, never work around.*

Across every builder run, there were zero locked-file violations, and every escalation raised was legitimate: frozen schemas that genuinely couldn't express a required outcome, and missing routing prices the model rightly refused to invent. Not one hallucinated blocker.

You don't get this by trusting models. You get it by making *stopping* the cheapest, most rewarded path.

### 3. Tests lie; live verification doesn't

Unit tests stayed green through two real bugs:

- **The `.git/` ingestion trap:** The repo scanner was happily ingesting git's internal bookkeeping. Most of what it read was the contents of `.git/`, invisible in tests because worktrees have a `.git` pointer *file*, not a directory.
- **Stale deployments:** Deployed services ran two days and nine merges stale because `restart ≠ redeploy`. A SQL query against live evidence caught it, not an outage.

Every merge now requires verification against the real running system, and "merge implies redeploy" is policy.

### 4. Lint your prompts against your contracts

That opening refusal was a *consistency bug between two frozen artifacts*: a skill demanding verification and a contract providing no means to verify.

A verification mandate without verification means produces exactly two outcomes, rubber stamps or refusals, and you'd better know which one your system prefers. Nothing type-checks the promises in your prompts against the data your contracts deliver. Treat instructions and contracts as one artifact and review them together.

### 5. The gates catch their author, and that's the point

The ticket linter (a deterministic, offline grammar check that refuses malformed work before any model token is spent) rejected five tickets *I* wrote, in one day. The build stayed red until I conformed my own documents to the grammar I'd commissioned.

Discovery and critique gates have also falsified my ticket text with source evidence four times, once catching a self-contradictory invariant for ten cents before a line of code was written.

A quality gate is working when its author gets caught by it and fixes the artifact instead of the gate.

### 6. Hash-chaining is tamper-evidence, not permanence

MAMBO's evidence store is hash-chained: every record carries a digest of the record before it, so if anyone edits history, the chain stops verifying. I let that property feel like durability. It isn't.

Within hours of the monitoring service deploying, a Docker VM reset wiped the host's disk, and the entire evidence store, chain and all, was simply gone. A hash chain proves history wasn't *altered*; it does nothing to stop history from being *deleted*.

The monitoring service earned its keep on day one: it fired through the outage, kept alerts deduplicated instead of spamming through recovery, and recorded the all-clear. Backups with verified restore shipped the next week as an ordinary ticket through the factory's own pipeline, and the project's gap ledger permanently records that the durability claim was false until they did.

Know which property your cryptography actually buys.

---

## Try it

MAMBO is open source (MIT). The golden path is local-first: no cloud account, no GitHub app, no vendor lock-in. Clone, one secret, compose up.

### The unit of work: a typed ticket

Every run starts with a **ticket**, a markdown work order with a fixed grammar. Each ticket declares:

- Why the change matters and the numbered required changes
- Checkbox acceptance criteria
- An explicit **out-of-scope** list (forbidden even if trivially easy)
- An exhaustive list of permitted new dependencies (anything unlisted is forbidden)
- Every seam offline tests stub, paired with the live check that covers it (on newer tickets)

A deterministic linter enforces that grammar fully offline (no model, no network, no database):

- Required sections present and in order, with a closed status vocabulary
- At least one checkbox criterion and well-formed `file:line` citations
- A provenance tag on every enforced numeric limit (where did this budget number come from, and who ratified it?)

Malformed work dies with a compiler-style diagnostic (`path:line:column: rule-id: message`) before a single model token is spent.

Grab the [canonical template](https://github.com/mario-guerra/mambo/blob/main/docs/operations/ticket-template.md) for the full grammar, or use the repo's [ticket-drafting workflow](https://github.com/mario-guerra/mambo/blob/main/.agent/workflows/draft-ticket.md) with your own agent. It interviews you for the problem, observable done state, and boundaries, verifies every claim against the real code, and hands back a lint-clean ticket. For a real example, [SALSA-3-23](https://github.com/mario-guerra/mambo/blob/main/docs/tickets/phase-3/SALSA-3-23-backup-dr.md) is the 119-line ticket that shipped the backup system from lesson 6 (SALSA is the original working name for this project).

### Run the pipeline

```bash
docker compose -f infra/compose/docker-compose.yml up -d

mambo ticket lint my-ticket.md   # grammar check: exit 0, or actionable diagnostics
mambo submit my-ticket.md        # intake → plan → critique → gate →
                                 # policy approval → build → review → test
mambo publish <request-id>       # verified result tree → local review branch,
                                 # or --target github for a draft PR
```

One command drives the pipeline to the terminal record. When policy demands a human (a risk tier above earned autonomy, a critique that won't converge, a budget breach), the run parks and `mambo escalation list` shows exactly what needs deciding.

### Answer the five questions at any moment

```bash
mambo runs            # every run: stage, spend, status
mambo runs spend      # cost per ticket, from attribution actuals
mambo escalation list # everything waiting on a human
mambo verify-chain    # recompute the evidence hash chain, end to end
mambo kill <id>       # stop a run; the kill itself becomes evidence
```

Start at [mambo.build](https://mambo.build), or go straight to the [repo](https://github.com/mario-guerra/mambo). If you're evaluating agent platforms, read the [field guide](https://github.com/mario-guerra/mambo/blob/main/docs/software-factory-field-guide.md). It's the document I wish I'd had before starting, including the build-order list I'd follow if I started again.

> **The factory's most valuable behavior isn't writing code.** It's refusing to approve what it cannot verify, stopping when it's out of bounds, and proving, cryptographically, everything it did and everything it merely claimed. That's the difference between a demo and infrastructure.

Ask your harness for its incident ledger.
