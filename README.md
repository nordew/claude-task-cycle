# claude-task-cycle

Two Claude Code files that take a task from a one-line brief to a reviewed pull request:
a task-cycle command and the review skill it calls. They come from daily use on real
projects, with the project-specific parts moved into one config block.

## What each file does

`commands/task-cycle.md` is the `/task-cycle` slash command. It runs one task end to end:

1. Cuts a branch from a fresh base into its own git worktree, so your main checkout stays untouched.
2. Maps the code with cheap `Explore` agents and writes a plan file.
3. Hands the plan to one coder subagent and keeps this session as the lead: it reads the
   diff, re-runs the narrowest check, and does not trust a report it has not reproduced.
4. Holds the coder to a set of test rules: tests written from the spec, every new test
   proven by a deliberate break, no loosening or skipping existing tests, and a `BLOCKED:`
   line instead of a hacked green suite.
5. Sends the branch to a fresh reviewer, fixes every finding including nits, and allows a
   second round only when a fix added new logic.
6. Opens a PR and ends with a report table: checks with counts, review rounds, rejected
   findings with reasons, test cleanup, PR URL.

`skills/review/SKILL.md` is a staff-engineer code review of a diff, branch, PR or path. It
runs three parallel reviewers (tools, correctness and tests, readability and slop), verifies
each finding against the code, and reports only what breaks in production, hurts later, or
cannot be read. You can also run it on its own as `/review`.

`skills/review/references/` holds per-language checklists (`go.md`, `python.md`,
`typescript.md`) that the reviewers read when the diff contains that language.

## Install

```sh
git clone https://github.com/nordew/claude-task-cycle.git
mkdir -p ~/.claude/commands ~/.claude/skills
cp claude-task-cycle/commands/task-cycle.md ~/.claude/commands/
cp -R claude-task-cycle/skills/review ~/.claude/skills/
```

For one project only, copy into that repo's `.claude/commands/` and `.claude/skills/` instead.
If you already have a skill named `review`, rename the folder and set `review_skill` in the
config block to the new path.

Needs `git` and, for the default delivery, an authenticated `gh` CLI.

## Use

```
/task-cycle add rate limiting to the public search endpoint, 60 req/min per API key
/task-cycle 142            # with tracker: github, reads issue #142 as the spec
/task-cycle @briefs/search-limits.md
```

## Tune it to your project

Open `commands/task-cycle.md` and edit the `## Config` block at the top. Nothing below it
needs a change. The defaults work on a plain git + GitHub repo: branch from `origin/main`,
checks read from your CI config, PR to `main`. Every other step is `off` until you set it.

| Key | Default | Set it to |
|---|---|---|
| `base_branch`, `remote` | `main`, `origin` | your trunk |
| `branch_name`, `worktree_dir` | `{slug}`, `../{repo}.wt/{slug}` | your naming scheme |
| `repos` | `[.]` | several repo paths for cross-repo work; shared libraries go first |
| `integration_branch` | `off` | a branch like `develop` that PRs target and gets merged in first |
| `project_rules` | `CLAUDE.md`, `AGENTS.md` | any rule files the coder and reviewer must follow |
| `frozen_paths` | `off` | globs the cycle must stop at |
| `risk_gate` | `off` | a command or skill `.md` that vets the plan for money, auth or data-deletion work |
| `decision_rules` | `off` | a `.md` listing the only reasons to stop and ask you |
| `tracker` | `none` | `github` to read, create and comment on issues with `gh` |
| `checks` | `auto` | an explicit list of check commands |
| `preflight`, `known_red` | `off` | a CI-gates script; a file of tests already red on the base |
| `models`, `reviewer_agent` | haiku / sonnet / opus, `general-purpose` | your model split and agent types |
| `security_scan`, `contracts_pass` | `off` | a command or `.md` for a security pass and a contract summary |
| `work_log`, `state_dir`, `parked_file` | `off` | dirs and files for decision logs, resumable runs, blocked-task handoffs |
| `deliver`, `ship_command` | `pr`, `off` | `command` plus your merge script, or `off` to stop at the branch |
| `dev_verify` | `off` | a check on a test env, run when you pass `--verify` |
| `post_merge_check`, `deploy_workflow` | `off` | `on` plus the deploy workflow to wait for before checking production |
| `clipboard`, `cleanup_worktree` | `off`, `false` | `pbcopy` / `xclip -sel clip`; `true` to remove the worktree at the end |

A value ending in `.md` is a command or skill file that a subagent reads and follows; any
other value runs as a shell command in the worktree.

## TODO

- soon: a plan command that pipelines into exec

## License

MIT, see [LICENSE](LICENSE).
