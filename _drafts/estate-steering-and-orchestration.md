---
layout: post
title: "One Operator, Many Agent Repos: How the qte77 Estate Is Steered"
description: >-
  How a set of agent-run repos grew from 2025 eval projects into an estate with
  a steering model, what we kept of that model, and what we shelved.
excerpt: A short history of the qte77 repo set, from the 2025 eval repos to orchestrators and a goal loop, and the operating model that steers it. Most of the model is deliberately not built.
keywords: agentic estate, estate engineering, agent orchestration, operating model, eval-driven development, qte77
categories: [agents, ai, tooling]
---

**TL;DR.** Since 2026-06-18 we have called our set of repos an *estate*. This post traces how it
grew, from the 2025 eval repos through a spec pipeline that was taken apart into plugins,
orchestrators and fetchers, and describes how one person steers it: goals set from the top,
evidence traced from the bottom, intervention only on exceptions. Most of the steering model is
deliberately not built, and we say which parts and why.

## 1. Why an estate, not a repo

One repo with an agent in it is a tooling question. Many repos run by agents, with one human
responsible for all of them, is a governance question: who sets the goals, what counts as done,
and when does the human step in. We call the repo set an "estate" (the word has been in use in
[qte77/qte77 since 2026-06-18][pr109]) and the layer that governs it
*estate engineering*. The word "estate" is borrowed: the earliest outside use of "agent estate"
we could date is [AvePoint, 2026-08-14][avepoint]. Naming this as an engineering layer is our own
proposal (2026-11-29), described in our
[disciplines landscape][landscape] and not an established term.

## 2. 2025 roots: evals first

The oldest repos in the line are eval projects, created between 2025-01-01 and 2025-01-19:
`LM-Py-REP-Loop-legacy`, `HybridRAG-eval`, `VisAgent-Proto` and `Agents-eval`, the largest of the
four. All four are archived now. `agentic-market-research-to-gtm` (2025-08-12) was the first of
the `agentic-*` pipeline repos. Evaluating agents first is why the steering model below asks for
an eval before work starts.

![Timeline in five lanes from the January 2025 eval repos and the 2025-07-07 CABIO concept to
RAPID-spec-forge-legacy, claude-code-plugins and ralph-loop-cc-tdd-wt-vibe-kanban-template, the
polyforge-orchestrator, office-forge-orchestrator, doc-pipeline-engine and polyfetch-scrape
repos, and the qte77 operating model. Archived repos have dashed outlines.][lineage-light]{: .img-light}
![Estate lineage timeline, dark variant][lineage-dark]{: .img-dark aria-hidden="true"}

*Lineage of the estate, 2025 to 2026. Dates are repo creation dates from the GitHub API, checked
2026-11-30.*

## 3. Context engineering and the CABIO concept

`context-engineering-template-legacy` (first commit 2025-07-07) coined the BRD, PRD, FRD
pipeline and the "CABIO" vision. A correction we keep having to make: the only repo named CABIO
is from 2026 (`CABIO-test`, created 2026-02-26), not from 2025. It was renamed
`RAPID-spec-forge-legacy` and archived, with its last push on 2026-04-26.

## 4. From spec pipeline to parts

The spec pipeline was not kept as one product. Its parts were decomposed under the qte77
repo, which now acts as the META layer of the estate:

- spec methodology went into the spec-forge plugin in `claude-code-plugins` (created 2026-02-22);
- the implementation driver is `ralph-loop-cc-tdd-wt-vibe-kanban-template` (2026-01-18), with
  `research-ralphy` and `learnings-ralphy` as offspring;
- the dev and office cockpits became orchestrators (next section);
- a doc-search and memory plugin is planned.

The ralph template is older than RAPID. Going by the dates, it was carried into the line, not born
from it. That is our inference from the dates, not a stated fact of either repo.

## 5. Orchestrators and fetchers

`polyforge-orchestrator` (2026-03-17) is the dev cockpit and `office-forge-orchestrator`
(2026-03-27) the office one. `doc-pipeline-engine` (2026-04-20) and `polyfetch-scrape`
(2026-04-23) are the document and fetch pipelines. How these two relate to the two orchestrators
is not something we have verified, so we do not claim it here. There is no repo called
"officefetch": the office side is `office-forge-orchestrator` and the fetch side is
`polyfetch-scrape`.

## 6. Research as a feedback source

`ai-agents-research` (2026-03-08) is the research corpus for the estate, and the later
`agentic-grounded-persona-eval` and `agentic-signal-to-concept` (2026-08-29 and 2026-09-01)
extend the `agentic-*` eval line. The research repo is also where the estate-engineering idea was
written up against other work on loops and harnesses.

## 7. Steering: top-down goals, bottom-up evidence

The operating model, first committed on 2026-06-30, has one human steer the estate from the top:
set goals, approve at a few high-leverage gates, re-prioritise. Objective evidence flows back from
the bottom (code, story, spec, goal), so the operator steers by exception: intervene only when a
signal leaves its expected band, instead of inspecting everything. The first commit of the goal
operating loop followed on 2026-07-12. The loop is:

```text
goal -> plan (goal_id) -> parallel fan-out across repos -> eval-gated PRs -> exception review
```

Two details matter. An "exception" is a discrete, deterministic event, such as a key result with
no passing eval past its horizon, a stalled issue or an unlinked PR, surfaced by a weekly query.
It is not a statistical threshold. And silence has to mean on-track, not that the detector is
asleep, so the check needs its own liveness test. The estate also steers by goals and by outside
signals (merges into other people's projects, office outcomes such as an invoice paid), never by
its own contribution graph, because steering the graph turns cadence into farming.

## 8. What we shelved

Before building, we ran an adversarial pass (2026-06-28) that conceded every advantage to
existing tools and kept only what survived an independent red-team. Almost everything fell. The
fatal flaw was that an eval written by the operator who benefits from "achieved" is self-certified,
not independent. The one thing that survived is the forcing function: a written eval with a
target on a key result before any agent touches it. We also reworded the claim: "pre-committed"
is the honest word for the internal eval, "objective" is not.

The decision was to build a minimal spine that visibly works (a seed goals file, an eval gate of
about 50 lines, and a `goal_id` on plans) and to keep the rest shelved: the knowledge-bundle
format, the closed-world validation layer, the ontology file, automation of the learning ladder
and multi-tenant infrastructure. The record lists the revisit conditions, among them the gate
running across at least three closed key-result cycles and a second tenant closing its loop
without per-tenant cost blowing up. Its own meta-risk is the one to remember: building the spine
is the yak-shave the model exists to prevent. The full record is in the
[operating model][opmodel].

## 9. Lessons and what is next

- Write the eval before the work. It is cheap, and it is the only part of the model that
  survived the red-team.
- Do not call self-graded results objective. Anchor credibility on outside signals.
- Build what visibly works and shelve the rest in a decision record, so it is not proposed again
  from scratch.
- Dates in a lineage are easy to get wrong from memory (the CABIO year is an example), so
  check them against the API.

**Next: a system of estates.** Our working term for steering many separately run estates, each
with its own guardrails, KPIs and owner, instead of one. It is our own term, and we are still
verifying the systems-engineering prior art (system of systems) before claiming anything about it.

[pr109]: https://github.com/qte77/qte77/pull/109
[avepoint]: https://www.avepoint.com/topics/ai-agent-management
[landscape]: https://github.com/qte77/ai-agents-research/blob/main/docs/sdlc-lcm/agentic-engineering-disciplines-landscape.md
[opmodel]: https://github.com/qte77/qte77/blob/main/docs/operating-model.md
[lineage-light]: /images/estate-lineage-light.svg
[lineage-dark]: /images/estate-lineage-dark.svg
