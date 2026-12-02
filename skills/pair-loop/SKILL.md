---
name: pair-loop
description: >-
  Run a tight, iterative pair review loop between the builder and one
  independent reviewer agent on a diff, commit, branch, PR, plan, or document
  until substantive issues are fixed at their cause. Supports any reviewer model
  and reasoning effort named by the user (defaulting to the latest version of
  the current model at high effort). Use when asked for a pair loop, iterative
  code review loop, or focused back-and-forth review; use panel-review instead
  for a multi-reviewer panel.
---

# Pair Loop

Iterate between a builder and one independent reviewer to make a change
genuinely correct before (or after) opening a pull request, or to stress-test a
plan or design document.

Keep scope tight and fixes sound. Reject style nitpicks, theoretical edge cases,
over-engineering, and scope creep, and push back with evidence on findings that
would introduce them. For every finding you accept, fix its root cause rather
than patching the symptom. The goal is correct work, not a quiet reviewer: a
guard where a bug surfaced leaves the underlying defect intact for the next
round to hit through another path.

## Reviewer and Delegation

- **Model and effort:** Resolve model and reasoning effort independently. Use
  whichever model the user names (for example, GPT Sol, Opus, or Fable); if
  omitted, default to the **latest version of the current model**. Use whichever
  effort level the user names; if omitted, default to **`high`** (or the closest
  level the model exposes). Never hardcode stale model IDs and never silently
  substitute a different model or drop an explicit effort setting.
- **Route selection (MCP first when it fits):** If a task delegation tool is
  available via MCP and can run the requested model and effort, use it. Call its
  capability or model discovery tool first (if exposed) to look up the exact
  provider, model ID, and effort option name and allowed levels — never guess
  option casing. Dispatch each round as an independent, read-only review task
  (asynchronously when supported), following the tool's contract for request
  identifiers and follow-up dispatches. Verify returned model and effort
  settings when exposed.
- **Native subagent route:** If no MCP delegation tool is available, if MCP does
  not expose the requested model/effort, or if your harness routes same-provider
  subagents natively, use the harness's native subagent tool when it can honor
  both settings. Keep its ID if the harness supports resuming the same reviewer
  across rounds; otherwise start a fresh subagent per round with the full brief.
- **No silent fallback:** If no available route can run the requested model,
  report the blocker and stop. Do not silently self-review or swap models.
- **While review runs:** Do not edit scoped files, do not start a second
  concurrent reviewer on the same target, and do not busy-poll or `sleep` in a
  loop. Wait for the harness's completion notification or wait tool. A timeout,
  error, or reply with no `VERDICT:` line (such as a progress preamble or
  interrupted check) does **not** count as a completed round and is **not**
  approval; cancel or stop the run and retry with the same brief and ledger.

## Budget and Ledger

- **Limits:** Default budget is **3 completed rounds** (Round 1 reviews the full
  scoped target; Round 2+ reviews only open IDs and changes since the prior
  round). You may extend up to **5 completed rounds** for security, auth,
  permissions, data loss, or state/concurrency work while a `blocker` or
  `should` stays open with evidence, or whenever the user asks. An explicit
  caller cap (for example, *"at most 2 rounds"*) overrides both the default and
  the extension.
- **Verify-only round (`+1`):** When the final round of a non-hard-capped budget
  (round 3 by default, or round 5 if extended) returns `CHANGES` with **no open
  disputes** and every remaining `blocker`/`should` was accepted and fixed, you
  may run **at most one narrow verify-only round** strictly to confirm those
  fixes resolved the open IDs without regressions. Explicit hard caps never get
  `+1`.
- **One reviewer only:** The reviewer must inspect without editing, committing,
  pushing, commenting on PRs, or starting subagents.
- **Ledger:** Track every finding with a stable ID (`S1`, `S2`, ...), severity,
  disposition (`fixed`, `disagree`, `declined`, `resolved`, `still open`), and
  evidence (location, test, or output). Never reuse or renumber IDs across
  rounds.

## 1. Establish Scope and Snapshot

For a Git change:

1. Run `git status --short`. Do not stash, discard, or bundle unrelated changes.
   Limit review to the change's paths if they separate cleanly; otherwise stop
   and ask.
2. Fetch and pin the base (`git fetch origin`):
   - **PR:** Inspect the PR's base branch and head commit. Check out the branch
     only if the tree is clean, and confirm `HEAD` is at the PR head or ahead
     only by this change. Base: `git merge-base HEAD origin/<baseRefName>`.
   - **Local:** `git merge-base HEAD origin/<default-branch>`. With no remote,
     use a user-named base, or `HEAD` for uncommitted changes only.
3. Bind the reviewed snapshot: record `HEAD` and whether uncommitted/untracked
   edits are included, and freeze one diff command covering base to working tree
   in the scoped paths. Confirm the reviewer runs in this shared working tree
   when reviewing uncommitted edits; if the delegation route isolates checkouts,
   commit or pass a reachable patch so the reviewer never approves a stale tree.
4. Record the baseline diff size with `git diff --shortstat <base> [-- <paths>]`
   so you can audit diff growth after fixes.
5. State the intent and explicit non-goals in 1–2 sentences.
6. Run relevant covering checks before Round 1. Do not send code this change
   breaks; record any missing or pre-failing checks in the brief.

For a plan, spec, or document without a Git diff, freeze the exact file paths
(or inline versioned text if it lives only in the conversation), state the
intent, constraints, and non-goals, and record the current version or revision
so follow-up rounds receive a clear delta.

## 2. Dispatch the Reviewer

Delegated reviewers usually start with no conversation history, so every round's
brief must stand on its own.

### Round 1 brief

Adapt the snapshot/checks lines for non-Git plans or documents (pass exact
file paths or versioned text instead of `git diff`).

```text
Review only. Do not edit, commit, push, comment on PRs, or start subagents.
Repo / Target: <abs path or artifact name>
Snapshot: Base <sha>, Head <sha> (+ uncommitted/untracked: <yes/no>) — or versioned document paths/text
Intent: <1-2 sentences>
Out of scope: <non-goals>
Checks: <commands and observed results, or n/a for docs>
Inspect: git diff <base> [-- <paths>]; git status --short (read untracked files).

Read surrounding code/context and callers. Find real defects, broken contracts,
and mismatches with intent. Skip pure style unless it hides a bug or ambiguity.
Do not suggest over-engineering, speculative guards, or scope creep. Flag code,
guards, or tests the intent does not need. Flag any fix that patches a symptom
while leaving its cause intact, and trace each issue to its cause.

Severity:
- blocker = intended behavior or contract wrong, or security/data-loss flaw.
- should = real defect supported users/callers will hit within intent (including
  another path to the same cause), or a fix that leaves its cause in place.
- nit = everything else (outside intent, rare/theoretical cases, minor perf,
  extra compat).

Verdict rule: emit VERDICT: APPROVE when no blocker or should stands; emit
VERDICT: CHANGES only when at least one blocker or should stands. State the
reviewed snapshot and end your final message with the verdict and findings
(never end on a progress preamble).

Reply format:
VERDICT: APPROVE | CHANGES
Snapshot: <head sha / working tree or doc version reviewed>
S1 [blocker|should|nit] <file>:<line or section> <claim>. Cause: <root cause>. Fix: <remedy at the cause>
```

### Round 2+ brief

Include the Round 1 rules, target, base diff command (or document version),
intent, and out-of-scope header, then append:

```text
Round <N> follow-up (check ONLY open IDs and changes since Round <N-1>).
Do not re-audit untouched areas or re-litigate closed `declined` nits unless a
new edit broke them. You may contest any `disagree` entry with evidence.

Ledger from prior rounds:
- S1: fixed — <root-cause change + location + verification>
- S2: disagree — <evidence or scope rationale: location, test, or output>
- S3: declined (reviewer nit) — <1-line reason>

Delta since Round <N-1>:
- Snapshot: <updated Head sha / working tree or revised doc version>
- Changes: <exact diff command, commit range, or section patch since Round N-1>
- Updated checks: <commands and observed results, or n/a>

Reply format:
VERDICT: APPROVE | CHANGES
Snapshot: <reviewed snapshot>
- Mark EVERY prior ID explicitly: `S1: resolved`, `S2: still open — <reason>`, or `S3: declined`
- Number any new regression introduced by the fix sequentially (S4, S5, ...); never reuse prior IDs.
```

On a `+1` verify-only round, add:
`Verify-only round: check only whether the fixes resolved the listed open IDs without regressing them.`

## 3. Evaluate and Answer Findings

Verify every finding and its severity against the actual target yourself. You
own scope and engineering judgment, and should push back on findings that do not
hold up.

- **Agree:** Fix the root cause, not the place the symptom surfaced. Ask whether
  the triggering state can legitimately occur: if it should never exist, fix
  what produces it instead of adding a guard where it broke. Let the cause set
  the size of the fix. Among fixes that reach the cause, prefer deleting or
  narrowing code over adding a new lock, cache, helper, or option. Do not add
  handling for cases supported use does not reach. For code targets, add one
  focused test that fails without the fix when intent needs it. Mark `fixed`.
- **Decline a reviewer `nit`:** If the reviewer labeled an item `nit`, decline
  in one line and record it as a follow-up. It is closed (`declined`) and needs
  no further round.
- **Disagree or downgrade a reviewer `blocker`/`should`:** If a finding labeled
  `blocker` or `should` is wrong, out of scope, or a theoretical edge case, mark
  it `disagree` with concrete evidence or scope rationale (location, test, or
  output). Do **not** silently close a reviewer's `blocker`/`should` as a
  unilateral `declined` nit and claim agreement; either let the reviewer answer
  it on the next round or stop and report the disagreement as `not approved`.

Update the ledger. For code targets, re-run covering checks and compare
`git diff --shortstat <base> [-- <paths>]` against your baseline; inspect diff
growth, keep root-cause fixes and focused tests, and cut guards, options, or
tests the intent does not need. Never accept a weak change just to end the loop.

When a lead orchestrates a separate fixer agent and reviewer agent in a
`pair-loop`, the lead owns the ledger, scope enforcement, and convergence; the
fixer applies accepted fixes with proof, and the reviewer checks the delta
independently.

## 4. Continue, Stop, and Report

This section is the single owner of loop transitions and final verdicts.
Define a **substantive edit** as any behavior change on a code target (comment,
doc, or format-only edits are non-substantive) or any content/contract change on
a plan/document target (pure wording/formatting tweaks are non-substantive).

1. **Approved (`approved`):** Stop when the latest round verified the current
   snapshot with `VERDICT: APPROVE` (or returned only `nit`s with zero open
   `blocker`/`should`), no substantive edit happened after that review, and you
   have no remaining concern of your own. Never make a substantive edit after
   `APPROVE` without verifying that delta.
2. **Continue:** Start the next round if budget allows (including an eligible
   `+1` verify-only round) **and** at least one `blocker`/`should` remains open
   (`fixed` awaiting verification or `disagree` awaiting reply), or a
   substantive edit occurred that is not yet covered by `APPROVE`.
3. **Disputed (`disputed`):** Stop if any `blocker`/`should` remains contested
   after two builder-reviewer exchanges. Present both sides in 2–3 lines each so
   the user can decide.
4. **Unapproved (`not approved`):** Stop if budget (including `+1` if eligible)
   ends on `CHANGES`, if a hard cap stops before a final fix can be re-reviewed,
   or if you choose to stop after overruling a reviewer's `blocker`/`should`
   without another round. State clearly what remains unverified or overruled —
   reaching the budget limit is never approval.

Do not push during the loop. Push after `approved` only if the user asked to
push, ship, or update the PR.

Report concisely:
- Rounds run, reviewer model and effort (noting cross-model vs. same-model),
  and verdict (`approved`, `disputed`, or `not approved`).
- Reviewed snapshot and, for code targets, diff size before → after
  (`git diff --shortstat`).
- Fixed findings (with root cause), disagreed or declined findings (with
  reasons), and follow-ups.
- Checks run and whether changes were pushed (include token usage only if
  returned by the harness).
