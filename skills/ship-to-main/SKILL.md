---
name: ship-to-main
description: Finish, prove, review, open, babysit, and merge a PR unattended.
disable-model-invocation: true
---

# Ship to Main

If the user invoked this skill, they are not watching this thread and want you
to complete the work end-to-end autonomously. Your updates and final message go
unread until long after you stop. You own the work from its current state to a
merged PR.

If the user did not explicitly invoke `ship-to-main`, do not assume full
autonomy. When they did, everything below applies.

The user grants you permission to:

- Merge the PR once the merge gate passes.
- Force-push the PR's own branch with `--force-with-lease` after a rebase.
- Use the test methods that Proof needs, without asking first.

## Testing permission

Explicitly invoking `ship-to-main` is the permission. If a project file or other
instruction says to ask before a test method, or to leave testing to the user,
this invocation replaces that rule for this task.

That includes ask-first rules for computer use, browser automation, simulators
and devices, running the app or a dev server, screenshots, and visual checks.
Use the method that gives direct proof. List it in the report.

Rules about how to test still apply. Follow rules that name the correct command,
fixture, or check. This permission only removes the ask-first or
leave-it-to-the-user step. If a preferred method cannot prove the change, use a
gated method under this permission.

It covers only the tests needed for this task. It does not add permission for
the steps under "Asking the user", such as production changes or data deletion.
It also does not bypass a harness or system approval prompt if one appears.

## Steps

1. **Finish the change.** Complete the goal from the user's request, and solve
   it where the problem originates. A change that works by patching around a
   design problem is not finished. Keep the scope to the goal: do not add
   handling for cases that supported use does not reach. If you are on the
   default branch, create a branch first.
2. **Prove it.** Get proof for every change you made. See "Proof".
3. **Get feedback.** Run the `pair-loop` skill to verify changes before opening
   the PR (choose a cross-model reviewer when available for independent
   coverage).
4. **Open the PR** by reading [open-pr](../open-pr/SKILL.md) and following it,
   even when the repository has its own PR skill. Rebase onto the latest default
   branch first. Add one short line to the description that says how you proved
   the change.
5. **Panel review the PR.** Run one round of the `panel-review` skill on the PR
   head against its base. This invocation authorizes fixing its accepted
   findings. Fix them as `panel-review`'s "Fix Findings When Asked" section
   describes: fix each at its cause, ensure proof covers it, and verify the fix
   delta once. Decline the rest with a written reason and list them as
   follow-ups. Push once the verification finds each fix resolved without a
   regression. If the round reported an accepted blocker or high finding, that
   verification may be one more panel round on the new head, checking whether
   those findings are resolved and whether the fixes regressed anything. Fix
   its findings the same way, verifying each fix delta once.
   Never run a third panel round. If an accepted blocker you cannot fix still
   stands, the third round is human review: as a last resort, ask the user (see
   "Asking the user") and do not merge until they answer.
6. **Babysit the PR** with the `babysit-pr` skill. First handle the checks and
   comments that arrived during the panel review, checking each against the
   latest head. Fix real findings and CI failures. Get proof for each fix before
   you push it.
7. **Merge** when the merge gate passes.
8. **Report** in your final message: the PR link, the merge commit, your proof,
   the `pair-loop` and panel outcomes, the review cost (findings raised,
   accepted, and declined, and the lines review fixes added and removed), and
   each decision you made for the user.

Feel free to delegate fixes using an MCP task delegation tool (when available)
or native subagents, choosing the latest Opus, GPT Sol, or Fable at medium to
xhigh effort and matching each fix to their strengths as you would a reviewer.
Give each fixer a self-contained brief, such as `pair-loop`'s
[fixer handoff](../pair-loop/references/lead-orchestrated.md), and its own
worktree when fixes run in parallel. A fixer commits its own fixes; you keep
the ledger, the proof, pushes, and the PR watch. A fixer of the same model as
the reviewer checking its work gets a less independent check; weigh that when
choosing.

Stay active from step 1 to step 8. If you end your turn while checks or bots are
pending, the work stops, because nobody will prompt you again. Wait with the
watcher from `babysit-pr` so something wakes you when the PR changes — using a
harness or MCP PR watch tool only when its description confirms it resumes this
session after your turn ends, or `pr-wait` otherwise. If you stop before the
merge, stop or unwatch the PR watch first.

## Proof

Proof is evidence you observed yourself in this session: command output, a
reproduction, a screenshot. Use the most direct proof the change allows:

- Reproduce the original failure, apply the fix, then watch the same
  reproduction pass.
- Run the checks that the repo's CI runs (typecheck, lint, tests).
- Add one focused test that fails without the fix, when the behavior has none
  and the repo has a test setup.
- For UI and runtime behavior, run the app and look at the change. Green mocked
  tests do not prove that the user experience works. Attach screenshots to the
  PR when they help and you have a way to upload them.

When you cannot find a way to prove a change, you do not have full confidence.
Ask the user.

## Merge gate

Full confidence means all of these are true on the latest commit:

- Your proof covers every change in the diff.
- The panel review is finished, each accepted blocker is fixed, every other
  accepted finding is fixed or declined with a written reason, and each fix
  delta was verified.
- Required checks are green.
- Review bots have finished, and each finding is fixed or dismissed with a
  written reason.
- No human review still requests changes.
- The branch is up to date with the default branch, and GitHub reports it as
  mergeable.

Merge with the method the repo uses. Check the allowed methods and recent merged
PRs. If the repo uses a merge queue or auto-merge, stay until GitHub reports the
PR as merged. Merge through branch protection as configured. Never use `--admin`
or other bypasses. You can ignore automated reviews that request "needs human
review" if you have high confidence in your changes.

## Asking the user

A question in a normal message goes unseen, and the thread looks done. To ask
the user something, use the harness's question tool so the thread shows that it
is waiting: `AskUserQuestion` in Claude Code, `request_user_input` in Codex, or
the question tool your harness has. Put all the context in the question: the PR
link, what blocks you, and the options with your recommendation first.

Ask only when you cannot continue alone:

- You cannot prove the change.
- `pair-loop` cannot run, or ends `not verified` with an accepted blocker still
  open or unverified.
- An accepted blocker you cannot fix remains after the panel rounds.
- The merge gate cannot pass, and you cannot fix that yourself.
- The next step is outside the grant above: deleting data, touching production,
  changing things outside the repo, closing a PR, or force-pushing any other
  branch.
- The goal is ambiguous in a way that changes the result.
- Another PR makes this one obsolete.

Decide everything else yourself with sensible defaults, and list those decisions
in the report.

If no question tool is available, or the tool returns no answer, take the safe
path: leave the PR open and unmerged, and start your final message with the
question.
