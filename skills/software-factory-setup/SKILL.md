---
name: software-factory-setup
description: Audit a repository and set it up so coding agents can do most of the work with high trust. Covers structural constraints, lint rules whose errors name the fix, ratchets, a short rule table, a runtime verification skill, review by verification artifacts, gated agent auto-merge, and an outer loop only once the foundations hold. Use when asked to make a repo agent-ready, set up a software factory, reduce agent slop, turn repeated review corrections into checks, enable agent auto-merge, build a verification skill, or audit a codebase for autonomous agent work.
---

# Software factory setup

Source: the principles come from poteto's talk "All Code Is Slop (Except Mine)" (AI Engineer, 2026), and the named skills come from poteto's pstack. The phases, tool choices, thresholds and gates in this file are additions; they are not claims made by the talk or by pstack. The companion guide (`guide.md`) has the configs, scripts, reasoning and citations. This file is the procedure.

The idea in five lines:

1. Trust comes from the agent's environment, not from prompts.
2. Spend effort in this order: the codebase (one supported way, boundaries), then lint, types and tests, then runtime and formal verification, then a little prose for judgment.
3. Agents copy whatever looks established, so remove what you do not want copied.
4. Every correction becomes a deterministic check whose error names the fix. When nothing is left to review, agents can merge most of their own PRs.
5. Automate the outer loop only after the inner loop stops producing slop.

## Guardrails

Read these first. They override everything below.

1. **Ask before anything irreversible or outward-facing.** Never do these without the human's explicit approval in this session: deploys or releases; force-push or history rewrites on shared branches; enabling auto-merge; changing branch protection, rulesets, required checks or CODEOWNERS; turning on scheduled or release-triggered agents; deleting data, including data directories you did not create; messaging users or customers; spending beyond the agreed budget; creating tokens or granting permissions. Prepare these as PRs or written proposals. The human flips the switch.
2. **One PR per verifiable unit.** One rule, one boundary, one skill, or one cleanup batch per PR. Each PR carries its own proof.
3. **Never weaken a check to make it pass.** No lowering severities, widening ignores, raising baselines, skipping or quarantining tests, mocking the thing under test, or shortening a verification journey. Exceptions need an inline reason, an expiry and human approval. If a check is wrong, say so and fix the check in its own PR.
4. **Findings stay findings.** If verification finds a product bug, report it. Do not change the harness or the property to hide it.
5. **Prove, don't assert.** A check counts once you have seen it fail on a real past violation and pass on main. A skill counts once it has run end to end. Proxies do not count: "it compiles", self-reports, file timestamps, cached output.
6. **Clean up only what you started.** Evidence survives cleanup.

## pstack skills and fallbacks

If pstack is installed, its skills appear in your skill list. Invoke them by name. If not, use the fallback.

| Job | pstack skill | Fallback |
|---|---|---|
| Find repeated mistakes and encode them | `correct` | Phase 1 steps 2 to 4 below |
| Prune agent-facing prose | `no-prose` | Classify each line: restates code (delete), enforceable (write the check, prove it, delete the line), judgment (keep, or move to a scoped rule or skill) |
| Remove justification comments from a diff | `no-comments` | List comments the diff adds. For each, fix the root cause or encode the constraint as a type, test or lint rule, then delete it |
| Learn from a session | `reflect` | List corrections, quirks and skipped checks. Route enforceable items to a check backlog and the rest to skill edits. Ask before editing skills |
| Build the runtime verification skill | `create-verification-skill` | "Verification skill fallback" below |
| Keep it current | `maintain-verification-skill` | Per feature file: compare with source, do a live pass, sort drift into doc drift, harness gap or product gap; one PR of proven fixes |
| First formal or property target | `create-formal-verification-skill`, `maintain-formal-verification-skill` | Pick a promise where a break harms users and tests rarely reach the breaking case. Model checker for orderings, proof assistant for all-sizes properties, property-based tests otherwise. Show the property failing on a broken variant |
| State machines for review | `statechart` | Mermaid `stateDiagram-v2` in user words. Replay any counterexample against the real code as a test |
| Risky diffs | `blast-radius` | Name the one fact the change's safety depends on. Prove it by running code. Report the proof level: 1 said so, 2 file:line, 3 bad case shown impossible, 4 ran it, 5 reproduced in the running app |
| Long or unattended runs | `show-me-your-work` | Append-only TSV decision log: ts, phase, decision, why, evidence, result. End the report with an "Attention" section |
| Vague task | `sharpen` | Rewrite as goal, smallest change, acceptance check |
| Design before code | `architect` | Write types, signatures and module layout first |
| Compare approaches | `arena` | Build N candidates in separate worktrees and pick a base on evidence |
| Fan-out work | `swarm` | One recipe, one verification contract, N workers, one report |
| Contested design | `interrogate` | Ask two or three models from different vendors to attack it |
| Principles | `principle-encode-lessons-in-structure`, `principle-prove-it-works`, `principle-build-the-lever` | If the fix is structural, use only the structural fix. Verify the real thing directly. When work is not trivial, build the tool (codemod, script, rerunnable check) instead of doing it by hand |

## Step 0: Restate and scope

1. Restate the goal and the smallest useful change in two sentences.
2. Find out: the stacks and package managers, how CI runs, the git host, the agent tools in use, the budget, and which phases the human wants now.
3. Say which guardrail actions you expect to need and when you will ask.

## Step 1: Audit

Collect evidence before scoring. Run, adapting paths to the repo:

```bash
git log origin/main --first-parent --since="90 days ago" --format='%h %s' > /tmp/merged.txt
wc -l < /tmp/merged.txt
grep -cE '^[0-9a-f]+ Revert ' /tmp/merged.txt
git ls-files | grep -iE '(^|/)(agents|claude)\.md$|^\.cursor/rules/|copilot-instructions\.md$'
git grep -cIE 'eslint-disable|@ts-ignore|@ts-expect-error|as any|type: ignore|noqa|nolint'
git grep -nIiE 'workaround|hack|for now|temporar|TODO|FIXME' | head -50
git ls-files | grep -E '\.dependency-cruiser|\.importlinter|\.golangci\.ya?ml|eslint\.config|pyproject\.toml|\.tla$|\.lean$'
```

Also read: the CI workflow files (compare their commands with local scripts), the lint configs (look for bans and their messages), the test layout, any e2e or app-driving harness, and any skills directory. If `gh` is authenticated, pull human review comments for the last 30 days (`gh api "repos/{owner}/{repo}/pulls/comments?since=..."`) and group them into mistake classes.

Score each dimension:

- **0**: absent.
- **1**: exists only as prose or convention.
- **2**: enforced but leaky: not in CI, no fix-naming message, never proven on a real violation, or local and CI commands differ.
- **3**: enforced in CI, proven on a real violation, and listed in the rule table.

| ID | Dimension | What 3 looks like |
|---|---|---|
| A1 | One check command | `check` runs format, lint, types, tests and the dependency graph; CI runs the same command |
| A2 | One supported way | each common concern has one way; legacy ways deleted or fenced |
| A3 | Boundaries | directory names encode where code runs; a dependency-graph check enforces them |
| A4 | Risky APIs | nuanced or risky APIs allowed only inside one wrapper directory; messages name the replacement |
| A5 | Ratchets | legacy violations baselined per file and rule; baselines only shrink; a guard runs in CI |
| A6 | Comments | comment policy enforced; no workaround justifications in code |
| A7 | Types | strict mode; domain states as tagged unions; parsing at boundaries |
| A8 | Tests | behavior tests through public surfaces; mocks only at production boundaries |
| A9 | Agent instructions | short file; a rule table pairing each rule with its enforcer; prose only for judgment |
| A10 | Runtime verification | a skill with Launch, Doctor, Drive, Evidence, Cleanup, Helpers, proven end to end |
| A11 | Feature map and driver | features in user words; a reusable CLI driver with its own tests |
| A12 | Formal or property checks | at least one high-value property, shown failing on a broken variant, in CI |
| A13 | Correction loop | corrections logged; classes turned into checks; zero repeat corrections on enforced rules |
| A14 | Review by evidence | PR template with an Evidence section; CI requires it; risky diffs get a blast-radius check |
| A15 | Guardrail ownership | CODEOWNERS and branch protection cover lint config, baselines, CI and instruction files |
| A16 | Metrics | revert rate, review comments per PR, throughput and key performance numbers recorded and tracked |
| A17 | Auto-merge readiness | every item in "Readiness gates: auto-merge" below holds |
| A18 | Outer-loop readiness | every item in "Readiness gates: outer loop" below holds |

Write the result as a table with columns `ID | Dimension | Score | Evidence | Gap | Next PR`. Evidence is a `path:line`, a command with its output, or "not found" with the search you ran. Never score from memory.

## Step 2: Plan

1. Start at the lowest phase whose exit criteria are not met. Do not skip phases.
2. List the PRs for that phase, one verifiable unit each, in order.
3. Mark every step that needs a guardrail approval.
4. Show the plan to the human before starting work that needs approval.

## Phase 1: Day 1

Steps:

1. **Baseline.** Write `docs/factory/baseline.md`, dated: revert rate over 30 and 90 days, merged PRs per week, median human review comments per merged PR, top five correction classes with counts.
2. **Corrections ledger.** Run `correct`, or the fallback: mine reverts, follow-up fixes, review comments, instruction-file lines and workaround comments. A class counts once it has happened twice. Save it as `docs/factory/corrections.tsv` with columns `date, class, examples, status, enforcer`.
3. **One command.** Add a `check` script (or Makefile target) and make CI call exactly that command.
4. **First check.** Take the top class and fix it at the highest level that works: architecture, then types, then a lint or CI check whose message names the replacement, then a behavior test, and prose last. If the pattern already exists in the codebase, ratchet it: fail only on new occurrences.
5. **Trim the instruction file.** Run `no-prose`, or the fallback. Add a rule table: `Rule | Enforced by | Fix named in the message`.
6. **Guardrail ownership.** Draft CODEOWNERS entries for lint config, baselines, CI, scripts, the instruction file and the verification skill. This changes review requirements, so the human approves and merges it.

Prove it:

- Run the new check on the old version of a file that had a real past violation. For ESLint: `git show <sha>:<path> | npx eslint --stdin --stdin-filename <path>`. For ruff: `git show <sha>:<path> | ruff check --stdin-filename <path> -`. It must fail with the new message. Paste the command and output into the PR.
- `check` passes on main, and the CI log shows the same command.

Stop when the baseline file exists, one check is merged with its proof, and the instruction file has a rule table. If CI cannot run the same command as local runs, stop and report what blocks it.

## Phase 2: Week 1

Steps:

1. **Boundaries.** Encode the most important split in directory names and enforce it with a dependency-graph tool: dependency-cruiser for TypeScript, import-linter for Python, depguard and `internal/` for Go. Use `architect` if the module layout needs to change first. Baseline existing violations.
2. **More classes.** Encode the next two to four correction classes, one PR each, each with a fix-naming message and a ratchet if needed. Use `principle-build-the-lever` for cleanups: fix one instance by hand, then write the codemod or script and rerun it on that instance.
3. **Comments.** Add the comment rule with a ratchet. Run `no-comments` on every agent diff before review.
4. **Dead patterns.** Delete dead code (knip, vulture, deadcode). Finish or revert half-done migrations. Fence legacy modules that cannot go yet.
5. **Verification skill.** Run `create-verification-skill`, or the fallback below. Cover the top three to five features.
6. **Evidence in PRs.** Add a PR template with an Evidence section and a CI check that requires it when product code changes.

Prove it:

- A fresh agent session runs the verification skill end to end from a clean checkout: launch, doctor, one journey per mapped feature, evidence, cleanup.
- After cleanup, the evidence files still exist and no process the run started is alive. Check with `ls` on the artifacts directory and `pgrep` for the app.
- Doctor fails when pointed at a stale build.
- The dependency check fails on a deliberate cross-boundary import on a scratch branch. Discard that change afterwards.
- Each new check has its real-violation proof in its PR.

Stop when all of the above hold, or report what blocks them.

### Verification skill fallback

Create a project-local skill, for example `<skills dir>/verify-<app>/`:

1. Interview the repo. Surface: what the user touches. Run: the exact start command, and what "usable" means. Drive: how a program acts on it, and which handles are stable. Observe: where results land. Isolate: temp data dir, port, account.
2. Write `SKILL.md` with six sections. **Launch:** exact command, readiness means usable, starts from an empty data dir, names its teardown. **Doctor:** one read-only "is this instance worth driving?" check, including whether the running build matches HEAD. **Drive:** real selectors or commands with stable handles. **Evidence:** the real user path; capture the action and the resulting state; check side effects where they land; mock only at production boundaries; record what any dry run skipped. **Cleanup:** stop only what Launch started; evidence survives. **Helpers:** executable scripts, with their invocations shown.
3. Seed `features/README.md` (feature, what users call it, file) and one file per top feature, with the headings "Sub-features", "How to get to it (user POV)", "Driving it with <harness>" and "Gotchas".
4. Put repeated actions in a small CLI driver: one command per user-level step, one line of JSON output, errors that name the next command to run. Give the driver its own tests.
5. Run it end to end once. A skill that was never executed is a draft.

Never weaken a journey to make it pass.

## Phase 3: Month 1

Steps:

1. **Correction habit.** Turn each new correction into a check within one working day. Run a weekly `correct` sweep over review comments and reverts. Run `reflect` after long sessions.
2. **Review by evidence.** Reviewers read the Evidence section first. Run `blast-radius` on risky diffs. This skill's own policy, not pstack's: a risky change merges only with its safety fact at proof level 4 or 5. Get second opinions from another vendor's model: the same prompt, a different model. Use `interrogate` for contested designs and `arena` for big changes.
3. **Verification in CI.** Add a smoke run (launch, doctor, one journey per top feature, cleanup) that uploads artifacts. Schedule `maintain-verification-skill` weekly.
4. **First formal or property target.** Run `create-formal-verification-skill`, or the fallback in the table. Use `statechart` to give reviewers a chart in user words.
5. **Revert monitor and kill switch.** Add a script that computes the revert rate and a scheduled job that turns auto-merge off when the rate exceeds a threshold set from the baseline. Open these as PRs. Whether to merge and enable them is the human's call.
6. **Auto-merge in shadow.** For at least two weeks, record which agent PRs would have auto-merged under these criteria: author is an agent identity, all required checks green, no high-risk paths (list read from the base branch), no guardrail files, no new exceptions, a diff under the size limit. Compare with what humans did.

Prove it:

- The formal or property check fails on a broken variant and passes on main.
- The shadow report lists each would-be auto-merge and its real outcome.
- Zero repeat corrections on enforced rules for two consecutive weeks.
- Median human review comments per agent PR are down from the baseline. Report the number.

Stop when these hold. Present the shadow data and ask the human whether to enable auto-merge, and for which risk class. Do not enable it yourself.

## Phase 4: The factory

Start only when both readiness gates below hold and the human has approved.

Steps:

1. **Scheduled upkeep.** Feature-map maintenance, correction mining and ratchet burn-down, one PR per verifiable unit. Use `swarm` for fan-out with one recipe and one verification contract. Use `show-me-your-work` for the decision log.
2. **Release fuzzing, in three stages.** Each stage needs approval. First, shadow: drive the release build like a user, confirm each finding on fresh launches, deduplicate, and file issues only. Second, fix PRs without auto-merge, each starting from a failing repro. Third, auto-merge for low-risk fixes.
3. **Controls.** Caps on PRs, money and time per run. A kill switch checked at the start of every job. The same gates as any agent PR. Product gaps go to a human.

Prove it:

- Shadow runs on at least two releases, each with a run report a human has read.
- Every fix PR shows its repro failing before the fix and passing after.
- A kill-switch drill: switch off, confirm nothing auto-merges, and leave switching back on to a human.

Stop when the factory's PRs revert no more often than other PRs over 30 days. Stop and switch the factory off (the kill switch is a reversible, safe action) if the revert monitor fires. Then report.

## Readiness gates

Check each item with evidence. Any unchecked item means "not ready"; report it in Attention.

Auto-merge:

- [ ] The baseline is at least four weeks old, and the current revert rate is at or below it.
- [ ] `check` is identical locally and in CI, and it is a required check.
- [ ] Every rule table row names an enforcer or is marked "judgment"; no repeat corrections on enforced rules in two weeks.
- [ ] Ratchets are on, and a CI guard fails if any baseline count grows.
- [ ] Guardrail files are under CODEOWNERS, code-owner review is required, and force-pushes are blocked.
- [ ] Exceptions need a reason, an expiry and human approval; expired ones fail CI.
- [ ] The verification skill ran end to end this week; smoke runs in CI and uploads artifacts; the evidence check is required.
- [ ] The high-risk path list exists and is read from the base branch.
- [ ] A revert monitor runs, the kill switch was tested, and re-enabling needs a human.
- [ ] Shadow mode ran at least two weeks with no would-be auto-merge later reverted.
- [ ] The human explicitly approved turning it on, and its scope.

Outer loop:

- [ ] Auto-merge has run at least four weeks with the revert rate at or below the baseline.
- [ ] Feature-map upkeep runs on a schedule, and its last run was clean or changed with proven fixes.
- [ ] The driver launches a release build from an empty data dir in CI with no human help.
- [ ] Findings are confirmed on fresh launches and deduplicated before filing.
- [ ] Caps on PRs, money and time per run are set; the kill switch is checked at the start of every job.
- [ ] Shadow runs on at least two releases were reviewed by a human, and someone owns the run reports.
- [ ] The human explicitly approved turning it on.

## Report format

End every session with:

1. **Audit table** with scores and evidence (Step 1), plus the change since the last audit.
2. **What changed:** each PR, its verifiable unit and its proof (command and output, or artifact link).
3. **Metrics:** baseline and current values for revert rate, review comments per PR, throughput, repeat corrections.
4. **Blocked:** what stopped, the evidence, and what would unblock it.
5. **Attention:** decisions the human must make (every guardrail approval), risks, and anything you could not verify. Say "not verified" plainly; never imply a check ran when it did not.

