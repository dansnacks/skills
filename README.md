# skills

Danny's Claude Code skills.

| Skill | What it does |
| --- | --- |
| [`ship`](skills/ship/SKILL.md) | Runs a coding task through gates: Design → Plan → Plan review → Build → Simplify → Review → Verify → PR. It stops at an open PR with green CI and a gate report. |
| [`functional-review`](skills/functional-review/SKILL.md) | A UX review by three fresh reviewers in parallel: dead ends, data that contradicts itself, and users who get stuck. `ship` uses it for user-facing work. |
| [`software-factory-setup`](skills/factory-setup/software-factory-setup/SKILL.md) | Entry point of the software factory suite. Audits a repo, sets it up in phases so coding agents can do most of the work with high trust, installs the other suite skills and proposes their triggers as PRs. Run once, then at each phase change and a monthly re-audit. [`guide.md`](skills/factory-setup/software-factory-setup/guide.md) is the shared reference with configs, scripts and a worked example. |
| [`software-factory-planning`](skills/factory-setup/software-factory-planning/SKILL.md) | Turns an approved issue into PR-sized work: sub-issues, one PR each, split only where pieces can be verified and merged independently. Each sub-issue may cover at most one high-risk area. If an inseparable unit spans more than one, keep it together and bring it to the human for a scope decision before building. Says when sub-issues inherit the parent's approval, and keeps a closed PR counted against the work across splits. Runs at intake, on a review blocker that belongs to another unit, and before rethinking a closed PR. |
| [`software-factory-corrections`](skills/factory-setup/software-factory-corrections/SKILL.md) | Turns repeated review corrections into checks (types, lint rules, tests) whose messages name the fix. Runs after each PR review or merge, in a weekly sweep, and after long agent sessions. |
| [`software-factory-pr-gates`](skills/factory-setup/software-factory-pr-gates/SKILL.md) | Acts on the per-PR gates: prepares verification evidence, fixes a failed or holding gate at its cause, and reviews PRs by evidence. Runs on every agent PR. |
| [`software-factory-garden`](skills/factory-setup/software-factory-garden/SKILL.md) | Scheduled upkeep: burns down ratcheted violations so counts only shrink, enforces the comment ban, removes dead code, refreshes the verification feature map. Runs nightly or weekly. |
| [`software-factory-health-report`](skills/factory-setup/software-factory-health-report/SKILL.md) | Weekly health report: revert rate by cohort, gate health, check effectiveness, shadow report and the next readiness gate, with `insufficient data` below 30 PRs. |
| [`software-factory-kill-switch`](skills/factory-setup/software-factory-kill-switch/SKILL.md) | Confirms a kill-switch trip stopped every writer, finds the cause, and runs the monthly drill with a merge already queued. Runs on each trip and monthly. |
| [`software-factory-release-fuzz`](skills/factory-setup/software-factory-release-fuzz/SKILL.md) | The outer loop: on each published release, drives the build like a user, files confirmed findings, then opens one fix PR per bug once a human approves. |
| [`learn-taste`](skills/learn-taste/SKILL.md) | Collects the design corrections you made in a session and turns each into a strict rule with its reason, in `DESIGN.md`, a project skill or a lint check, so the next agent does not repeat the mistake. It proposes, then writes only what you approve. By Emil Kowalski, copied unchanged from [emilkowalski/skills](https://github.com/emilkowalski/skills) at `fba220c` under its MIT licence ([`LICENSE`](skills/learn-taste/LICENSE)). |

## Install

### 1. Install Matt Pocock's skills first

`ship` calls four of them: `code-review` and `tdd` always, `prototype` and `grilling` when you're around to answer their questions. Install them before `ship`. If they're missing, `ship` names them at the start and runs those steps by hand, which works less well.

In an interactive `claude` session:

```
/plugin marketplace add mattpocock/skills
/plugin install mattpocock-skills@mattpocock
```

Tested with `mattpocock-skills` v1.3.1. `ship` refers to these skills by their full names (`mattpocock-skills:code-review` and so on), because Claude Code also has a built-in `/code-review`.

### 2. Install the skills

Clone the repo and symlink each skill, so a `git pull` updates them:

```bash
git clone https://github.com/dansnacks/skills.git
mkdir -p ~/.claude/skills
ln -s "$PWD/skills/skills/ship" ~/.claude/skills/ship
ln -s "$PWD/skills/skills/functional-review" ~/.claude/skills/functional-review
ln -s "$PWD/skills/skills/factory-setup/software-factory-setup" ~/.claude/skills/software-factory-setup
ln -s "$PWD/skills/skills/factory-setup/software-factory-planning" ~/.claude/skills/software-factory-planning
ln -s "$PWD/skills/skills/factory-setup/software-factory-corrections" ~/.claude/skills/software-factory-corrections
ln -s "$PWD/skills/skills/factory-setup/software-factory-pr-gates" ~/.claude/skills/software-factory-pr-gates
ln -s "$PWD/skills/skills/factory-setup/software-factory-garden" ~/.claude/skills/software-factory-garden
ln -s "$PWD/skills/skills/factory-setup/software-factory-health-report" ~/.claude/skills/software-factory-health-report
ln -s "$PWD/skills/skills/factory-setup/software-factory-kill-switch" ~/.claude/skills/software-factory-kill-switch
ln -s "$PWD/skills/skills/factory-setup/software-factory-release-fuzz" ~/.claude/skills/software-factory-release-fuzz
ln -s "$PWD/skills/skills/learn-taste" ~/.claude/skills/learn-taste
```

If you'd rather copy them, copy every skill folder (`cp -R skills/skills/ship skills/skills/functional-review skills/skills/learn-taste skills/skills/factory-setup/* ~/.claude/skills/`) and re-copy after every pull, or Claude keeps loading the old versions. The software factory suite reads `software-factory-setup/guide.md` from its sibling folders, so install all eight together.

### 3. Remove old copies

If you have an older `functional-review` as a command, delete `~/.claude/commands/functional-review.md` so it doesn't shadow the skill. Same for any older `ship` in `~/.claude/skills/` or `~/.claude/commands/`.

### 4. Check it loaded

Start a new Claude Code session and type `/`. `ship`, `functional-review` and `mattpocock-skills:code-review` should all be in the list. `ship` still works without `functional-review`; it folds the UX checks into its own review.

## Optional

- **A project verify skill** — if your repo has `.claude/skills/verify/SKILL.md`, `ship` adds its commands to the verify set.
- **A personas file** — if your repo has `docs/PERSONAS.md` listing its user types, `ship` writes its user stories for those roles, and `functional-review` checks each one and flags user types the code supports but the file doesn't list (or the reverse). Without it, `functional-review` works the user types out from the code.

## How ship works

- **Size first.** S gets an inline design and one review. M gets every gate. L gets split into PR-sized slices.
- **Fresh adversarial eyes.** Subagents with isolated context review the plan before any code and the diff after it. They are told the work is broken and asked to find how.
- **Simplify before review,** so the reviewers read the code that ships.
- **One fix loop.** Every fix (except copy, comment or formatting changes) gets a fresh review of what changed. Review findings, a failed verify and red CI all share one cap of 3 rounds.
- **Ends at an open PR with green CI.** A person merges. The repo's own rules (`CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`) win wherever they cover branching, tests, commits, PRs or merging.
- **Unattended runs** write their assumptions into the design doc and list open questions in the final report.
