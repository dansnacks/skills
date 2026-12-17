---
name: software-factory-setup
description: Entry point of the software factory suite. Audit a repository and set it up, phase by phase, so coding agents can do most of the work with high trust. Covers structural constraints, lint rules whose errors name the fix, ratchets, a near-total comment ban, a short rule table, a runtime verification skill with a feature map and CLI driver, formal and property-based checks, review by verification artifacts, gated agent auto-merge, and an outer loop only once the foundations hold. Installs the other suite skills and proposes their CI workflows and triggers. Run once on request, then again at each phase transition and for a monthly re-audit. Use when asked to make a repo agent-ready, set up a software factory, reduce agent slop, enable agent auto-merge, build a verification skill, or audit a codebase for autonomous agent work.
---

# Software factory setup

Implement the trusted policy in guide section a and preflight in section j before unattended dispatch. Treat the role table as defaults and the three workflow login lists as checked mirrors of base policy, never independent configuration. Verify identity separation again at the merge gate.

This skill is the procedure for the one-time audit and the phased setup. It is also the entry point of a suite of skills that keep the factory running afterwards, each fired by its own trigger. The shared reference, `guide.md` in this folder, has the reasoning, configs, scripts and a worked example; section letters such as (k) refer to it.

## The suite

| Skill | Runs | What fires it | Job |
|---|---|---|---|
| `software-factory-setup` | once, then at each phase transition and a monthly re-audit | human request | audit, phased setup, installs and wires the suite, readiness gates |
| `software-factory-planning` | at intake of every approved issue; when a review blocker belongs to another unit; before rethinking a closed PR | the builder picking up an approved issue, a review blocker, a closed PR | splits approved issues into sub-issues, one PR-sized unit each |
| `software-factory-corrections` | after each PR review or merge; weekly sweep; after long agent sessions | review and merge events, a schedule, a session-end hook, a human | turns repeated corrections into checks whose messages name the fix |
| `software-factory-pr-gates` | on every agent PR | the agent's own push, a failed or holding gate, a green `check` on an agent PR | prepares evidence, reads failed gates, reviews by evidence and returns verdict text for the trusted publisher |
| `software-factory-garden` | nightly burn-down, weekly everything | a schedule | ratchet burn-down, the comment ban, dead code, drift, the feature map |
| `software-factory-health-report` | weekly, with monthly checks | a schedule, a human | revert rate, gate health, check effectiveness, shadow report, gate status |
| `software-factory-kill-switch` | on a trip; monthly drill | the revert monitor's trip issue, a human, a drill flagged as due | confirms the monitor's stop, proves it works, finds the cause, reports |
| `software-factory-release-fuzz` | the newest published release, once gate B holds | the release event, an operator's rerun | drives the release build like a user; issues first, fix PRs later |

The per-PR checks themselves (`check`, the baseline guard, verification smoke, the evidence check, the merge gate) and the hourly revert monitor, which on a trip stops every writer, are CI workflows with no agent in them. This skill installs them; `software-factory-pr-gates` and `software-factory-kill-switch` cover the moments an agent has to act on them.

## Trigger and cadence

- **What fires it.** A human request, the first time ("make this repo agent-ready", "set up a software factory"). Then a human request at each phase transition: when `software-factory-health-report` says every exit row of the current phase holds, or when the human asks. And a monthly re-audit, which the first health report of each month flags as due.
- **How to wire it.** Nothing to schedule. This skill changes guardrail files, branch rules and switches, so it runs only when a human starts it. The health report's next-step line is the reminder.
- **What it wires.** Every other skill's trigger, each at its phase (see "Install and wire the suite"), as a PR. The human turns each one on.

## The method

1. **Trust is the goal.** Trust comes from the agent's environment, not from prompts. Invest in the environment until agents do the right thing by default.
2. **Spend effort as an inverse pyramid.** Most effort goes into the codebase itself: API design, architecture, one supported way per concern, boundaries. Then lint rules, types, compilers and tests. Then runtime and formal verification. Last and smallest, a little prose for judgment.
3. **The codebase is a garden.** Agents copy whatever looks established, including workarounds and dead code. Keep it pristine, and remove what you do not want copied.
4. **Every correction becomes a check.** Make it a deterministic check whose error message names the fix, or remove the problem through API design or architecture. Ratchet existing occurrences: block new ones, then burn down the old. Do this enough and nothing is left to review, so agents merge most of their own PRs.
5. **Ban about 99% of comments.** Comments go stale, people skip them, nothing enforces them, and agents use them to justify workarounds. Keep only machine-read directives.
6. **Review evidence, not diffs.** Reviewers look at verification artifacts: videos, screenshots, state charts, model-check results. Most tokens go to verification.
7. **Foundations before factories.** If the inner loop produces bad code, automating it produces more bad code. Build the outer loop only once the inner loop holds.

## Guardrails

Read these first. They override everything below. Every skill in the suite carries the same six.

1. **Ask before anything irreversible or outward-facing.** Never do these without the human's explicit approval in this session: deploys or releases; force-push or history rewrites on shared branches; enabling auto-merge, or merging a PR yourself (the merge gate queues agent merges); changing branch protection, rulesets, required checks or CODEOWNERS; turning on scheduled or release-triggered agents; deleting data, including data directories you did not create; messaging users or customers; spending more than the agreed budget; creating tokens or granting permissions. Prepare these as PRs or written proposals. The human flips the switch.
2. **One PR per verifiable unit.** One rule, one boundary, one skill, or one cleanup batch per PR. Each PR carries its own proof (see `software-factory-pr-gates` for sizing and verification-batching rules).
3. **Never weaken a check to make it pass.** No lowering severities, widening ignores, raising baselines, skipping or quarantining tests, mocking the thing under test, or shortening a verification journey. Exceptions need an inline reason, an expiry and human approval. If a check is wrong, say so and fix the check in its own PR.
4. **Findings stay findings.** If verification finds a product bug, report it. Do not change the harness or the property to hide it.
5. **Prove, don't assert.** A check counts once you have seen it fail on a real past violation and pass on main; when the repo has no such history, a labeled fixture that reproduces the mistake as it was seen stands in. A skill counts once it has run end to end. Proxies do not count: "it compiles", self-reports, file timestamps, cached output. A number you could not measure is `unavailable`, never zero.
6. **Clean up only what you started.** Show that a process or directory is yours before you stop or delete it, wait for processes to exit before deleting their data, and never wipe or reuse a directory you did not just create. Evidence survives cleanup.

For this skill: installing a suite skill turns nothing on. Wiring a trigger is a PR; adding a job to a switch is the human's act. Turning off auto-merge, the outer loop or a job that opens PRs is a safe, reversible action anyone may take. Turning off the health report or the kill-switch responder removes oversight, so only a human does that.

## Skills and fallbacks

Skill names in backticks that start with `software-factory-` are this suite's. Other skill names in backticks come from pstack (if installed). When a skill is in your skill list, invoke it by name. Otherwise use the fallback. The last column names the suite skill that keeps using it after setup.

| Job | pstack (if installed) | Fallback | Used later by |
|---|---|---|---|
| Find repeated mistakes and encode them | `correct` | Phase 1 steps 2 to 4 below; the full procedure is in `software-factory-corrections` | `software-factory-corrections` |
| Prune agent-facing prose | `no-prose` | Classify each line: restates code (delete), enforceable (write the check, prove it, delete the line), judgment (keep, or move to a scoped rule or skill) | `software-factory-corrections`, `software-factory-garden` |
| Remove justification comments from a diff | `no-comments` | List comments the diff adds. For each, fix the root cause or encode the constraint as a type, test or lint rule, then delete it | `software-factory-pr-gates`, `software-factory-garden` |
| Learn from a session | `reflect` | List corrections, quirks and skipped checks. Route enforceable items to a check backlog and the rest to skill edits. Ask before editing skills | `software-factory-corrections` |
| Build the runtime verification skill | `create-verification-skill` | "Verification skill fallback" below | this skill |
| Keep it current | `maintain-verification-skill` | Per feature file: compare with source, do a live pass, sort drift into doc drift, harness gap or product gap; one PR of proven fixes | `software-factory-garden` |
| First formal or property target | `create-formal-verification-skill`, `maintain-formal-verification-skill` | Pick a promise where a break harms users and tests rarely reach the breaking case. Model checker for orderings, proof assistant for all-sizes properties, property-based tests otherwise. Show the property failing on a broken variant | this skill; `software-factory-garden` and `software-factory-pr-gates` keep models in step |
| State machines for review | `statechart` | Mermaid `stateDiagram-v2` in user words. Replay any counterexample against the real code as a test | `software-factory-pr-gates` |
| Risky diffs | `blast-radius` | Name the one fact the change's safety depends on. Prove it by running code. Report the proof level: 1 said so, 2 file:line, 3 bad case shown impossible, 4 ran it, 5 reproduced in the running app | `software-factory-pr-gates` |
| Long or unattended runs | `show-me-your-work` | Append-only TSV decision log: ts, phase, decision, why, evidence, result. End the report with an "Attention" section | every recurring skill |
| Vague task | `sharpen` | Rewrite as goal, smallest change, acceptance check | |
| Design before code | `architect` | Write types, signatures and module layout first | `software-factory-corrections` |
| Compare approaches | `arena` | Build N candidates in separate worktrees and pick a base on evidence | `software-factory-pr-gates` |
| Fan-out work | `swarm` | One recipe, one verification contract, N workers, one report | `software-factory-release-fuzz`, `software-factory-garden` |
| Contested design | `interrogate` | Ask two or three models from different vendors to attack it | `software-factory-pr-gates` |
| Principles | `principle-encode-lessons-in-structure`, `principle-prove-it-works`, `principle-build-the-lever` | If the fix is structural, use only the structural fix. Verify the real thing directly. When work is not trivial, build the tool (codemod, script, rerunnable check) instead of doing it by hand | every skill |

## Step 0: Restate and scope

1. Restate the goal and the smallest useful change in two sentences.
2. Find out: the stacks and package managers, how CI runs, the git host, the agent tools in use, the budget, and which phases the human wants now.
3. For the suite, also find out: where skills live for the agent tools in use (the project's skills directory, `.agents/skills/` in these examples, or the user's), what will run agents from CI (`scripts/agent-run.sh` wraps it), which agent identities exist (one to author, one to review evidence, one for the outer loop), which people may dispatch a job by hand (`FACTORY_OPERATORS`), how releases are published, the caps for each recurring run (PRs, money, time), and where reports should go.
4. Ask the human two separate questions: "May agents split approved issues into sub-issues without asking?" and "Do sub-issues wholly inside an approved parent inherit its approval?" Record each answer in the human's own words, with who gave it and when, in the setup notes (`docs/factory/setup-notes.md`, or wherever the repo records the human's setup decisions). `software-factory-planning` splits only on a yes to the first and builds a sub-issue without asking only on a yes to the second; a missing answer counts as no.
5. Say which guardrail actions you expect to need and when you will ask.

## Step 1: Audit

Collect evidence before scoring. Run, adapting paths to the repo (the exporter uses GNU `date -d`; use `date -v` on macOS):

```bash
# the exporter from guide section (a), saved as a scratch file until Day 1 commits it
bash export-merged-prs.sh 90 > /tmp/merged-prs.json
jq length /tmp/merged-prs.json
git ls-files | grep -iE '(^|/)(agents|claude)\.md$|^\.[^/]+/rules/|copilot-instructions\.md$'
git grep -cIE 'eslint-disable|@ts-ignore|@ts-expect-error|as any|type: ignore|noqa|nolint'
git grep -nIiE 'workaround|hack|for now|temporar|TODO|FIXME' | head -50
git ls-files | grep -E '\.dependency-cruiser|\.importlinter|\.golangci\.ya?ml|eslint\.config|pyproject\.toml|\.tla$|\.lean$'
```

The merged-PR records are the one source for throughput, revert rates, review load and the revert monitor; the exporter fails rather than truncate, so a busy repository never loses records silently. On another host, export the same fields from its API under the same rule; with no API access or no history, mark those metrics `unavailable`. Also read: the CI workflow files (compare their commands with local scripts), the lint configs (look for bans and their messages), the test layout, any e2e or app-driving harness, and any skills directory. If `gh` is authenticated, pull human review comments for the last 30 days (guide section (a): people with write access, never an identity in `AGENT_LOGINS`) and group them into mistake classes, counting a mistake once per PR or session, never once per comment.

Score each dimension:

- **0**: absent.
- **1**: exists only as prose or convention.
- **2**: enforced but leaky: not in CI, no fix-naming message, never shown failing, or local and CI commands differ.
- **3**: enforced in CI, shown failing on a real past violation (or a labeled fixture when there is no history), and listed in the rule table.

| ID | Dimension | What 3 looks like |
|---|---|---|
| A1 | One check command | `check` runs format, lint, types, tests and the dependency graph; CI runs the same command; every test file is run by some CI job, and CI fails when a suite exists that no job discovers (database and integration suites included) |
| A2 | One supported way | each common concern has one way; legacy ways deleted or fenced; values that come from an outside service (instrument or asset names, amounts, IDs, signing domains) are defined in one module, banned as literals elsewhere, and pinned by contract tests against that service's documented shape; user journeys that span several screens are scored as one joined flow, not as separate pieces |
| A3 | Boundaries | directory names encode where code runs; a dependency-graph check enforces them |
| A4 | Risky APIs | nuanced or risky APIs allowed only inside one wrapper directory; messages name the replacement |
| A5 | Ratchets | legacy violations baselined per file and rule; a CI guard keeps baselines shrink-only outside guardrail-only PRs |
| A6 | Comments | about 99% of comments banned by a lint rule with a ratchet; only machine-read directives remain; no workaround justifications in code |
| A7 | Types | strict mode; domain states as tagged unions; parsing at boundaries |
| A8 | Tests | behavior tests through public surfaces; mocks only at production boundaries |
| A9 | Agent instructions | short file; a rule table pairing each rule with its enforcer; prose only for judgment |
| A10 | Runtime verification | a skill with Launch, Doctor, Drive, Evidence, Cleanup, Helpers, proven end to end |
| A11 | Feature map and driver | features in user words; a reusable CLI driver with its own tests |
| A12 | Formal or property checks | at least one high-value property, shown failing on a broken variant, in CI |
| A13 | Correction loop | corrections logged; classes turned into checks; zero repeat corrections on enforced rules |
| A14 | Review by evidence | PR template with an Evidence section; CI requires evidence for the head commit; risky diffs get a blast-radius check |
| A15 | Guardrail ownership | CODEOWNERS and branch protection cover the guardrail files and every high-risk path |
| A16 | Metrics | revert rate by cohort from merged-PR records, review comments per PR, throughput, verification's share of tokens and key performance numbers tracked; unmeasurable ones marked `unavailable` |
| A17 | Auto-merge readiness | every item of gate A holds |
| A18 | Outer-loop readiness | every item of gate B holds |

Write the result as a table with columns `ID | Dimension | Score | Evidence | Gap | Next PR`. Evidence is a `path:line`, a command with its output, or "not found" with the search you ran. Never score from memory.

## Step 2: Plan

1. Start at the lowest phase whose exit criteria are not met. Do not skip phases.
2. List the PRs for that phase, one verifiable unit each, in order.
3. Mark every step that needs a guardrail approval.
4. Include the suite PRs the phase calls for (see "Install and wire the suite").
5. Show the plan to the human before starting work that needs approval.

## Install and wire the suite

Installing a skill changes nothing by itself. A suite skill runs on its own only once its trigger is wired and its switch is on, and only a human turns a switch on. Guide section (o) has the conventions and the workflow sketches.

1. **Where.** Install into the project's skills directory, `.agents/skills/` in these examples (adapt the path to your agent tool), so agents started by CI find the skills and CODEOWNERS covers them. The user's skills directory works for one person's local use, but no recurring trigger can reach it.
2. **Copy the suite side by side,** this folder included, because the other skills read `software-factory-setup/guide.md`. If a folder of the same name already exists, show the diff in the PR instead of replacing it silently. This is one guardrail-only PR; the human merges it.

   ```bash
   skills_dir=.agents/skills
   suite_dir=<the folder that holds this skill's folder>
   for skill in software-factory-setup software-factory-planning software-factory-corrections software-factory-pr-gates \
     software-factory-garden software-factory-health-report software-factory-kill-switch \
     software-factory-release-fuzz; do
     mkdir -p "$skills_dir/$skill"
     cp -R "$suite_dir/$skill/." "$skills_dir/$skill/"
   done
   ```

3. **Runner, identities, tokens and switches.** `scripts/agent-run.sh` maps `--skill <name>` to whatever runs your agents and enforces each run's caps. Recurring jobs open PRs as an agent identity listed in `AGENT_LOGINS`, with that identity's own token. The trusted verdict publisher is a separate identity, listed in `REVIEWER_LOGINS` and `AGENT_LOGINS`, with its own token, `FACTORY_REVIEW_TOKEN`, never passed to the read-only reviewer. Every agent token may read repository variables, so a skill can re-check its switch before each write; no agent identity may write repository variables or workflow files. The token that writes variables, cancels workflow runs and cancels queued merges, `FACTORY_ADMIN_TOKEN`, is used only by the revert monitor, which runs no agent, and lives in an environment, `factory-admin`, that only the default branch can use; `FACTORY_ADMIN_LOGIN` names its identity. `FACTORY_JOBS`, a repository variable holding a JSON array that starts as `[]`, lists the recurring jobs a human turned on, next to `AGENT_AUTOMERGE` (section k) and `FACTORY_FUZZ` (section m). `FACTORY_OPERATORS`, a JSON array of logins that only a human edits, lists the people whose manual dispatch may run a job while its switch is off; an empty or missing list lets no dispatch through. Guide section (o) says which kind of token suits which job; a GitHub App installation token expires after an hour. Creating the identities, the tokens, the environment and the variables is the human's step, or yours only with approval in this session.
4. **Wire each trigger at its phase,** one PR per workflow, from the trigger block in the skill's "Trigger and cadence" section and the sketches in guide section (o). Merging the PR enables nothing.
5. **Prove the wiring before asking.** With the human's approval, have an operator dispatch it once by hand (`gh workflow run <file>`), then read its report, its decision log and any PR it opened. Prove the dispatch rule once, in three separate cases: an operator's dispatch runs, an agent identity's dispatch is skipped, and every dispatch is skipped while `FACTORY_OPERATORS` is unset. The trip responder's dispatch is a dry run on a past trip issue, such as the last drill's. Release fuzzing runs only in the mode its switch holds, so its first shadow runs are its proof, and a release your publishing automation publishes must start it through the `release` event. A wiring that never ran is a draft.
6. **Ask.** Show the run and ask the human to add the job to `FACTORY_JOBS`. Record in your report who turned it on and when.

| Skill | Wire its trigger | Switch | Needs first |
|---|---|---|---|
| `software-factory-planning` | Day 1, step 8: its planning section and rule table row go into the instruction file | none: the builder runs it | the suite installed (Day 1, step 7), the rule table (Day 1, step 5) and both setup answers (Step 0) |
| `software-factory-corrections` | Month 1, step 1 | `corrections` in `FACTORY_JOBS` | the Day 1 exit: `check`, the ledger and the rule table exist |
| `software-factory-pr-gates` | Week 1, step 6: the instruction file and PR template name it; the evidence reviewer in Month 1, step 2, with the merge gate; optional failure trigger after Month 1 | `pr-review` in `FACTORY_JOBS` for the evidence reviewer; `pr-gates` for the optional failure trigger | the PR template and the evidence check; for the reviewer, its own identity |
| `software-factory-garden` | Month 1, step 3: one PR with the weekly and the nightly schedule | `garden` (weekly, from Month 1) and `garden-nightly` (burn-down, from Stage A) in `FACTORY_JOBS` | ratchets, the comment rule and the verification skill |
| `software-factory-health-report` | as soon as the baseline exists, and no later than Month 1, step 6 | `health-report` in `FACTORY_JOBS` | `docs/factory/baseline.md` |
| `software-factory-kill-switch` | Month 1, step 5, with the revert monitor | `kill-switch` in `FACTORY_JOBS`, for the optional automatic investigation only | the merge gate and the revert monitor |
| `software-factory-release-fuzz` | Stage B | `FACTORY_FUZZ`: `shadow`, then `prs` | gate B, then gate C |

## Phase 1: Day 1

Steps:

1. **Baseline.** In one guardrail-only PR, write `.github/factory-policy.json` (the windows, the minimum sample with a default of 30, the monitor's cohort, window and limits, and the review-load window and comment types) and add `scripts/export-merged-prs.sh` and `scripts/review-load.sh` (guide, section a) and `scripts/revert-rate.mjs` (section k). Then write `docs/factory/baseline.md`, dated, quoting the policy: merged PRs per week and the revert rate over the policy's windows, by cohort, from the exported records; median and p90 human review comments per merged PR over the review-load window, agent PRs and human PRs separately; up to five correction classes with their occurrences. Write `unavailable: <reason>` for anything you cannot measure yet. For escape hatches, record the exact command and pathspec, limited to product code (for example `-- src`), so `software-factory-health-report` repeats the same count; the suite's skills and docs quote these patterns and must never count. Record the targets you chose for the exit table. The weekly report, the revert monitor and every exit row use the same exporter, collector and policy, so they cannot disagree about a window, a sample or a limit.
2. **Corrections ledger.** Run `software-factory-corrections` in `backfill` mode, reading it from the suite's folder until step 7 installs it. It runs `correct`, or the fallback: mine reverts, follow-up fixes, review comments, instruction-file lines and workaround comments. A class counts once it has two independent occurrences: two PRs or two sessions, never two comments on one PR. A young repo may have few or none yet. Save it as `docs/factory/corrections.tsv` with columns `date, class, occurrence, examples, status, enforcer`, one row per occurrence.
3. **One command.** Add a `check` script (or Makefile target) and make CI call exactly that command.
4. **First check.** Take the top class through `software-factory-corrections` in `encode` mode and fix it at the highest level that works: architecture, then types, then a lint or CI check whose message names the replacement, then a behavior test, and prose last. If the pattern already exists in the codebase, ratchet it: fail only on new occurrences. A baseline lands in a guardrail-only PR (config, rules, baselines, scripts, CI), so its counts are the base revision's; the baseline guard keeps every other PR shrink-only. If no class has two occurrences yet, ask the human to choose one invariant the code already relies on, such as a process boundary or a wrapper every caller must use, and encode and prove that instead, through the same mode. Record in the baseline that the first check is an invariant, who chose it and why. The ledger stays as it is and gains classes only as corrections really repeat.
5. **Trim the instruction file.** Run `no-prose`, or the fallback. Add a rule table: `Rule | Enforced by | Fix named in the message`.
6. **Guardrail ownership.** Draft CODEOWNERS entries for the guardrail files (lint config, baselines, CI, scripts, the instruction file, the verification skill and the suite's skills directory) and every high-risk product path. This changes review requirements, so the human approves and merges it.
7. **Install the suite.** Copy the suite's skills into the skills directory in one guardrail-only PR ("Install and wire the suite", steps 1 and 2). This wires no trigger and turns nothing on.
8. **Wire planning.** In one guardrail-only PR, add the planning section from `software-factory-planning` ("Template text for a repo's instruction file") to the instruction file, with the lines that match the two answers recorded in Step 0, and its row to the rule table. From then on, every approved issue goes through the skill before a build starts. The human merges it.

How to prove:

- Run the new check on the old version of a file that had a real past violation. For ESLint: `git show <sha>:<path> | npx eslint --stdin --stdin-filename <path>`. For ruff: `git show <sha>:<path> | ruff check --stdin-filename <path> -`. It must fail with the new message. Paste the command and output into the PR.
- With no such history (a new repo, or a mistake caught before it landed), pipe a minimal reproduction of the mistake, as it was seen, through the same command, or add it as an invalid case in the rule's tests. Label the proof `fixture`.
- `check` passes on main, and the CI log shows the same command.

Exit: the Day 1 rows of the exit table. If CI cannot run the same command as local runs, stop and report what blocks it.

## Phase 2: Week 1

Steps:

1. **Boundaries.** Encode the most important split in directory names and enforce it with a dependency-graph tool: dependency-cruiser for TypeScript, import-linter for Python, depguard and `internal/` for Go. Use `architect` if the module layout needs to change first. Baseline existing violations.
2. **More classes.** Encode the next two to four correction classes with `software-factory-corrections`, one PR each, each with a fix-naming message and a ratchet if needed. Use `principle-build-the-lever` for cleanups: fix one instance by hand, then write the codemod or script and rerun it on that instance.
3. **Comments.** Add the comment rule with a ratchet. From now on, `software-factory-pr-gates` runs `no-comments` (or its fallback) on every agent diff before review, and `software-factory-garden` burns the ratchet down.
4. **Dead patterns.** Run `software-factory-garden` once by hand for its dead-code task: delete dead code (knip, vulture, deadcode). Finish or revert half-done migrations. Fence legacy modules that cannot go yet: garden proposes each fence, and `software-factory-corrections` encodes it once the human approves.
5. **Verification skill.** Run `create-verification-skill`, or the fallback below. Cover the top three to five features.
6. **Evidence in PRs.** Add a PR template with an Evidence section and a CI check that, when product code changes, requires the evidence line for the current head commit on a clean tree (`verified <sha> clean ...`, printed by the driver's cleanup). A failed lookup fails the check. Point the instruction file's "Before you push" section and the template's Evidence section at `software-factory-pr-gates`.

How to prove:

- After a verification run, `ls` the artifacts directory and run `pgrep -f` with the run's profile path: the evidence exists and nothing from the run is alive.
- Point doctor at a stale build; it must fail.
- Add a cross-boundary import on a scratch branch; the dependency check must fail. Discard that change afterwards.

Exit: the Week 1 rows of the exit table.

### Verification skill fallback

Create a project-local skill at `.agents/skills/verify-<app>/`. Adapt the path to your agent tool's skills directory.

1. Interview the repo. Surface: what the user touches. Run: the exact start command, and what "usable" means. Drive: how a program acts on it, and which handles are stable. Observe: where results land. Isolate: a new temp directory and a free port per run, a throwaway account.
2. Write `SKILL.md` with six sections. **Launch:** exact command; each run gets a new directory it refuses to reuse, an empty profile and a free port, under a named run handle so two runs can live side by side (guide section f, `VERIFY_HANDLE`); readiness means usable; it names its teardown. **Doctor:** one read-only "is this instance worth driving?" check, including whether the running build matches HEAD. **Drive:** real selectors or commands with stable handles. **Evidence:** the real user path; capture the action and the resulting state; check side effects where they land; mock only at production boundaries; record what any dry run skipped; end with a manifest naming the commit verified and whether the tree was clean. **Cleanup:** stop only processes you can show this run started, wait until they have exited, then delete only what launch created; evidence survives. **Helpers:** executable scripts with their invocations shown, including a restart that keeps the profile and a smoke run that cleans up even when a step fails.
3. Seed `features/README.md` (feature, what users call it, file) and one file per top feature, with the headings "Sub-features", "How to get to it (user POV)", "Driving it with <harness>" and "Gotchas".
4. Put repeated actions in a small CLI driver: one command per user-level step, including fixture steps that create the data a journey needs through the UI; one line of JSON output; errors that name the next command to run. Give the driver its own tests.
5. Run it end to end once. A skill that was never executed is a draft.

Never weaken a journey to make it pass. From Month 1, `software-factory-garden` keeps the skill and its feature map current.

## Phase 3: Month 1

Steps:

1. **Correction habit.** Do this step before step 2: once an agent reviews PRs, corrections arrive with the first review, and without the loop they turn into repeated review rounds and prose. If no human will read PRs, ask the human now whether the review agent's blockers count as corrections, and wire the gate option if they do (`software-factory-corrections`, "Trigger and cadence"). Turn each new correction into a check within one working day. Wire `software-factory-corrections` to run after each PR review or merge, with a weekly sweep over review comments and reverts, and with a `session` run (`reflect`, or its fallback) after long sessions. Prepare the wiring as a PR; the human turns it on.
2. **Review by evidence.** Read Evidence first, run `blast-radius` for risky diffs and require proof level 4 or 5 for their safety facts. Use another vendor's model for independent review. Wire the trusted review job (guide sections j and o) behind `pr-review` in `FACTORY_JOBS`: after `check` passes, run `software-factory-pr-gates` in read-only `review` mode and publish through a separate trusted step. Require an `ok` verdict on the current head for automatic queueing. Test recovery before enabling the job.
3. **Verification in CI.** Add a smoke run (launch, doctor, one journey per top feature, cleanup) that uploads artifacts. Wire `software-factory-garden` weekly; its feature-map task runs `maintain-verification-skill`, or the fallback. Track verification's share of tokens; it should be the largest share.
4. **First formal or property target.** Run `create-formal-verification-skill`, or the fallback in the table. Use `statechart` to give reviewers a chart in user words.
5. **Merge gate, revert monitor and kill switch.** Add the merge gate: a required check that decides for each head commit, reads the high-risk list from the base branch, fails closed, holds any PR that adds a lint or type exception for a human, holds an agent PR until the evidence reviewer's `ok` verdict names its head commit, labels the agent PRs it would auto-merge, and records each eligible head as a comment on the PR. Add the revert monitor over the exported records, under the policy. On a breach, a drill or a failure of its own, while anything that writes is on, it does the whole stop itself, with no agent: auto-merge, release fuzzing and every writer job off, writer runs and queued merges cancelled, and the variables read back to check the stop held. Wire `software-factory-kill-switch` for trips and drills. Open these as PRs. Making the gate required and turning anything on is the human's call.
6. **Auto-merge in shadow.** With auto-merge off, the gate labels what it would merge (`would-auto-merge`) and records each eligible head. Follow every recorded head to what really happened: merged as is, changed after a human's review, closed unmerged, or reverted. A head that later lost its label, or whose PR closed, stays in the report. `software-factory-health-report` produces this shadow report every week; wire it now if it is not running yet.

How to prove:

- The shadow report lists every recorded head with its outcome, including a scratch PR that lost its label after a later push, and lists unresolved cases by name; its revert numbers come from `scripts/revert-rate.mjs` over the same exporter and policy as the baseline.
- Break the merge gate's input on a scratch PR (an unreadable list, a malformed variable); it must fail. Add an exception on a scratch PR; it must wait for a human approval.
- On a small agent PR outside the high-risk list, the gate holds it with "no evidence review" until the verdict lands, labels it on `ok`, holds it on a verdict that asks for a human, and holds it again after a new push. Verify stale results are discarded and duplicate delivery produces only one review.

Exit: the Month 1 rows of the exit table. Then present the shadow data and ask the human whether to turn on auto-merge (gate A), for which identities and which risk class. Do not turn it on yourself.

## Phase 4: Month 2 and later, the factory

Four stages, in order. Each starts only when its gate below holds and the human approves it.

1. **Stage A: low-risk auto-merge.** The human fills `AUTOMERGE_LOGINS` and turns the switch on. Then schedule upkeep (feature-map maintenance, correction mining, ratchet burn-down): ask the human to turn on the nightly burn-down of `software-factory-garden` (`garden-nightly`), and confirm that its weekly run and the weekly sweep of `software-factory-corrections` are on; one PR per verifiable unit, through the merge gate like any agent PR. Use `swarm` for fan-out with one recipe and one verification contract, and `show-me-your-work` for the decision log.
2. **Stage B: release fuzzing in shadow.** Wire `software-factory-release-fuzz`: build the newest published release in its own read-only checkout, run the runner and skills from the default branch, drive the build like a user, confirm each finding on fresh launches, deduplicate, and file issues only. Each run report lists the published releases no run fuzzed. The human sets `FACTORY_FUZZ` to `shadow`.
3. **Stage C: fix PRs, merged by humans.** Each fix starts from a failing repro. The factory's own identity is in `AGENT_LOGINS` but not in `AUTOMERGE_LOGINS`, so the gate only labels what it would merge. The human sets `FACTORY_FUZZ` to `prs`.
4. **Stage D: auto-merge for low-risk factory fixes.** The human adds the factory's identity to `AUTOMERGE_LOGINS`.

Controls at every stage: caps on PRs, money and time per run; a kill switch checked at the start of every job and again before each write; the same gates as any agent PR; product gaps go to a human.

Exit: the Month 2+ rows of the exit table, checked monthly. If the revert monitor fires, the factory stops and switches off: the monitor turns every switch off and cancels writer runs and queued merges itself (a reversible, safe action), and `software-factory-kill-switch` confirms the stop, finishes it where a step failed, finds the cause and reports.

## Exit criteria

Gates hold as written. Targets are defaults: set your own from the baseline before the phase starts, record them in `docs/factory/baseline.md`, and never change them to pass. A row that depends on a metric marked `unavailable` or `insufficient data` is not met. Month 2+ rows apply once their stage is live and are checked monthly. `software-factory-health-report` reports each row's status every week; deciding that a phase is done stays here.

| Phase | Exit criterion | Kind | Default |
|---|---|---|---|
| Day 1 | `docs/factory/baseline.md` is dated and has every baseline metric, or `unavailable: <reason>` for each one that cannot be measured yet | gate | |
| Day 1 | `check` is one command locally and in CI, and it passes on main | gate | |
| Day 1 | One new check is merged; its PR shows it failing on a real past violation (SHA cited), or on a labeled fixture when there is no such history, and passing on main. It encodes the top correction class or, when no class has repeated yet, an invariant a human chose, recorded as such in the baseline | gate | |
| Day 1 | The instruction file has a rule table, and every row names an enforcer or says "judgment" | gate | |
| Day 1 | The instruction file has the planning section from `software-factory-planning`, with the split and inheritance lines matching the two answers in the setup notes, and its row in the rule table | gate | |
| Week 1 | The top correction classes have checks, each proven like the Day 1 check | target | top 3, or all if fewer |
| Week 1 | The dependency check fails on a deliberate cross-boundary import on a scratch branch, and passes on main | gate | |
| Week 1 | A fresh agent session runs the verification skill end to end from a clean checkout; evidence survives cleanup, no process from the run is alive, and doctor fails on a stale build | gate | |
| Week 1 | The driver's tests run in CI, including restart keeping the profile and cleanup sparing a process it did not start | gate | |
| Month 1 | No repeat corrections on enforced rules | target | 2 consecutive weeks |
| Month 1 | Median human review comments per agent PR, from the same collector, window and comment types as the agent-PR baseline | target | down 50% |
| Month 1 | Share of product-code PRs whose evidence names their head commit | target | 90% |
| Month 1 | Revert rate, from the same exporter, policy and cohorts as the baseline, at or below the baseline | gate | window: 4 weeks (28 days in the policy) |
| Month 1 | The formal or property check fails on a broken variant, passes on main and runs in CI | gate | |
| Month 1 | The shadow report follows every head the merge gate recorded as eligible to its real outcome, including PRs that later lost the label or closed unmerged; none was reverted, changed after a human's review or closed as wrong, and no case is unresolved | gate | length: 2 weeks |
| Month 2+ | The `agent-auto` cohort reverts no more often than `agent-reviewed`, and the overall rate stays at or below the baseline | gate | window: 30 days |
| Month 2+ | Every factory fix PR shows its repro failing before the fix and passing after, and factory PRs revert no more often than other agent PRs | gate | window: 30 days |
| Month 2+ | Published releases fuzzed in a row, none skipped, each with a run report a human read | target | 3 |
| Month 2+ | A kill-switch drill passes with a merge already queued and a writer running: the trip cancels both, nothing merges or writes after the stop, and a human switches it back on | gate | monthly |
| Month 2+ | Verification's share of tokens and the cost per merged PR are tracked | gate | |

## Readiness gates

Each switch has its own gate. Check every item with evidence; any unchecked item means "not ready", and goes in Attention. Numbers are targets, set from the baseline like the exit table's. `software-factory-health-report` reports the status of the next gate every week; asking the human to flip a switch stays here.

**Gate A: low-risk agent auto-merge**

- [ ] Every Day 1, Week 1 and Month 1 exit row holds.
- [ ] The baseline is at least four weeks old.
- [ ] `check`, `verify-smoke`, `evidence` and `merge-gate` are required checks, and `check` is identical locally and in CI.
- [ ] The verification skill ran end to end this week, and smoke uploads artifacts from CI.
- [ ] Ratchets are on, and the baseline guard runs in CI.
- [ ] Guardrail files and every high-risk path are under CODEOWNERS; code-owner review is required; stale approvals are dismissed; force-pushes are blocked.
- [ ] The merge gate reads the high-risk list from the base branch and fails closed, shown on a scratch PR with a broken input.
- [ ] The merge gate holds an agent PR until the evidence reviewer's `ok` verdict names its head commit, and again after a new push, shown on a small PR outside the high-risk list.
- [ ] Exceptions need a reason and an expiry, and expired ones fail CI; a PR that adds one waits for a human approval of its head commit, shown on a scratch PR.
- [ ] The revert monitor runs, and the kill-switch drill passed with a merge already queued and a writer running; re-enabling needs a human.
- [ ] A dispatch behind an off switch runs only for a person in `FACTORY_OPERATORS`, shown for an operator, an agent identity and an unset list.
- [ ] The human approved turning it on, and its scope: the identities in `AUTOMERGE_LOGINS` and the risk class.

**Gate B: release fuzzing in shadow, issues only**

- [ ] Auto-merge has run at least four weeks, and the `agent-auto` cohort reverts no more often than `agent-reviewed` or the baseline, with enough data to say so.
- [ ] Feature-map upkeep runs on a schedule, and its last run was clean or changed with proven fixes.
- [ ] The driver launches a release build from an empty profile in CI, with no human help, built in its own read-only checkout while the runner comes from the default branch.
- [ ] Two workers run side by side from that one build, each under its own run handle, and cleaning up one leaves the other usable.
- [ ] Caps on PRs, money and time per run are set, and the kill switch is checked at the start of every job and again before each write.
- [ ] Someone owns the run reports and reads them.
- [ ] The human approved it.

**Gate C: fix PRs from release fuzzing, merged by humans**

- [ ] Shadow runs on at least two releases, each with a run report a human has read.
- [ ] Findings were confirmed on fresh launches and deduplicated before anything was filed.
- [ ] The factory has its own identity, listed in `AGENT_LOGINS` and not in `AUTOMERGE_LOGINS`.
- [ ] The fix recipe starts from the failing repro, as a test or driver journey that fails before the fix.
- [ ] The human approved it.

**Gate D: auto-merge for low-risk factory fixes**

- [ ] Fix PRs ran for at least two releases, and each showed its repro failing before the fix and passing after.
- [ ] No factory PR head the merge gate recorded as eligible was reverted, changed after a human's review or closed as wrong, and the shadow report has no unresolved factory case.
- [ ] The human approved adding the factory's identity to `AUTOMERGE_LOGINS`.

## Report format

End every session with:

1. **Audit table** with scores and evidence (Step 1), plus the change since the last audit.
2. **What changed:** each PR, its verifiable unit and its proof (command and output, or artifact link).
3. **Metrics:** baseline and current values for revert rate by cohort, review comments per PR, throughput, repeat corrections, and verification's share of tokens. Write `unavailable` or `insufficient data` where that is the truth.
4. **Suite:** which skills are installed, which triggers are wired, which switches are on, and who turned each on.
5. **Blocked:** what stopped, the evidence, and what would unblock it.
6. **Attention:** decisions the human must make (every guardrail approval), risks, and anything you could not verify. Say "not verified" plainly; never imply a check ran when it did not.
