# Agent Skills

A small, evolving set of agent skills I'm actively experimenting with.

The skills follow the [Agent Skills specification](https://agentskills.io/specification) and work with Claude Code, Codex, and other compatible agents.

## Install

Use the [Skills CLI](https://skills.sh):

```bash
npx skills add johnnygreco/skills
```

The CLI asks which skills to install, where to install them, and which agent tools to configure.

To browse or update later:

```bash
npx skills check     # see available updates
npx skills update    # update installed skills
```

## Catalog

| Skill | What it does | When to use |
| --- | --- | --- |
| [`repo-spring-cleaning`](skills/repo-spring-cleaning) | Runs an evidence-based repository spring cleaning pass, including docs, tooling, agent assets, validation, and independent review when available. | For periodic maintenance or broad cleanup work that should improve maintainability without changing behavior. |
| [`panel-review`](skills/panel-review) | Spawns independent review agents with tailored lenses and produces a verified report. | For deep review of a PR, branch, design, or substantial change. |
| [`show-me-your-work`](skills/show-me-your-work) | Maintains an append-only decision log with evidence, verification outcomes, and a handoff audit. | For long-running or unattended work that needs a reviewable trail, or auditing an existing trail. |
| [`pair-loop`](skills/pair-loop) | Runs a tight iterative builder-reviewer loop with any named model (defaulting to the latest version of the current model at high effort), keeping scope tight, fixing accepted findings at their cause, and tracking a findings ledger. | For focused back-and-forth review to harden a diff, PR, plan, or document before or after opening a PR. |
| [`ship-to-main`](skills/ship-to-main) | Takes a change to a merged PR unattended: proof, pair-loop review, opening the PR, panel review, babysitting, and merge once the gate passes. | When you explicitly invoke it and won't be watching the thread. |
| [`ship-to-pr`](skills/ship-to-pr) | Runs the `ship-to-main` workflow but stops with the PR ready for you to merge. | When you explicitly invoke it and want to make the final merge call. |
| [`babysit-pr`](skills/babysit-pr) | Watches a PR through CI and bot review with an event-driven watcher, fixing real findings and declining the rest. | When asked to monitor, watch, or babysit a PR. |
| [`leaving-pr-comments`](skills/leaving-pr-comments) | Formats agent-authored GitHub comments with an attribution callout and a direct style. | Whenever an agent comments on GitHub on your behalf. |
| [`open-pr`](skills/open-pr) | Commits and opens a pull request whose overview explains the problem and the result in plain words before any technical detail. | Whenever opening, creating, or updating a pull request (including from `ship-to-main` or `ship-to-pr`), even if the repository has its own PR skill. |

`ship-to-main` and `ship-to-pr` call on `pair-loop`, `open-pr`, `panel-review`, and `babysit-pr`, and `ship-to-pr` also reads `ship-to-main`, so install them together in the same scope.

## Contributing & authoring

See [AGENTS.md](AGENTS.md) for layout rules and validation before adding or editing a skill.

## Credits

- [`pair-loop`](skills/pair-loop), [`ship-to-main`](skills/ship-to-main), [`ship-to-pr`](skills/ship-to-pr), [`babysit-pr`](skills/babysit-pr), [`leaving-pr-comments`](skills/leaving-pr-comments), and [`open-pr`](skills/open-pr) are adapted from [`t3dotgg/tstack`](https://github.com/t3dotgg/tstack/tree/main/skills), Copyright (c) 2026 Theo Browne, used under the MIT License.
- The guidance on fixing causes over symptoms and on reviewing design, in [`panel-review`](skills/panel-review) and the review loops, adapts ideas from [`pstack`](https://github.com/cursor/plugins/tree/main/pstack), Copyright (c) 2026 Lauren Tan, used under the MIT License.

## License

Apache License 2.0. See [LICENSE](LICENSE). A skill may include its own `LICENSE.txt` if it needs different terms.
