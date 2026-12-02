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
than patching the symptom. The goal is correct code, not a quiet reviewer: a
guard where a bug surfaced leaves the underlying defect intact for the next
round to hit through another path.

## Reviewer and Delegation

- **Model and effort:** Use whichever model and reasoning effort the user names
  (for example, GPT Sol at `xhigh`, Opus at `high`, Fable at `xhigh`, or Gemini
  Neon at `high`). If the user does not name a model, default to the **latest
  version of the current model at `high` reasoning effort** (or the closest
  effort level it exposes). Never hardcode stale model IDs and never silently
  substitute a different model than requested.
- **MCP task delegation first:** If a task delegation tool is available via MCP,
  use it. Call its capability or model discovery tool first (if exposed) to look
  up the exact provider, model ID, and reasoning-effort option name and allowed
  levels — never guess option casing. Dispatch each round as a fresh, read-only
  review task (asynchronously if supported) with a unique request ID, and keep
  the returned task ID. Do not try to message a storage or thread handle directly
  when the delegation tool expects a fresh task per round.
- **Native subagent fallback:** If no MCP delegation tool is available, use your
  harness's native subagent tool. Keep its ID if the harness supports resuming
  the same reviewer across rounds; otherwise spawn a fresh subagent per round
  with the full brief.
- **No silent fallback:** If no available route can run the requested model,
  report the blocker and stop. Do not silently self-review or swap models.
- **While review runs:** Do not edit scoped files, do not start a second
  concurrent reviewer on the same change, and do not busy-poll or `sleep` in a
  loop. Wait for the harness's completion notification or wait tool. A timeout,
  error, or reply with no `VERDICT:` line (such as a progress preamble or
  interrupted check) is **not** approval; cancel or stop the run and retry with
  the same brief and ledger.

## Budget and Ledger

- **Default budget:** 3 rounds total, unless the user or calling workflow sets an
  explicit cap (for example, *"at most 2 rounds"*). Round 1 reviews the full
  scoped change. Round 2+ reviews only open IDs and code changed since the
  previous round.
- **Security and concurrency extension:** You may extend the default budget up
  to 5 rounds for security, auth, permissions, data loss, or state/concurrency
  changes while a `blocker` or `should` remains open with concrete evidence
  (unless the caller set a hard cap), or whenever the user asks.
- **Early stop:** Stop immediately when a round returns `APPROVE`, or returns
  only `nit`s with no open `blocker` or `should`. Declined nits and comment,
  doc, or format-only edits need no new round.
- **Final-round verification (`+1`):** If the final round of the default budget
  returns `CHANGES` with **no open disputes** (every remaining finding is
  accepted and fixed, or declined as a nit/out of scope), run **at most one
  narrow verify-only round** strictly to confirm those fixes resolved the open
  IDs without regressions. If the caller set an explicit hard cap (such as *"at
  most 2 rounds"*), honor the cap, skip `+1`, and state explicitly in the report
  that the final edit was not re-reviewed — never claim approval.
- **One reviewer only:** The reviewer must inspect without editing, committing,
  pushing, commenting on PRs, or starting subagents.
- **Ledger:** Track every finding with a stable ID (`S1`, `S2`, ...), severity,
  outcome (`fixed`, `disagreed`, `declined`, `resolved`, `still open`), and
  concrete evidence (file:line, test, or output). Never reuse or renumber IDs
  across rounds.

## 1. Establish Scope and Baseline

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
3. Freeze one diff command covering base to working tree in the scoped paths
   (plus untracked files), and reuse that same command every round.
4. Record the baseline diff size with `git diff --shortstat <base> [-- <paths>]`
   so you can audit diff growth after fixes.
5. State the intent and explicit non-goals in 1–2 sentences.
6. Run relevant covering checks before Round 1. Do not send code this change
   breaks; record any missing or pre-failing checks in the brief.

For a plan, spec, or document without a Git diff, freeze the exact file paths
(or sections) to review and state the intent, constraints, and non-goals.

## 2. Dispatch the Reviewer

Delegated reviewers start with no conversation history, so every round's brief
must stand on its own.

### Round 1 brief

```text
Review only. Do not edit, commit, push, comment on PRs, or start subagents.
Repo: <abs path>
Base: <sha> (or target artifact paths)
Intent: <1-2 sentences>
Out of scope: <non-goals>
Checks: <commands and observed results>
Inspect: git diff <base> [-- <paths>]; git status --short (read untracked files).

Read surrounding code and callers. Find bugs, broken contracts, and mismatches
with intent. Skip pure style unless it hides a bug. Do not suggest
over-engineering, speculative guards, or scope creep. Flag code, guards, or
tests the intent does not need. Flag any fix that patches a symptom while
leaving its cause intact, and trace each issue to its cause.

Severity:
- blocker = intended behavior wrong, broken contract, or security/data-loss flaw.
- should = real bug supported callers will hit within intent (including another
  path to the same cause), or a fix that leaves its cause in place.
- nit = everything else (outside intent, rare/theoretical cases, minor perf,
  extra compat).

Verdict rule: emit VERDICT: APPROVE when no blocker or should stands; emit
VERDICT: CHANGES only when at least one blocker or should stands. End your final
message with the verdict and findings (never end on a progress preamble).

Reply format:
VERDICT: APPROVE | CHANGES
S1 [blocker|should|nit] <file>:<line> <claim>. Cause: <root cause>. Fix: <remedy at the cause>
```

### Round 2+ brief

Include the Round 1 rules, target, base diff command, intent, and out-of-scope
header, then append:

```text
Round <N> follow-up (check ONLY open IDs and code changed since Round <N-1>).
Do not re-audit untouched code or re-litigate declined nits/out-of-scope items
unless a new edit broke them.

Ledger from prior rounds:
- S1: fixed — <root-cause change + file:line + verification>
- S2: disagree — <concrete evidence: file:line, test, or output>
- S3: declined (nit / out of scope) — <1-line reason>

Changed since Round <N-1>:
- <exact diff command or commit range/summary of edits since last round>
- Updated checks: <commands and observed results>

Reply format:
VERDICT: APPROVE | CHANGES
- Mark EVERY prior ID explicitly: `S1: resolved` or `S1: still open — <concrete reason>`
- Number any new regression introduced by the fix sequentially (S4, S5, ...); never reuse prior IDs.
```

On a `+1` verify-only round, add:
`Verify-only round: check only whether the fixes resolved the listed open IDs without regressing them.`

## 3. Evaluate and Answer Findings

Verify every finding and its severity against the actual code yourself. You own
scope and engineering judgment, and should push back on findings that do not
hold up. Re-classify any path outside intent, theoretical edge case, or minor
cost as a `nit`, regardless of the label the reviewer attached. Another path to
the same underlying cause is part of the fix, not a nit.

- **Agree:** Fix the root cause, not the place the symptom surfaced. Ask whether
  the triggering state can legitimately occur: if it should never exist, fix
  what produces it instead of adding a guard where it broke. Let the cause set
  the size of the fix. Among fixes that reach the cause, prefer deleting or
  narrowing code over adding a new lock, cache, helper, or option. Do not add
  handling for cases supported use does not reach. Add one focused test that
  fails without the fix when intent needs it.
- **Disagree:** Answer with concrete evidence (file:line, reproduction, or check
  output).
- **Decline (nit or out of scope):** Give a one-line reason and record it as a
  follow-up.

Update the ledger. Re-run covering checks and compare
`git diff --shortstat <base> [-- <paths>]` against your baseline. Inspect any
diff growth: keep root-cause fixes and focused tests, and cut guards, options,
or tests the intent does not need. Never accept a weak change just to end the
loop.

When a lead orchestrates a separate fixer agent and reviewer agent in a
`pair-loop`, the lead owns the ledger, scope enforcement, and convergence; the
fixer applies accepted fixes with proof, and the reviewer checks the delta
independently.

## 4. Continue or Converge

Start another round only if budget allows (including an eligible `+1`
verify-only round) **and** at least one `blocker` or `should` is open, behavior
code changed since the last review, or approval does not cover the current
behavior diff.

Do not edit behavior code after `APPROVE` without running a verification check
on that delta.

## 5. Stop and Report

- **Approved:** `VERDICT: APPROVE` covers the current behavior diff, no
  `blocker` or `should` remains open, and you have no remaining concern of your
  own.
- **Stuck or unapproved:** An item remains disputed after two exchanges, budget
  (including `+1` if eligible) ends on `CHANGES`, or a hard cap stops before a
  final fix can be re-reviewed. Present both sides in 2–3 lines each so the user
  can decide. Reaching the budget limit is never approval.

Do not push during the loop. Push after agreement only if the user asked to
push, ship, or update the PR.

Report concisely:
- Rounds run, reviewer model and effort (noting cross-model vs. same-model),
  and verdict (`approved`, `not approved`, or `disputed`).
- Diff size before → after (`git diff --shortstat`).
- Fixed findings (with root cause), disagreed or declined findings (with
  reasons), and follow-ups.
- Checks run and whether changes were pushed (include token usage only if
  returned by the harness).
