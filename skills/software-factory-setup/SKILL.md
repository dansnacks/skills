---
name: software-factory-setup
description: Audit a repository and set it up so coding agents can do most of the work with high trust. Covers structural constraints, lint rules whose errors name the fix, ratchets, a near-total comment ban, a short rule table, a runtime verification skill with a feature map and CLI driver, formal and property-based checks, review by verification artifacts, gated agent auto-merge, and an outer loop only once the foundations hold. Use when asked to make a repo agent-ready, set up a software factory, reduce agent slop, turn repeated review corrections into checks, enable agent auto-merge, build a verification skill, or audit a codebase for autonomous agent work.
---

# Software factory setup

This file is the procedure. The companion guide (`guide.md`) has the reasoning, configs, scripts and a worked example.

## The method

1. **Trust is the goal.** Trust comes from the agent's environment, not from prompts. Invest in the environment until agents do the right thing by default.
2. **Spend effort as an inverse pyramid.** Most effort goes into the codebase itself: API design, architecture, one supported way per concern, boundaries. Then lint rules, types, compilers and tests. Then runtime and formal verification. Last and smallest, a little prose for judgment.
3. **The codebase is a garden.** Agents copy whatever looks established, including workarounds and dead code. Keep it pristine, and remove what you do not want copied.
4. **Every correction becomes a check.** Make it a deterministic check whose error message names the fix, or remove the problem through API design or architecture. Ratchet existing occurrences: block new ones, then burn down the old. Do this enough and nothing is left to review, so agents merge most of their own PRs.
5. **Ban about 99% of comments.** Comments go stale, people skip them, nothing enforces them, and agents use them to justify workarounds. Keep only machine-read directives.
6. **Review evidence, not diffs.** Reviewers look at verification artifacts: videos, screenshots, state charts, model-check results. Most tokens go to verification.
7. **Foundations before factories.** If the inner loop produces bad code, automating it produces more bad code. Build the outer loop only once the inner loop holds.

## Guardrails

Read these first. They override everything below.

1. **Ask before anything irreversible or outward-facing.** Never do these without the human's explicit approval in this session: deploys or releases; force-push or history rewrites on shared branches; enabling auto-merge, or merging a PR yourself (the merge gate queues agent merges); changing branch protection, rulesets, required checks or CODEOWNERS; turning on scheduled or release-triggered agents; deleting data, including data directories you did not create; messaging users or customers; spending more than the agreed budget; creating tokens or granting permissions. Prepare these as PRs or written proposals. The human flips the switch.
2. **One PR per verifiable unit.** One rule, one boundary, one skill, or one cleanup batch per PR. Each PR carries its own proof.
3. **Never weaken a check to make it pass.** No lowering severities, widening ignores, raising baselines, skipping or quarantining tests, mocking the thing under test, or shortening a verification journey. Exceptions need an inline reason, an expiry and human approval. If a check is wrong, say so and fix the check in its own PR.
4. **Findings stay findings.** If verification finds a product bug, report it. Do not change the harness or the property to hide it.
5. **Prove, don't assert.** A check counts once you have seen it fail on a real past violation and pass on main; when the repo has no such history, a labeled fixture that reproduces the mistake as it was seen stands in. A skill counts once it has run end to end. Proxies do not count: "it compiles", self-reports, file timestamps, cached output. A number you could not measure is `unavailable`, never zero.
6. **Clean up only what you started.** Show that a process or directory is yours before you stop or delete it, wait for processes to exit before deleting their data, and never wipe or reuse a directory you did not just create. Evidence survives cleanup.

## Skills and fallbacks

Skill names in backticks come from pstack (if installed). When a skill is in your skill list, invoke it by name. Otherwise use the fallback.

| Job | pstack (if installed) | Fallback |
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

Collect evidence before scoring. Run, adapting paths to the repo (on macOS, `date -u -v-90d +%F`):

```bash
since=$(date -u -d '90 days ago' +%F)
gh pr list --state merged --search "merged:>=$since" --limit 1000 \
  --json number,title,body,author,mergedAt,mergedBy,mergeCommit,labels > /tmp/merged-prs.json
jq length /tmp/merged-prs.json
git ls-files | grep -iE '(^|/)(agents|claude)\.md$|^\.[^/]+/rules/|copilot-instructions\.md$'
git grep -cIE 'eslint-disable|@ts-ignore|@ts-expect-error|as any|type: ignore|noqa|nolint'
git grep -nIiE 'workaround|hack|for now|temporar|TODO|FIXME' | head -50
git ls-files | grep -E '\.dependency-cruiser|\.importlinter|\.golangci\.ya?ml|eslint\.config|pyproject\.toml|\.tla$|\.lean$'
```

The merged-PR records are the one source for throughput, revert rates, the revert monitor and the shadow report. On another host, export the same fields from its API; with no API access or no history, mark those metrics `unavailable`. Also read: the CI workflow files (compare their commands with local scripts), the lint configs (look for bans and their messages), the test layout, any e2e or app-driving harness, and any skills directory. If `gh` is authenticated, pull human review comments for the last 30 days (`gh api "repos/{owner}/{repo}/pulls/comments?since=..."`) and group them into mistake classes.

Score each dimension:

- **0**: absent.
- **1**: exists only as prose or convention.
- **2**: enforced but leaky: not in CI, no fix-naming message, never shown failing, or local and CI commands differ.
- **3**: enforced in CI, shown failing on a real past violation (or a labeled fixture when there is no history), and listed in the rule table.

| ID | Dimension | What 3 looks like |
|---|---|---|
| A1 | One check command | `check` runs format, lint, types, tests and the dependency graph; CI runs the same command |
| A2 | One supported way | each common concern has one way; legacy ways deleted or fenced |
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
4. Show the plan to the human before starting work that needs approval.

## Phase 1: Day 1

Steps:

1. **Baseline.** Add `scripts/revert-rate.mjs` (guide, section k) and write `docs/factory/baseline.md`, dated: merged PRs per week and the revert rate over 30 and 90 days, by cohort, from the merged-PR records; median human review comments per merged PR, agent PRs and human PRs separately; up to five correction classes with counts. Write `unavailable: <reason>` for anything you cannot measure yet. Record the targets you chose for the exit table.
2. **Corrections ledger.** Run `correct`, or the fallback: mine reverts, follow-up fixes, review comments, instruction-file lines and workaround comments. A class counts once it has happened twice; a young repo may have few or none yet. Save it as `docs/factory/corrections.tsv` with columns `date, class, examples, status, enforcer`.
3. **One command.** Add a `check` script (or Makefile target) and make CI call exactly that command.
4. **First check.** Take the top class and fix it at the highest level that works: architecture, then types, then a lint or CI check whose message names the replacement, then a behavior test, and prose last. If the pattern already exists in the codebase, ratchet it: fail only on new occurrences. A baseline lands in a guardrail-only PR (config, rules, baselines, scripts, CI), so its counts are the base revision's; the baseline guard keeps every other PR shrink-only.
5. **Trim the instruction file.** Run `no-prose`, or the fallback. Add a rule table: `Rule | Enforced by | Fix named in the message`.
6. **Guardrail ownership.** Draft CODEOWNERS entries for the guardrail files (lint config, baselines, CI, scripts, the instruction file, the verification skill) and every high-risk product path. This changes review requirements, so the human approves and merges it.

How to prove:

- Run the new check on the old version of a file that had a real past violation. For ESLint: `git show <sha>:<path> | npx eslint --stdin --stdin-filename <path>`. For ruff: `git show <sha>:<path> | ruff check --stdin-filename <path> -`. It must fail with the new message. Paste the command and output into the PR.
- With no such history (a new repo, or a mistake caught before it landed), pipe a minimal reproduction of the mistake, as it was seen, through the same command, or add it as an invalid case in the rule's tests. Label the proof `fixture`.
- `check` passes on main, and the CI log shows the same command.

Exit: the Day 1 rows of the exit table. If CI cannot run the same command as local runs, stop and report what blocks it.

## Phase 2: Week 1

Steps:

1. **Boundaries.** Encode the most important split in directory names and enforce it with a dependency-graph tool: dependency-cruiser for TypeScript, import-linter for Python, depguard and `internal/` for Go. Use `architect` if the module layout needs to change first. Baseline existing violations.
2. **More classes.** Encode the next two to four correction classes, one PR each, each with a fix-naming message and a ratchet if needed. Use `principle-build-the-lever` for cleanups: fix one instance by hand, then write the codemod or script and rerun it on that instance.
3. **Comments.** Add the comment rule with a ratchet. Run `no-comments` on every agent diff before review.
4. **Dead patterns.** Delete dead code (knip, vulture, deadcode). Finish or revert half-done migrations. Fence legacy modules that cannot go yet.
5. **Verification skill.** Run `create-verification-skill`, or the fallback below. Cover the top three to five features.
6. **Evidence in PRs.** Add a PR template with an Evidence section and a CI check that, when product code changes, requires the evidence line for the current head commit on a clean tree (`verified <sha> clean ...`, printed by the driver's cleanup). A failed lookup fails the check.

How to prove:

- After a verification run, `ls` the artifacts directory and run `pgrep -f` with the run's profile path: the evidence exists and nothing from the run is alive.
- Point doctor at a stale build; it must fail.
- Add a cross-boundary import on a scratch branch; the dependency check must fail. Discard that change afterwards.

Exit: the Week 1 rows of the exit table.

### Verification skill fallback

Create a project-local skill at `.agents/skills/verify-<app>/`. Adapt the path to your agent tool's skills directory.

1. Interview the repo. Surface: what the user touches. Run: the exact start command, and what "usable" means. Drive: how a program acts on it, and which handles are stable. Observe: where results land. Isolate: a new temp directory and a free port per run, a throwaway account.
2. Write `SKILL.md` with six sections. **Launch:** exact command; each run gets a new directory it refuses to reuse, an empty profile and a free port; readiness means usable; it names its teardown. **Doctor:** one read-only "is this instance worth driving?" check, including whether the running build matches HEAD. **Drive:** real selectors or commands with stable handles. **Evidence:** the real user path; capture the action and the resulting state; check side effects where they land; mock only at production boundaries; record what any dry run skipped; end with a manifest naming the commit verified and whether the tree was clean. **Cleanup:** stop only processes you can show this run started, wait until they have exited, then delete only what launch created; evidence survives. **Helpers:** executable scripts with their invocations shown, including a restart that keeps the profile and a smoke run that cleans up even when a step fails.
3. Seed `features/README.md` (feature, what users call it, file) and one file per top feature, with the headings "Sub-features", "How to get to it (user POV)", "Driving it with <harness>" and "Gotchas".
4. Put repeated actions in a small CLI driver: one command per user-level step, including fixture steps that create the data a journey needs through the UI; one line of JSON output; errors that name the next command to run. Give the driver its own tests.
5. Run it end to end once. A skill that was never executed is a draft.

Never weaken a journey to make it pass.

## Phase 3: Month 1

Steps:

1. **Correction habit.** Turn each new correction into a check within one working day. Run a weekly `correct` sweep over review comments and reverts. Run `reflect` after long sessions.
2. **Review by evidence.** Reviewers read the Evidence section first. Run `blast-radius` on risky diffs. Policy: a risky change merges only with its safety fact at proof level 4 or 5. Get second opinions from another vendor's model: the same prompt, a different model. Use `interrogate` for contested designs and `arena` for big changes.
3. **Verification in CI.** Add a smoke run (launch, doctor, one journey per top feature, cleanup) that uploads artifacts. Schedule `maintain-verification-skill` weekly. Track verification's share of tokens; it should be the largest share.
4. **First formal or property target.** Run `create-formal-verification-skill`, or the fallback in the table. Use `statechart` to give reviewers a chart in user words.
5. **Merge gate, revert monitor and kill switch.** Add the merge gate: a required check that decides for each head commit, reads the high-risk list from the base branch, fails closed, holds any PR that adds a lint or type exception for a human, and labels the agent PRs it would auto-merge. Add the revert monitor over the merged-PR records, and a kill switch that also cancels the merges the gate queued. Open these as PRs. Making the gate required and turning anything on is the human's call.
6. **Auto-merge in shadow.** With auto-merge off, the gate labels what it would merge (`would-auto-merge`). Compare each labeled PR with what really happened: merged as is, changed after human review, or reverted.

How to prove:

- The shadow report lists each labeled PR with its outcome, and its revert numbers come from `scripts/revert-rate.mjs` over the same records as the baseline.
- Break the merge gate's input on a scratch PR (an unreadable list, a malformed variable); it must fail. Add an exception on a scratch PR; it must wait for a human approval.

Exit: the Month 1 rows of the exit table. Then present the shadow data and ask the human whether to turn on auto-merge (gate A), for which identities and which risk class. Do not turn it on yourself.

## Phase 4: Month 2 and later, the factory

Four stages, in order. Each starts only when its gate below holds and the human approves it.

1. **Stage A: low-risk auto-merge.** The human fills `AUTOMERGE_LOGINS` and turns the switch on. Then schedule upkeep (feature-map maintenance, correction mining, ratchet burn-down), one PR per verifiable unit, through the merge gate like any agent PR. Use `swarm` for fan-out with one recipe and one verification contract, and `show-me-your-work` for the decision log.
2. **Stage B: release fuzzing in shadow.** Drive the release build like a user, confirm each finding on fresh launches, deduplicate, and file issues only.
3. **Stage C: fix PRs, merged by humans.** Each fix starts from a failing repro. The factory's own identity is in `AGENT_LOGINS` but not in `AUTOMERGE_LOGINS`, so the gate only labels what it would merge.
4. **Stage D: auto-merge for low-risk factory fixes.** The human adds the factory's identity to `AUTOMERGE_LOGINS`.

Controls at every stage: caps on PRs, money and time per run; a kill switch checked at the start of every job; the same gates as any agent PR; product gaps go to a human.

Exit: the Month 2+ rows of the exit table, checked monthly. If the revert monitor fires, stop and switch the factory off (the kill switch is a reversible, safe action), then report.

## Exit criteria

Gates hold as written. Targets are defaults: set your own from the baseline before the phase starts, record them in `docs/factory/baseline.md`, and never change them to pass. A row that depends on a metric marked `unavailable` or `insufficient data` is not met. Month 2+ rows apply once their stage is live and are checked monthly.

| Phase | Exit criterion | Kind | Default |
|---|---|---|---|
| Day 1 | `docs/factory/baseline.md` is dated and has every baseline metric, or `unavailable: <reason>` for each one that cannot be measured yet | gate | |
| Day 1 | `check` is one command locally and in CI, and it passes on main | gate | |
| Day 1 | One new check is merged; its PR shows it failing on a real past violation (SHA cited), or on a labeled fixture when there is no such history, and passing on main | gate | |
| Day 1 | The instruction file has a rule table, and every row names an enforcer or says "judgment" | gate | |
| Week 1 | The top correction classes have checks, each proven like the Day 1 check | target | top 3, or all if fewer |
| Week 1 | The dependency check fails on a deliberate cross-boundary import on a scratch branch, and passes on main | gate | |
| Week 1 | A fresh agent session runs the verification skill end to end from a clean checkout; evidence survives cleanup, no process from the run is alive, and doctor fails on a stale build | gate | |
| Week 1 | The driver's tests run in CI, including restart keeping the profile and cleanup sparing a process it did not start | gate | |
| Month 1 | No repeat corrections on enforced rules | target | 2 consecutive weeks |
| Month 1 | Median human review comments per agent PR, against the agent-PR baseline | target | down 50% |
| Month 1 | Share of product-code PRs whose evidence names their head commit | target | 90% |
| Month 1 | Revert rate, from the same records and cohorts as the baseline, at or below the baseline | gate | window: 4 weeks |
| Month 1 | The formal or property check fails on a broken variant, passes on main and runs in CI | gate | |
| Month 1 | The shadow report lists every PR the merge gate labeled `would-auto-merge` with its real outcome, and none was reverted or needed a human code change | gate | length: 2 weeks |
| Month 2+ | The `agent-auto` cohort reverts no more often than `agent-reviewed`, and the overall rate stays at or below the baseline | gate | window: 30 days |
| Month 2+ | Every factory fix PR shows its repro failing before the fix and passing after, and factory PRs revert no more often than other agent PRs | gate | window: 30 days |
| Month 2+ | Releases fuzzed in a row, each with a run report a human read | target | 3 |
| Month 2+ | A kill-switch drill passes with a merge already queued: the trip cancels it, nothing merges, and a human switches it back on | gate | monthly |
| Month 2+ | Verification's share of tokens and the cost per merged PR are tracked | gate | |

## Readiness gates

Each switch has its own gate. Check every item with evidence; any unchecked item means "not ready", and goes in Attention. Numbers are targets, set from the baseline like the exit table's.

**Gate A: low-risk agent auto-merge**

- [ ] Every Day 1, Week 1 and Month 1 exit row holds.
- [ ] The baseline is at least four weeks old.
- [ ] `check`, `verify-smoke`, `evidence` and `merge-gate` are required checks, and `check` is identical locally and in CI.
- [ ] The verification skill ran end to end this week, and smoke uploads artifacts from CI.
- [ ] Ratchets are on, and the baseline guard runs in CI.
- [ ] Guardrail files and every high-risk path are under CODEOWNERS; code-owner review is required; stale approvals are dismissed; force-pushes are blocked.
- [ ] The merge gate reads the high-risk list from the base branch and fails closed, shown on a scratch PR with a broken input.
- [ ] Exceptions need a reason and an expiry, and expired ones fail CI; a PR that adds one waits for a human approval of its head commit, shown on a scratch PR.
- [ ] The revert monitor runs, and the kill-switch drill passed with a merge already queued; re-enabling needs a human.
- [ ] The human approved turning it on, and its scope: the identities in `AUTOMERGE_LOGINS` and the risk class.

**Gate B: release fuzzing in shadow, issues only**

- [ ] Auto-merge has run at least four weeks, and the `agent-auto` cohort reverts no more often than `agent-reviewed` or the baseline, with enough data to say so.
- [ ] Feature-map upkeep runs on a schedule, and its last run was clean or changed with proven fixes.
- [ ] The driver launches a release build from an empty profile in CI, with no human help.
- [ ] Caps on PRs, money and time per run are set, and the kill switch is checked at the start of every job.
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
- [ ] No factory PR labeled `would-auto-merge` was reverted or needed a human code change.
- [ ] The human approved adding the factory's identity to `AUTOMERGE_LOGINS`.

## Report format

End every session with:

1. **Audit table** with scores and evidence (Step 1), plus the change since the last audit.
2. **What changed:** each PR, its verifiable unit and its proof (command and output, or artifact link).
3. **Metrics:** baseline and current values for revert rate by cohort, review comments per PR, throughput, repeat corrections, and verification's share of tokens. Write `unavailable` or `insufficient data` where that is the truth.
4. **Blocked:** what stopped, the evidence, and what would unblock it.
5. **Attention:** decisions the human must make (every guardrail approval), risks, and anything you could not verify. Say "not verified" plainly; never imply a check ran when it did not.
