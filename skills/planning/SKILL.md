---
name: planning
description: "Use when writing a repo implementation plan; saves it."
license: MIT
compatibility: "Agent Skills-compatible coding agents; requires repository access and native subagent delegation permitted for the selected scope."
metadata:
  author: "Daniil(Ngoroth) and Bes"
  version: "2.3.0"
---

# Planning

Create a concrete implementation plan grounded in the current repository. Planning ends with a saved plan; it does not include implementation.

## Rules

- Treat the repository as read-only except for the final plan file under `docs/plans/`.
- Required decisions belong to the responsible party identified by the user's chosen process or supplied task context, whether a person or automated participant. Executing this skill does not confer that authority; report missing responsibility or decisions and reuse applicable decisions already supplied.
- Reuse approved decisions from the conversation and any relevant brainstorm record. Do not reopen settled questions without new evidence.
- Ask only when the answer can materially change the plan.
- Write a plan only after every material decision that can change its scope, approach, task graph, dependencies, compatibility, failure behavior, or acceptance criteria is settled. Do not use the plan to make those decisions later.
- A plan must be linear and executable as written. Do not include alternative approaches, `TBD`, "choose during implementation", decision gates, or conditional task branches whose outcome changes downstream implementation.
- Distinguish repository facts, agent recommendations, assumptions, and decisions from the responsible party.
- Prefer the smallest solution that satisfies the acceptance criteria. Apply YAGNI and avoid premature abstraction.
- Never require the implementer to guess when work is complete. Give every task explicit, observable completion criteria.
- Keep plan authorship separate from review: the planning session changes plan content, while an independent review session changes only review metadata and `PLAN-REVIEW` annotations.
- Do not modify source, tests, or configuration. Do not commit, push, or implement under this skill; subsequent work requires applicable authorization from the responsible party.

## Decision cards

Ask simple, self-contained questions directly. If a decision would require rereading the conversation, use a short Markdown card:

- **Topic** — in 1–2 sentences, recall the goal, relevant facts or agreements, and what depends on the answer.
- **Question** — ask for one concrete decision.
- **Options** — when useful, label 2–4 choices A, B, etc. State the consequence of each choice and put the recommendation first with a reason. Accept a custom answer.

Group independent clarifications in one numbered message so a reply like `1A, 2B` works. Wait to ask follow-ups that depend on an answer. Leave skipped decisions open. Keep optional remarks and change summaries separate from requests for a decision.

## Workflow

### 1. Understand the work

1. Find the repository root, preferably with `git rev-parse --show-toplevel`. If it cannot be identified, ask for its path.
2. Read applicable instructions (`AGENTS.md`, `CLAUDE.md` when present),
   related brainstorm records, and enough repository overview to identify
   the areas relevant to the settled scope.
3. Complete the delegated research gate below before clarifying plan decisions
   or writing implementation tasks.
4. Briefly summarize the goal, scope, acceptance criteria, constraints, and any decisions that still prevent planning.

#### Delegated research gate

- Use the harness's actual subagent-spawning tool. Prefer a read-only
  codebase exploration agent when available; a role description or research
  performed by the main agent does not count as delegation.
- Give each researcher one bounded question, relevant repository areas,
  and the settled scope and decisions. Run independent investigations
  concurrently when supported. Do not require a fixed agent count,
  assign whole-repository surveys, or delegate plan authorship.
- Require concise findings with inspected paths and symbols, existing
  patterns, affected contracts, dependencies, tests, build configuration,
  verification commands and useful history, and material unknowns.
  Distinguish inspected facts from inference. Researchers must not edit files,
  run builds or tests, install dependencies, or mutate external state.
  Return findings in the session without creating repository research artifacts.
- Wait for the required investigations to complete, inspect their findings,
  and verify decisive source references yourself. Reconcile conflicting
  findings. Identify which subagent investigated each area when summarizing
  the research. Do not invent paths or commands.
- Before dispatch, check the same task's brainstorm findings. Reuse an area
  only if you can identify its delegated source, verify the cited code and
  contracts against the current tree, and confirm the findings cover the
  planning question. A design summary alone is insufficient. Distinguish
  reused findings from new investigations. If everything checks out, no
  new dispatch is needed. Delegate only missing, changed, disputed or
  unverifiable areas, including after clarification.
- If required delegation is unavailable, fails, or is prohibited by higher-priority
  policy for this scope, report the exact limitation and stop before decision
  clarification or plan writing. Do not silently substitute solo research,
  claim unperformed delegation, or manufacture additional tasks to make
  delegation permissible.

### 2. Pass the decision-readiness gate

When explaining an unresolved issue that affects planning, distinguish:

- **Ambiguity:** multiple plausible interpretations would change the plan.
- **Contradiction:** relevant requirements, repository behavior, tests, or documentation conflict.
- **Blocker:** a required decision, artifact, dependency, access, or feasibility evidence is missing, preventing a safely executable plan.
- **Risk:** planning can proceed, but an identified failure possibility needs mitigation or validation.
- **Assumption:** a stated, non-material default that does not require a responsible-party decision.

For each material issue, briefly state the evidence or missing information,
its consequence, whether it blocks planning, and the recommended resolution
or mitigation. A contradiction is not automatically a blocker.

Resolve material ambiguities and contradictions before writing. Record
non-blocking assumptions under `Context and constraints`, and residual risks
with their selected mitigations under `Risks and mitigations`. Do not label
a material unresolved decision as an assumption or risk to bypass the
decision-readiness gate.

Use these distinctions only when useful; no mandatory table, separate issue
register, or empty “no blockers” section is required.

Clarify only material gaps such as:

- intended behavior and explicit non-goals;
- compatibility or migration requirements;
- error and edge-case behavior;
- testing expectations and the intended quality level (reuse the brainstorm decision);
- rollout or external dependencies.

Before writing, confirm that the selected scope and approach already determine:

- component boundaries and integration points;
- technology, provider, dependency, protocol, data-format, and version choices that affect the tasks;
- compatibility, migration, persistence, security, privacy, and failure behavior where relevant;
- rollout, rollback, external prerequisites, verification strategy, and the observable quality bar.

Ask the responsible party one focused question per isolated gap. When several connected decisions remain, alternatives require design tradeoffs, or feasibility evidence is missing, recommend `$brainstorm` and stop without creating a plan. State exactly which decisions or evidence the brainstorm must settle.

If the responsible party intentionally defers a material decision, do not move it into the plan. Explain that planning is blocked until the decision is made or the undecided work is removed from the plan's scope.

### 3. Select the approach

If the approach was already approved during brainstorming, use it unless repository evidence contradicts it.

Otherwise, when meaningful alternatives exist:

1. Present 2-3 genuinely different approaches.
2. Lead with the recommendation and summarize benefits, costs, and risks.
3. Obtain the approach decision from the responsible party, who may select, combine, or reject the options. Use an already supplied decision when applicable before writing the final plan.

Skip artificial alternatives when there is one clear path or an applicable decision already specifies the implementation method.

Do not save a plan until one approach is selected and every material consequence for the task graph and acceptance criteria is resolved. Repository inspection may establish facts, but implementation must not be tasked with discovering which architecture, dependency, provider, model, schema, migration strategy, or product behavior the plan should use.

### 4. Write the plan

Create exactly one file for the planning session:

`docs/plans/YYYY-MM-DD-HHMM-<task-slug>.md`

- Use the user's local date and time when available.
- Use a short lowercase ASCII kebab-case slug.
- Never overwrite an unrelated file; append `-2`, `-3`, and so on when needed.
- If the same conversation revises the same plan, update the same file and refresh `Updated`. After review has started, also follow the review-revision rules below.
- Write in the conversation's language and preserve technical identifiers exactly.

Each task should be one small, reviewable logical unit. Order tasks by dependency. Include exact paths and commands supported by repository evidence. Do not guess, use placeholders, or defer material choices to the implementer. State what observable result makes each task complete.

Carry material, agreed architectural constraints into `Context and constraints` or `Selected approach`, and reference them from affected tasks rather than duplicating them. Identify appropriate evidence of compliance: existing checks, a focused test, or direct inspection may suffice. When the selected approach introduces an explicitly temporary adapter, flag, or parallel implementation, record its removal condition and how the transition preserves required compatibility. Permanent mechanisms do not require a removal condition. Do not require a separate architecture document, new tooling, or exhaustive class-level design when the change does not need it.

Tasks may describe already-decided runtime behavior such as error handling, retries, or a fixed fallback. They must not branch into competing implementation paths or ask the implementer to select one. If feasibility of the chosen approach is not established and failure would require a different plan, stop and resolve that feasibility before writing this implementation plan.

For every code-changing task, include tests or explain why no automated test applies. Keep manual or external actions separate from repository implementation tasks.

Use Testing Trophy as the default testing strategy, not a test-count quota.
Prioritize integration coverage for changed component interactions, using
real implementations across the boundary under test. Test doubles may
isolate dependencies outside that boundary; assertions must establish
observable outcomes and relevant failure behavior, not merely mocked calls.
Retain focused unit tests for isolated logic and boundary cases.

For interface or visual-output changes, require inspection of the actual
rendered result in representative affected states. Add or update automated
checks for concrete layout and interaction risks, such as clipping, overlap,
scroll reachability, usable action targets, and content accessibility.
Choose image comparisons when appearance itself is the relevant regression
risk; do not require screenshot infrastructure for every interface change.

Use the narrowest test boundary that proves the required behavior.
Do not require full-system or resource-heavy checks for changes outside
their boundaries. Platform-dependent claims require evidence on the relevant
platform; simulated layout alone does not prove system-window behavior.

Reuse sufficient existing test coverage. Specify the expected outcome,
test or inspection method, representative states, and prerequisites in
the plan. Missing required evidence remains a blocker, not a silent waiver.

Task-level `Done when` describes completion of that implementation unit and its repository-local verification. Put required device checks, external-system checks, and explicitly required human judgments in a separate part of `Final validation`, with their prerequisite and evidence needed; do not repeat the same external blocker inside every task. These checks remain required for overall acceptance unless the responsible party explicitly decides otherwise.

Use short identifiers for acceptance criteria and final checks. Reference them rather than restating the same requirement in multiple sections. Carry the agreed quality level, UI/language decisions, and representative quality examples into observable criteria; do not equate a successful build with acceptable usability or output quality.

When implementation or verification involves substantial resource use or repeated operations, record the cost considerations in the relevant plan sections: affected components and dependencies, downloads, storage or compute needs, paid resources when applicable, and maintenance burden. Identify one-time preparation, reusable inputs, operations that must run fresh, and the changes that require checks to be repeated. Reuse the approved brainstorm decisions. Do not estimate implementation or execution time. Distinguish known facts from estimates and explain material uncertainty; do not run expensive experiments solely to estimate costs. Small changes do not need a separate cost section.

Use this structure:

```markdown
---
plan_revision: 1
review_round: 0
max_review_rounds: 3
review_status: pending
reviewed_revision: null
---
# <Title> Implementation Plan

**Status:** Ready
**Created:** YYYY-MM-DD HH:MM <timezone if known>
**Updated:** <only when revised>
**Source brainstorm:** <path, if applicable>

## Goal
<Outcome and problem being solved.>

## Scope
- **In:** ...
- **Out:** ...

## Context and constraints
- ...

## Selected approach
<Approach and rationale.>

## Acceptance criteria
- [ ] ...

## Implementation steps

### Task 1: <Specific outcome>
**Objective:** ...
**Files:**
- Create: `path`
- Modify: `path`
- Test: `path`
**Depends on:** None | Task N
**Done when:** <Observable completion criteria; no judgment left to the implementer.>

- [ ] implement the scoped change
- [ ] handle specified errors and edge cases
- [ ] add or update relevant tests
- [ ] run `<exact command>`
- [ ] verify `<observable result>`

## Final validation
- [ ] run relevant focused tests
- [ ] run the broader required checks
- [ ] verify every acceptance criterion
- [ ] review the final diff for scope and regressions

### Required external or explicitly human checks (when applicable)
- [ ] <ID>: <observable outcome> — prerequisite: <device/access/person>; evidence: <observation or record>

## Risks and mitigations
- <Known residual risk and the already-selected mitigation or stopping condition.>

## Post-completion
<Manual, deployment, or external-system actions; no implementation checkboxes.>
```

Omit inapplicable fields rather than filling them with fiction. Add short code or contract examples only when they remove real ambiguity.

Before saving, mentally walk through the draft as the implementer. For each
task, check that the required inputs and prerequisites are available or
accounted for, that no material choice is left to the implementer, and that
completion has an observable result. Ask what could still be broken while
a key check reports success; replace such a check with one that observes
the required effect. Fill gaps from confirmed evidence. If a material
choice remains unresolved, do not save the draft; use the decision-readiness
gate in step 2.

### 5. Revise after independent review

When revising a plan that contains `PLAN-REVIEW` findings:

1. Change the plan's substantive content only when addressing a finding or an explicitly approved scope change.
2. For each addressed finding, change its `status` from `open` to `addressed` and add a concise `resolution` stating where the plan changed. Do not mark it `resolved`; only the independent reviewer does that.
3. Do not delete review blocks while revising the plan or alter their ID, severity, evidence, issue, impact, or `close_when` fields. The only deletion allowed is a separate post-review handoff performed by the backlog skill after it has preserved an explicitly accepted `MINOR` candidate in `docs/backlog/`.
4. Increment `plan_revision` exactly once for the revision pass, regardless of how many findings were addressed.
5. Set `review_status: pending` and `reviewed_revision: null`. Do not change `review_round`; the reviewer owns that counter.
6. A substantive edit after `approved` or `approved-with-notes` invalidates approval in the same way.
7. Never defer a current acceptance criterion or an open `CRITICAL`/`MAJOR` finding to backlog. After the current revision is approved, a non-blocking `MINOR` marked `backlog_candidate: true` may be filed with the backlog skill only after explicit approval from the responsible party. Once the backlog file is safely written, that skill removes the complete finding block from the plan so deferred work no longer consumes plan context.

Review annotations alone do not increment `plan_revision`. If `review_status` is `needs-decision`, obtain the required decision from the responsible party before another substantive revision or review attempt.

### 6. Review and report

Before reporting completion, verify that:

- the plan exists under `docs/plans/` in the correct repository;
- tasks are ordered, scoped, and independently verifiable;
- the plan contains one selected approach and a linear task graph, with no unresolved alternatives, decision gates, placeholders, or implementation-time choices that could change downstream work;
- every task has explicit, observable completion criteria;
- file paths and commands come from repository evidence or an explicitly confirmed prerequisite;
- code-changing tasks include appropriate testing;
- all acceptance criteria are covered;
- every material decision that affects the plan is recorded as settled context rather than an open question for the implementer;
- the plan contains no unnecessary features or unrelated cleanup;
- no project files other than the plan were changed.

Report the exact repository-relative path. Do not automatically commit, review, or execute the plan.
