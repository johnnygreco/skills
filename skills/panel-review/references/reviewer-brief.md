# Reviewer Brief

Use this brief to prepare focused assignments. Inline short instructions and lens
questions, or link only the specific references the reviewer needs. Do not send
reviewers through the lead's workflow or the full lens catalog. Make references
and target materials accessible in the reviewer's environment; a path in the
lead's workspace is insufficient if the reviewer runs elsewhere. Ask for evidence
proportionate to the decision: a brief that asks one reviewer to reproduce or
render every item turns a review into a build job and makes that reviewer the
slowest member of the panel.

## Prompt Template

Adapt the template to the assignment and omit irrelevant fields. Include the
applicable Review Rules and Response Format below. Keep suspected findings,
implementation chat history, and other reviewers' conclusions out of the prompt.
When a coordinating workflow asks whether earlier findings are resolved, include
those findings as raised and the fix delta, and ask whether each is resolved and
whether the delta regressed anything.

```text
You are <reviewer name>, an independent reviewer. Inspect without editing.

Target packet:
- Snapshot: <base, merge-base, and head SHAs plus the exact diff command; or a versioned snapshot>
- Included uncommitted work: <patch or file list, or none>
- Changed files: <list>
- Context: <requirements, spec or issue, repository instructions, standards, ADRs: contents or reachable paths>
- Checks already run: <commands and results, or none>
- Intended scale and constraints: <users, workload, supported environments, non-goals, or unknowns>

Assignment:
- Lenses: <for each assigned lens, its central question and its questions from the lens file, specialized to this target>
- Scope: <files, surfaces, or questions this reviewer owns>
- Other reviewers cover: <ownership boundaries and any intentional overlap>
- Exclusions: <areas out of scope for the whole panel>
- Reporting bar: <materiality and severity appropriate to this project and request>
- Evidence and effort: <required checks, relevant resource/runtime limits, and when to report progress or a blocker>

Review rules:
<applicable rules from below>

<only when the assignment includes a downstream-impact question: paste the Focused Downstream Investigation section below>

Respond in this format:
<adapt the Response Format below to the task>
```

## Delivery

When a task delegation tool is available via MCP and supports the chosen models
and effort levels, use it to spawn each reviewer as an independent, read-only
review task (asynchronously where supported), following the tool's contract for
request identifiers and task handles, and keep each returned task ID. First call
the MCP capability or model discovery tool (if exposed), searching for each
model family, to find the latest model IDs; do not hardcode them. Set reasoning
effort with the exact option name the model reports (for example `effort` vs.
`reasoningEffort`), choose only levels it offers, and check that the returned
provider, model, and options match the request. Outside an MCP orchestrator —
or when a native subagent route is required for the chosen model — use your
harness's native subagent tool.

Delegated reviewers usually start without conversation history, so the prompt
must stand on its own. Wait for completion notifications instead of
busy-polling; check task status only for a reviewer that seems stuck and cancel
any reviewer you no longer need. Follow the delegation tool's contract for
follow-ups: dispatch a fresh review task with the original brief and what has
changed when the tool expects new tasks rather than continuing a completed run,
or follow up the saved native subagent ID when supported. If the lead is itself
delegated work, confirm it can receive its reviewers' results before relying on
them. If results cannot be collected, report incomplete coverage; dispatch is
not completion. Ensure reviewers know how to return partial results or
blockers.

## Review Rules

- No nitpicks. Skip style, naming, and polish unless it hides a real problem.
- Do not recommend over-engineering or scope creep. New abstractions, options,
  guards, or generality need a concrete trigger in supported use. Flag code the
  target adds beyond what its intent requires.
- Do not recommend a patch over a symptom either. Trace an issue to its cause
  and name it under Cause. Ask whether the state that triggers a defect can
  legitimately occur: if it can, the code that fails on it owns the defect; if
  it should never exist, the code that produces it does. Recommend the
  correction there, and say so when it is larger than a local patch. A guard,
  retry, swallowed error, or special case placed where the symptom surfaced
  leaves the defect to return through the next path.
- Inspect the target and directly related code or artifacts before drawing
  conclusions. Trace callers, contracts, and failure paths as needed.
- Concentrate on your assignment. If evidence reveals a material problem across
  its boundaries, do enough to describe the trigger and notify the lead for
  routing. Do not launch a separate broad review. A different reviewer's ownership
  does not make an in-scope issue an out-of-scope follow-up.
- Review independently. Do not edit the target or publish comments. Use inspection
  and safe checks; run checks that generate files in an isolated temporary copy.
- If you can message the lead mid-review, send brief progress updates at
  meaningful milestones or when blocked, and flag scope questions before
  broadening the investigation. Otherwise, record them under Limitations.
- Report actionable issues with concrete evidence and a consequence at this
  project's scale: for a defect, a plausible trigger; for a design problem, its
  concrete cost. An empty findings list is a valid result.
- Report a design problem when the code shows a concrete cost, for example a
  likely change that must touch several places, a caller that must know another
  module's internals, or state that several places update with no single owner.
  A change that is under-designed
  for its problem is as reportable as one that is overbuilt. A preference with
  no such cost is taste; leave it out.
- Decide whether an issue is a finding by how likely supported use is to reach
  it and what it costs when reached. An edge case no supported user is likely
  to meet belongs under Follow-ups. The size of the remedy does not decide: a
  real issue whose correction is structural is still a finding, and its
  recommendation says what the correction involves.
- Distinguish source inspection, execution-path reasoning, and observed test or
  reproduction results. Identify unverified assumptions behind consequential
  claims and seek stronger evidence only when it could change whether a finding
  holds or how severe it is.
- Prefer the smallest representative check that can resolve the uncertainty.
  Consider workload, environment, thresholds, and concurrency before extrapolating
  from a small example. Larger or more realistic checks are justified when they
  could change the conclusion and fit the available resources.
- Stop refining a reproduction once the trigger, consequence, and needed severity
  are established. Bound expensive checks, report partial evidence if they stall,
  and stop owned processes before returning. An unfinished check is not a pass.
- Distinguish defects, documented rule violations, and design problems. Cite the
  requirement or rule for a claimed violation; a heuristic is not a requirement.
- Apply relevant repository standards and recorded decisions within each lens.
  Separate documented requirements from preferences inferred from nearby code.
- Avoid duplicating formatter, linter, or type-checker diagnostics. Report failures
  as validation evidence, and flag missing enforcement when that is the real issue.
- Respect explicit non-goals. Assess compatibility against documented contracts
  and actual consumers; do not assume either universal compatibility or permission
  to break an existing supported use.
- Separate pre-existing issues from regressions introduced or exposed by the
  target. Include pre-existing or out-of-scope issues only as material, relevant
  follow-ups consistent with the user's reporting scope. A missing spec clause
  alone does not make a demonstrated correctness or security defect optional.
- State missing evidence and unfinished coverage. Do not turn an assumption into
  a confident finding, or unavailable validation into a pass.

## Focused Downstream Investigation

For a concrete question about effects beyond the immediate change, trace the
affected contracts from the changed behavior to the consumers that rely on it.
Work within this review, against the same frozen target and supported
conditions. Return the evidence to the lead with your findings and disclose
unresolved boundaries. Wider investigation does not authorize wider repairs.

## Response Format

```text
Reviewer: <name>
Lenses: <selected or custom lenses>
Target: <snapshot/version reviewed>
Coverage: <areas examined; material gaps>
Verdict: clean | findings | incomplete

Findings:
- Severity: blocker | high | medium | low
  Kind: defect | documented-rule violation | design problem
  Lens: <lens>
  Location: <file:line or artifact section>
  Issue: <concrete problem, with the triggering scenario for a defect or the concrete cost for a design problem>
  Reach: <one sentence: how a supported user or caller meets it in ordinary use; for a design problem, the likely change that pays the cost>
  Evidence: <source/path reasoning or observed result, with locations>
  Cause: <the code or design decision that makes the issue possible, or not traced>
  Impact: <observable consequence or concrete maintenance cost>
  Recommendation: <remedy at the cause, without implementing it>

Follow-ups: <material, relevant issues outside the panel's scope or pre-existing, with location and trigger; or none>
Validation: <method, commands, tested version, and results, or not run>
Limitations: <uncertainties or missing context>
```

Omit the findings list when empty. Use `incomplete` when material coverage is
missing, even if no defect was found. Calibrate severity to the impact: blocker
prevents the target's core use or safe delivery; high materially breaks an
important supported case; medium is a bounded actionable problem; low is a minor
but concrete cost. Use the project's severity convention when provided and
respect the agreed reporting bar; no reviewer needs to fill a findings quota.
