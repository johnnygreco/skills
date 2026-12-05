---
name: pair-loop
description: Use when the user says "pair loop" or asks for a pair review loop.
---

# Pair Loop

Iterate between a builder and one independent reviewer to make a change
genuinely correct before (or after) opening a pull request, or to stress-test a
plan or design document. Round 1 is one full review, the builder rules on every
finding, and later rounds only verify the accepted fixes.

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

- **Substantive edit:** any behavior change on a code target, or any content or
  contract change on a plan or document. Comment, wording, and format edits are
  not substantive.
- **Rounds:** Round 1 reviews the full scoped target. Round 2 verifies the
  accepted substantive fixes; skip it when there are none. Close a fix that is
  not substantive with your own check, and mark it `resolved`. Round 3 runs
  only when an accepted finding is open after Round 2 (a fix still open, or a
  fix for a regression or a contested decline you accepted), and verifies only
  that. An explicit caller cap (for example, *"at most 1 round"*) overrides
  this budget, and the user can ask for more rounds.
- **One reviewer only:** The reviewer must inspect without editing, committing,
  pushing, commenting on PRs, or starting subagents.
- **Ledger:** Track every finding with a stable ID (`S1`, `S2`, ...), the
  reviewer's severity, its disposition (`fixed`, `declined`, `resolved`,
  `still open`), and evidence (location, test, or output). Never reuse or
  renumber IDs across rounds.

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
4. Record the Round 1 snapshot as a commit you can diff against later: `HEAD`,
   or, with uncommitted edits, the commit `git stash create` prints (it changes
   nothing, and leaves out untracked files). Record the baseline size with
   `git diff --shortstat <base> [-- <paths>]`.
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
file paths or versioned text instead of `git diff`), and say "reader" for
"user or caller".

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
guards, or tests the intent does not need; findings that remove code are
welcome. Flag any fix that patches a symptom while leaving its cause intact,
and trace each issue to its cause. APPROVE with no findings is a normal,
expected result; do not search for something to report.

Each finding states its reach: one sentence on how a supported user or caller
meets it in ordinary use, within the intent. A finding without one is a nit.

Severity:
- blocker = intended behavior or contract wrong, or security/data-loss flaw,
  and supported use reaches it.
- should = real defect supported users/callers reach within intent (including
  another path to the same cause), or a fix that leaves its cause in place.
- nit = everything else (no reach, rare cases, minor perf, extra compat).

Verdict rule: emit VERDICT: APPROVE when no blocker or should stands, otherwise
VERDICT: CHANGES. End your final message with the verdict, reviewed snapshot,
and findings (never end on a progress preamble).

Reply format:
VERDICT: APPROVE | CHANGES
Snapshot: <head sha / working tree or doc version reviewed>
S1 [blocker|should|nit] <file>:<line or section> <claim>. Reach: <how a supported user or caller meets it>. Cause: <root cause>. Fix: <remedy at the cause>, about <N> lines.
```

### Round 2+ brief

Start with the Round 1 brief's `Review only` line, target, snapshot/inspect
header, intent, and out-of-scope lines, then append the block below. In Round
3, drop the declined list and the contest rule.

```text
Round <N>: verification only. Do not review the target again. For each fixed
ID, answer one thing: resolved, or still open and why. Raise a new finding only
for a regression: supported behavior that worked at <base sha or Round N-1
snapshot> and that a fix broke, shown with the before and the after. Put
anything else on the Follow-ups line; it carries no severity and does not
affect the verdict. You may contest a declined finding once, only with new
evidence of reach, such as a reproduction through a supported path.

Fixed:
- S1 [should] <location> <claim> — <root-cause change + location + check>
Declined:
- S2 [should] <claim> — declined, <failed test>: <one-line reason>

Delta since Round <N-1>:
- Snapshot: <updated Head sha / working tree or revised doc version>
- Changes: <exact diff command, commit range, or section patch since Round N-1>
- Updated checks: <commands and observed results, or n/a>

Verdict rule: emit VERDICT: APPROVE when every fixed ID is resolved, no
regression stands, and you contest no decline; otherwise VERDICT: CHANGES.

Reply format:
VERDICT: APPROVE | CHANGES
Snapshot: <reviewed snapshot>
S1: resolved | still open — <reason>
S2: contested — <new evidence of reach>
S4 [regression] <location> <claim>. Before: <behavior at the earlier snapshot>. After: <behavior now>. Cause: <root cause>. Fix: <remedy at the cause>
Follow-ups: <observations, or none>
```

## 3. Rule on Findings

Rule on every finding yourself, in every round, against the actual target. The
reviewer's severity does not bind you. Accept a finding only when all three
hold:

- **True:** the defect is at the cited location, and you checked it there.
- **Reached:** a supported user, caller, or reader meets it in ordinary use,
  within the target's intent. A case that needs two unusual conditions at
  once, hand-edited state, or an unsupported version is not reached.
- **Proportionate:** the fix at the cause is smaller than the problem. No new
  lock, cache, option, compatibility path, or abstraction for a rare case. When
  the fix at the cause is too large, decline; do not patch the symptom instead.

Otherwise decline in one line that names the failed test, for example
`S2: declined, not reached — needs a hand-edited config`. A decline is final:
it needs no agreement from the reviewer and costs no round. When the reviewer
contests a decline with new evidence of reach, answer once: accept it, or
decline again with the reason. Never report agreement you do not have.

Fix each accepted finding at its root cause. Ask whether the triggering state
can legitimately occur: if it should never exist, fix what produces it instead
of adding a guard where it broke. Let the cause set the size of the fix. Among
fixes that reach the cause, prefer deleting or narrowing code over adding a new
lock, cache, helper, or option. For code targets, add one focused test that
fails without the fix when intent needs it. Mark it `fixed`.

Update the ledger. For code targets, re-run covering checks and read what review
fixes added with `git diff --shortstat <Round 1 snapshot> [-- <paths>]`. Cut
guards, options, or tests the intent does not need. Never accept a weak change
just to end the loop.

When a lead orchestrates a separate fixer agent and reviewer agent, follow
[lead-orchestrated mode](references/lead-orchestrated.md).

## 4. Continue, Stop, and Report

Start the next round when the budget allows and an accepted finding is open: a
substantive fix not yet verified, a fix the reviewer found still open, or an
accepted regression. Every substantive edit needs a round that verifies it.
Otherwise stop with one outcome:

1. **`approved`:** the reviewer's latest verdict is `APPROVE`, no substantive
   edit followed it, and you overruled no `blocker` or `should`.
2. **`closed`:** otherwise, when every accepted finding is `resolved` or none
   was accepted.
3. **`not verified`:** the budget ended with an accepted finding still open or a
   substantive edit unverified. Say what remains. Reaching the budget is never
   approval.

Do not push during the loop. Push after `approved` or `closed` only if the user
asked to push, ship, or update the PR.

Report concisely:
- Rounds run, reviewer model and effort (cross-model or same-model), outcome,
  and reviewed snapshot.
- Fixed findings, with root cause.
- Overruled: every declined `blocker` and `should`, blockers first, each with
  the failed test and reason. Then declined nits and follow-ups.
- Review cost: findings raised, accepted, and declined; for code targets, the
  diff size before → after and the lines review fixes added and removed
  (`git diff --shortstat <Round 1 snapshot>` against the final snapshot).
- Checks run and whether changes were pushed (include token usage only if
  returned by the harness).
