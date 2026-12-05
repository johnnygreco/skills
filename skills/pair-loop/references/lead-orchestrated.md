# Lead-Orchestrated Pair Loop

Use this when a lead runs a separate fixer agent and reviewer agent instead of
fixing findings itself. Everything in `SKILL.md` still applies; this file adds
the lead's duties and the fixer handoff.

## Roles

- **Lead:** owns the ledger, applies the acceptance test (`SKILL.md`, section 3)
  to every finding, and decides when the loop ends (section 4).
- **Reviewer:** reviews in Round 1 and verifies in later rounds, with the
  briefs in section 2.
- **Fixer:** receives only accepted findings. It never sees declined ones.

## Before the Handoff

For each accepted finding, write down its cause and the size of fix you expect.
For a fix that changes concurrency, locking, or a resource's lifetime, write the
design yourself: what changes, and what must not be added. A fixer given no
design for such a fix tends to build one.

## Fixer Handoff

```text
Fix the accepted findings below at their cause. Commit each fix separately. Do
not push, and do not start subagents.
Repo / Branch: <path>, <branch> at <sha>
Intent: <1-2 sentences>
Files you may change: <list>
Checks: <commands that cover these files>

Before fixing, check each finding and report:
- Is it true at the cited location?
- Does a supported user or caller reach it in ordinary use?
Leave a finding that fails either check unfixed, and say why.

Stop and report, instead of continuing, when a fix needs a new lock, helper, or
option, needs a file outside the list, or grows well past its expected size.

Findings:
- S1 <file>:<line> <claim>. Cause: <cause>. Expected fix: <what changes, about N lines>.
  Design: <for concurrency, locking, or lifetime fixes: what changes and what must not be added>

Reply, per finding:
S1: fixed | not fixed — <reason>
Commit: <sha>
Size: <git diff --shortstat <sha>~1 <sha>>
Check: <command and result that shows the fix>
```

## After the Fixer Reports

- Read each fix's diff before it goes to verification. Send back or revert a
  fix that is larger than its finding or adds what the design ruled out.
- Rule again on any finding the fixer left unfixed. Decline it like any other,
  or, when the fixer stopped on size or scope, write the design and hand it off
  again.
- Update the ledger, then continue as `SKILL.md` section 4 says.
