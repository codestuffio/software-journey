# Product roadmap

Software Journey helps developers and AI agents understand a repository from evidence they can inspect. This roadmap orders independently demonstrable milestones. It is a planning guide, not a contract for delivered behavior; OpenSpec capability specs remain the source of truth for implementation.

Last reviewed: 2026-12-25. Work items are GitHub issues on the [software-journey roadmap project](https://github.com/orgs/codestuffio/projects/36).

## Goals

Stated in [product direction](product.md):

1. Help a developer understand a repository well enough to make a first useful change.
2. Give agents a compact, inspectable way to find the evidence they need before changing code, through the same evidence the interface shows.
3. Stay local-first. Hosted AI is optional and only runs after explicit approval of the exact payload.
4. Keep observed facts, quoted documentation, inferences and unknowns distinguishable, with citations pinned to a revision.
5. Measure before claiming: compare retrieval with direct repository exploration on answer quality, tokens, tool calls, latency and cost. "Do not claim savings until measured."

Inferred, not written down as goals anywhere in the repository:

- *Inferred from the November commits (#28, #32, #33):* walkthroughs that are generated per release, updated chapter by chapter, and published as a release asset from GitHub Actions.
- *Inferred from work that is only in the owner's local checkout ([#39](https://github.com/codestuffio/software-journey/issues/39)):* opening any local repository directly in the web app, narrated walkthroughs with follow-up questions, GitHub issue and pull request evidence, and a player for published release walkthroughs.
- *Inferred from the 12 capability specs and 13 OpenSpec changes:* the repository also serves as a trial of spec-driven development with agents.

Whether these become goals is an [open question](#open-questions-for-the-owner).

## Non-goals

From [product direction](product.md) ("Outside the first release") and `AGENTS.md`:

- Hosted multi-tenant GitHub ingestion, accounts, billing and continuous indexing.
- Executing analyzed code, or modifying code autonomously.
- Exhaustive whole-history analysis.
- A vector database, queue, database, authentication service or model abstraction before a specification justifies it.
- Sending repository content to a model by default.
- Next.js.

## Now / Next / Later

### Now

Aimed at the week of 2026-12-28.

| Order | Work | Issue | Who |
| --- | --- | --- | --- |
| 1 | Push the walkthrough work that exists only in the owner's checkout, so it is backed up and reviewable. | [#39](https://github.com/codestuffio/software-journey/issues/39) | Owner |
| 2 | Clear the seven open Dependabot pull requests, the TanStack group first. Do this before the walkthrough work lands. | [#41](https://github.com/codestuffio/software-journey/issues/41) | Agent |
| 3 | Archive the four completed OpenSpec changes so `openspec/specs/` matches `main`. | [#40](https://github.com/codestuffio/software-journey/issues/40) | Agent |
| 4 | Correct `SECURITY.md`, `.env.example` and `docs/architecture.md`, which still describe the September scaffold. | [#42](https://github.com/codestuffio/software-journey/issues/42) | Agent |

### Next

| Work | Issue | Who |
| --- | --- | --- |
| Decide what happens to PR #31 and the `journey` branch; make `verify` a required check; remove merged branches; enable a private reporting channel. | [#44](https://github.com/codestuffio/software-journey/issues/44) | Owner |
| Run one real answer-comparison trial, or drop the evaluation gate on purpose. | [#43](https://github.com/codestuffio/software-journey/issues/43) | Owner, then agent |
| Land the release walkthrough player and whichever parts of the repository walkthrough slice the owner keeps, one pull request per OpenSpec change. | Not filed. Depends on [#39](https://github.com/codestuffio/software-journey/issues/39). | Agent with review |
| Write acceptance records under `docs/acceptance/` for R10 to R12. | Not filed. | Agent |

### Later

Nothing here is scheduled.

- R8, larger local repositories, and R9, shared or hosted use. Both deferred; see [Deferred scaling work](#deferred-scaling-work).
- An MCP adapter over bounded retrieval. [Product direction](product.md) milestone 4 says "then an MCP adapter if useful"; R5 excluded it "until the retrieval contract proves useful".
- Language-aware indexing. Product direction recommends TypeScript and JavaScript first.
- *Inferred:* making the release walkthrough workflow usable from other repositories.

Security hardening is handled on the organization's private security board, not in this public tracker.

## Working rules

- Build one milestone slice at a time. A slice needs a usable outcome, a clear scope boundary, and acceptance evidence.
- Create an OpenSpec change before implementing a new user-visible capability or changing an established behavior.
- Keep a roadmap entry broad. Requirements, design decisions, and implementation tasks belong in its linked change.
- Mark an entry done only when its acceptance evidence is recorded and its capability specs match the implementation.

## Delivered milestones

### Evidence pipeline (R1)

| ID | Milestone | Outcome | Scope boundary | Depends on | Status | OpenSpec change |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | Local repository evidence | A user can create a deterministic, bounded snapshot of a committed local checkout and see its coverage. | No model calls, remote cloning, code execution, or web explorer. | — | complete | Archived 2026-09-20 |

**Exit evidence:** synthetic repositories demonstrate exclusions, source references, bounded history, failure handling, and deterministic output. A pinned OpenSpec checkout produces a snapshot with manually resolvable sample citations.

### Explorable evidence (R2 to R4)

| ID | Milestone | Outcome | Scope boundary | Depends on | Status | OpenSpec change |
| --- | --- | --- | --- | --- | --- | --- |
| R2 | Snapshot explorer | A developer can open a local snapshot, browse repository and documentation evidence, and inspect cited paths. | No generated tutorial content or agent-facing protocol. | R1 | complete | [`Archived 2026-09-20`](../openspec/changes/archive/2026-09-20-explore-local-snapshot/) |
| R3 | Workflow trail | A developer can follow one real workflow through entry point, specification, implementation, tests, and selected history. | One curated workflow per snapshot; no broad architecture inference claims. | R2 | complete | [`Archived 2026-09-22`](../openspec/changes/archive/2026-09-22-trace-openspec-change-workflow/) |
| R4 | Evidence evaluation baseline | The project can check expected evidence availability and citation metadata for five fixed repository questions. | Evaluation harness and curated answers only; no provider integration required. | R1, R3 | complete | [`Archived 2026-09-24`](../openspec/changes/archive/2026-09-24-evidence-evaluation-baseline/) |

**Exit evidence:** the pinned OpenSpec demonstration supports a developer tracing one workflow in the interface. The evaluation set records expected source references at a fixed revision. It checks citation metadata and evidence availability; semantic answer quality and behavior changes over history remain unmeasured.

### Learning and agent work (R5 to R7)

| ID | Milestone | Outcome | Scope boundary | Depends on | Status | OpenSpec change |
| --- | --- | --- | --- | --- | --- | --- |
| R5 | Bounded agent retrieval | An agent can request versioned repository context by area or source reference, with coverage and truncation metadata. | Start with captured documentation and workflow evidence; no MCP transport until the retrieval contract proves useful. | R1, R4 | complete | [`retrieve-local-evidence`](../openspec/changes/archive/2026-09-24-retrieve-local-evidence/) |
| R6 | Guided learning | A developer can work through evidence-backed tutorial steps and deeper explanations. | Generated explanations remain optional and clearly distinguish facts, quotes, inference, and unknowns. | R3, R4 | complete | [Archived 2026-09-24](../openspec/changes/archive/2026-09-24-learn-openspec-workflow/) |
| R7 | Optional assisted explanations | A user can approve selected source snippets for a provider-backed explanation with a visible cost and cancellation boundary. | No automatic source transfer, accounts, or multi-tenant service. | R4, R6 | complete; simulated-provider validation | [Archived 2026-09-24](../openspec/changes/archive/2026-09-24-explain-selected-evidence/) |

**Delivered acceptance:** retrieval preserves selected evidence and byte limits; the authored lesson and optional report viewer pass browser tests; the provider consent and failure paths pass simulated-transport tests.

**Remaining evaluation gate:** controlled live trials must establish semantic answer quality, account costs, and any context savings. The implemented milestones do not establish those outcomes.

R5 bounded local retrieval is implemented, verified, and archived. R6 now includes one authored, source-cited OpenSpec lesson. R7 adds payload-approved optional explanations and local report viewing. Provider tests use simulated responses; no live provider or semantic-quality evaluation has run. R5 acceptance checks evidence correctness and response budgets. Semantic answer quality, historical behavior-change examples, and token or cost comparisons need later evaluation work.

### Evaluation stretch: compare recorded answers

The local `compare-answers` command adds a five-question rubric, human review bindings, and paired resource reports. [Trial instructions](answer-evaluation.md) describe local preparation and measurement. The four current OpenSpec questions resolve against captured sources. The historical behavior-change question now resolves with matching before/after source sidecars; without them it remains unavailable. [Pinned acceptance](acceptance/answer-evaluation.md) records 5/5 available cases with sidecars versus 4/5 without. Synthetic comparisons validate report behavior only; real participant/provider trials, account costs, and measured savings remain open.

OpenSpec changes: [`measure-evidence-answer-quality`](../openspec/changes/archive/2026-09-25-measure-evidence-answer-quality/) and [`capture-selected-source-evidence`](../openspec/changes/archive/2026-10-21-capture-selected-source-evidence/).

### Walkthroughs in GitHub Actions (R10 to R12)

Added to this roadmap on 2026-12-25 from the merged pull requests. These entries are implemented on `main` but do not yet meet this roadmap's own rule for "complete": their OpenSpec changes are not archived and no acceptance record exists under `docs/acceptance/`.

| ID | Milestone | Outcome | Scope boundary | Depends on | Status | OpenSpec change |
| --- | --- | --- | --- | --- | --- | --- |
| R10 | Incremental walkthrough plan | A pull request from `main` into `journey` shows which walkthrough chapters need an update, which are reuse candidates, and the estimated token and model cost. | Planning only; no model credentials or model tokens. | R1 | implemented ([#28](https://github.com/codestuffio/software-journey/pull/28), [#30](https://github.com/codestuffio/software-journey/pull/30)); change not archived | [`plan-incremental-walkthrough`](../openspec/changes/plan-incremental-walkthrough/) |
| R11 | Release walkthrough | A qualifying published release gets a previewed, approved, citation-checked `software-journey.md` asset; unchanged chapters are reused. | Generation only after an approval digest on a manual run from the default branch. | R10 | implemented ([#32](https://github.com/codestuffio/software-journey/pull/32), [#35](https://github.com/codestuffio/software-journey/pull/35)); change not archived | [`publish-release-walkthrough`](../openspec/changes/publish-release-walkthrough/) |
| R12 | Federated provider authentication | The approved release job authenticates to Anthropic with GitHub OIDC and Workload Identity Federation instead of a stored API key. | GitHub-hosted generation only; the local command still reads an API key from the environment. | R11 | implemented ([#33](https://github.com/codestuffio/software-journey/pull/33), [#34](https://github.com/codestuffio/software-journey/pull/34)); change not archived | [`federate-release-anthropic-auth`](../openspec/changes/federate-release-anthropic-auth/) |

**Evidence so far:** release [`v2.0.0`](https://github.com/codestuffio/software-journey/releases/tag/v2.0.0) carries a `software-journey.md` asset attached by the release workflow on 2026-11-17. The change plan runs on [#31](https://github.com/codestuffio/software-journey/pull/31). Unit tests cover the planner, the release policy and the federation client (`tests/journey-plan.test.ts`, `tests/journey-release.test.ts`, `tests/anthropic-wif.test.ts`).

## Deferred scaling work

| ID | Milestone | Outcome | Scope boundary | Depends on | Status | OpenSpec change |
| --- | --- | --- | --- | --- | --- | --- |
| R8 | Larger local repositories | The analyzer and explorer remain responsive within published limits on representative large repositories. | Add indexing, storage, or background work only when measurements justify them. | R1, R2 | deferred | — |
| R9 | Shared or hosted use | Teams can use a managed service with deliberate identity, storage, privacy, and operational boundaries. | No accounts, billing, continuous indexing, or hosted ingestion before a separate product decision. | R5, R7, R8 | deferred | — |

## Tracker reconciliation

Checked on 2026-12-25. Before that date the repository had no issues; open OpenSpec changes and open pull requests were the only tracker.

| Item | Tracker state | What the code shows | Action |
| --- | --- | --- | --- |
| OpenSpec change `plan-incremental-walkthrough` | Active in `openspec/changes/` | Tasks 4 of 4 ticked; merged in [#28](https://github.com/codestuffio/software-journey/pull/28) (`535ab7a`) | Archive ([#40](https://github.com/codestuffio/software-journey/issues/40)) |
| OpenSpec change `publish-release-walkthrough` | Active | Tasks 4 of 4 ticked; merged in [#32](https://github.com/codestuffio/software-journey/pull/32) (`4076a08`) | Archive ([#40](https://github.com/codestuffio/software-journey/issues/40)) |
| OpenSpec change `federate-release-anthropic-auth` | Active | Tasks 3 of 3 ticked; merged in [#33](https://github.com/codestuffio/software-journey/pull/33) (`36be6db`) | Archive ([#40](https://github.com/codestuffio/software-journey/issues/40)) |
| OpenSpec change `guided-learning` | Active | Tasks 4 of 4 ticked; `openspec/specs/guided-learning/` and the archived `2026-09-24-learn-openspec-workflow` already exist | Check for duplication, then archive ([#40](https://github.com/codestuffio/software-journey/issues/40)) |
| [#31](https://github.com/codestuffio/software-journey/pull/31), `main` into `journey` | Open since 2026-11-13 | A standing trigger for the change plan, not a change awaiting review; `v2.0.0` has since been published | Owner decision ([#44](https://github.com/codestuffio/software-journey/issues/44)) |
| [#18](https://github.com/codestuffio/software-journey/pull/18), TanStack group | Open since 2026-10-20 | Checks green and mergeable on 2026-12-25 | Merge ([#41](https://github.com/codestuffio/software-journey/issues/41)) |
| [#27](https://github.com/codestuffio/software-journey/pull/27), vite 8.3.5 | Open since 2026-10-24 | Newer 8.3.x patch releases exist | Replace with a newer bump ([#41](https://github.com/codestuffio/software-journey/issues/41)) |
| "Distribution license" in `docs/product.md` | Listed as a question to settle | MIT chosen in `cacc1f5` (2026-09-25) | Corrected in the 2026-12-25 documentation update |
| "Remaining evaluation gate" (below) | Open since September | Tooling complete; only synthetic comparisons have run | Owner decision ([#43](https://github.com/codestuffio/software-journey/issues/43)) |

Human-gated issues: [#39](https://github.com/codestuffio/software-journey/issues/39), [#43](https://github.com/codestuffio/software-journey/issues/43) and [#44](https://github.com/codestuffio/software-journey/issues/44) carry `ready-for-human`. No issue is labelled `ready-for-agent` while only a human step remains.

## Open questions for the owner

1. Is the walkthrough work in the local checkout meant to land? Five OpenSpec changes there have every task ticked (`open-repository-walkthrough`, `narrated-workflow-walkthrough`, `generate-follow-up-walkthrough`, `attach-github-evidence`, `branch-to-recorded-command-demo`), and a release walkthrough player sits on a separate local branch. None of it is on a remote. ([#39](https://github.com/codestuffio/software-journey/issues/39))
2. Which direction leads now: the local explorer and lesson, agent retrieval (and possibly an MCP adapter), or release walkthroughs generated in GitHub Actions? The Now list above assumes walkthroughs, because that is where all work since November went.
3. Should the release walkthrough workflow become something other repositories can use, or stay a trial inside this one?
4. Is [#31](https://github.com/codestuffio/software-journey/pull/31) meant to stay open as the change-plan trigger? ([#44](https://github.com/codestuffio/software-journey/issues/44))
5. Will the live evaluation trial be run, with which provider and what budget? `explain` pins OpenAI `gpt-4.1-mini-2025-04-14`; the walkthrough planner prices against an Anthropic model. ([#43](https://github.com/codestuffio/software-journey/issues/43))
6. The local slice contains recorded audio and video. May they be published under MIT, and do they belong in git or as release assets?
7. The local checkout also holds an unstarted proposal, `hackathon-contribution-coach` (0 of 41 tasks). Keep it as a future direction or discard it?
8. Is the project still active? Nothing has merged since 2026-11-17. If the walkthrough trial answered the question it was built to answer, this roadmap should say the project is paused and what resuming would involve.

## Architecture triggers

Keep the current modular local application while the product proves its workflow. Revisit infrastructure only when evidence calls for it:

| Trigger | Next decision |
| --- | --- |
| Snapshot queries become complex or slow with versioned files | Evaluate SQLite as the local snapshot index. |
| Analysis makes the interface unresponsive or requires independent cancellation | Specify a local worker boundary and job lifecycle. |
| Retrieval evaluations show path and text search are insufficient | Specify a retrieval index with evaluation gates before adding embeddings. |
| Multiple users need shared, concurrent writes or hosted snapshots | Specify service ownership, a client/server database, identity, and durable jobs together. |
| Provider requests need repeatability or cost control | Specify consent, budgets, idempotency, timeouts, cancellation, and audit metadata. |

## Review cadence

Review this roadmap at the end of each completed milestone and when an active change changes a milestone boundary. Update the roadmap first when scope shifts, then reconcile linked OpenSpec changes.
