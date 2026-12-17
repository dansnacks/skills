---
name: software-factory-pr-gates
description: Act on the per-PR gates of a software factory. Prepare a PR's verification evidence before pushing, read a failed check, baseline guard, verification smoke, evidence check, formal check or merge gate and fix it at its cause, and review an agent PR by its evidence instead of its diff, returning verdict text for trusted publication on the head commit that the merge gate reads. Run on every agent PR, before each push, whenever a gate fails or holds the PR, when `check` passes on an agent PR, and when asked for an evidence review. Use when opening or updating an agent PR, when a factory CI check is red, when the merge gate says a PR is held, or when an evidence review is due.
---

# Software factory PR gates

Review evidence, not diffs. Every PR passes the same deterministic gates, and agents merge only through the merge gate, which decides for each head commit. The gates run in CI with no agent in them. This skill covers the three moments an agent has to act on them: preparing a PR's evidence, reading a gate that failed or holds the PR, and reviewing a PR by its evidence as the evidence reviewer, whose verdict on the head commit the merge gate reads before it queues anything.

Part of the software factory suite; `software-factory-setup` installs it and the gates it reads. Shared reference: `guide.md` in the `software-factory-setup` folder (`../software-factory-setup/guide.md` when the suite is installed side by side). Sections (i), (j), (k) and (l) apply.

## Trigger and cadence

Cadence: every agent PR, every push.

| What fires it | Mode | How it is wired |
|---|---|---|
| An agent is about to open a PR or push a new head commit to one | `author` | The instruction file's "Before you push" section and the PR template's Evidence section name this skill. Nothing to schedule. |
| A required check fails, or the merge gate holds the PR | `fix-gate` | By default the authoring agent watches its own PR (`gh pr checks <n> --watch`) and runs this skill on a failure. Optional, for a failed `check` only: the `fix-gate` job in `.github/workflows/factory-pr-gates.yml` (guide section o), for agent PRs from branches in this repository, behind `pr-gates` in `FACTORY_JOBS`. A held merge gate always stays with the authoring agent: to a trigger, a hold for a human looks the same as a gate that failed closed. |
| `check` passes on an agent PR, or a human asks for an evidence review | `review` | The `review` job in `.github/workflows/factory-pr-gates.yml` (guide section o): `workflow_run` of `check` with conclusion `success`, for agent PRs from branches in this repository, behind `pr-review` in `FACTORY_JOBS`, using a read-only review worker and separate trusted publisher. Platform routines need the same switch and separation. In a session, a human asks. |

The gates it reads (section k): `check` (format, lint with ratchet, types, tests, dependency graph, exceptions), the baseline guard, `verify-smoke`, `evidence`, `merge-gate`, the formal and property checks, and the performance budget. The merge gate never queues an agent PR without an `ok` verdict on its current head, so `software-factory-setup` wires the reviewer job in Month 1, with the merge gate, and the optional failure trigger later, each as a PR; the human turns each on.

## Guardrails

Read these first. They override everything below. Every skill in the suite carries the same six.

1. **Ask before anything irreversible or outward-facing.** Never do these without the human's explicit approval in this session: deploys or releases; force-push or history rewrites on shared branches; enabling auto-merge, or merging a PR yourself (the merge gate queues agent merges); changing branch protection, rulesets, required checks or CODEOWNERS; turning on scheduled or release-triggered agents; deleting data, including data directories you did not create; messaging users or customers; spending more than the agreed budget; creating tokens or granting permissions. Prepare these as PRs or written proposals. The human flips the switch.
2. **One PR per verifiable unit.** One rule, one boundary, one skill, or one cleanup batch per PR. Each PR carries its own proof. Treat this as a size ceiling, not a reason to split verification into single-check PRs: batch checks by screen or criterion, use a fixed coverage checklist so passing surfaces do not spawn extra variant tickets without a real failure, and prioritize product work over test-only walkthroughs.
3. **Never weaken a check to make it pass.** No lowering severities, widening ignores, raising baselines, skipping or quarantining tests, mocking the thing under test, or shortening a verification journey. Exceptions need an inline reason, an expiry and human approval. If a check is wrong, say so and fix the check in its own PR.
4. **Findings stay findings.** If verification finds a product bug, report it. Do not change the harness or the property to hide it.
5. **Prove, don't assert.** A check counts once you have seen it fail on a real past violation and pass on main; when the repo has no such history, a labeled fixture that reproduces the mistake as it was seen stands in. A skill counts once it has run end to end. Proxies do not count: "it compiles", self-reports, file timestamps, cached output. A number you could not measure is `unavailable`, never zero.
6. **Clean up only what you started.** Show that a process or directory is yours before you stop or delete it, wait for processes to exit before deleting their data, and never wipe or reuse a directory you did not just create. Evidence survives cleanup.

For this skill:

- **Never merge, never queue auto-merge, never approve your own PR.** Never edit the high-risk list, the identity lists, the switch or the gate to make a PR qualify. The gate reads its rules from the base branch anyway.
- **The reviewer is never the builder.** Verify actual authorship and independent model routing from trusted base policy. The read-only reviewer returns text only. Only a separate trusted publisher with an authorized login distinct from the PR author may submit it. In an interactive session without that handoff, return the text to the human.
- **Evidence is never edited.** Never paste an evidence line from another commit or a dirty tree, and never change a SHA by hand. Rerun the journey.
- **Rerunning is not fixing.** Never rerun a failed check until it passes. One rerun to classify a suspected flake is allowed; record the flake and report or fix its cause.
- **Know when to stop.** After three attempts on the same gate, or when only a human can clear it, stop and hand the PR to a human with what you tried and the evidence. A run the optional trigger started cannot remember earlier runs, so the workflow keeps the count: before starting you, a script step counts its comments marked `pr-gates attempt <n>` on the PR, posts the next one, and starts no fourth attempt. Where the repo caps review rounds and closes a PR that runs out of them, the closed-PR count follows the work across splits, not the issue number (`software-factory-planning`).
- **When nobody is there to ask** (the reviewer job or the optional trigger started this run): "ask" means do not act; put the decision in Attention. Check the switch first, and again before each push or review, reading the live value (`gh variable get FACTORY_JOBS`): if your entry (`pr-review` or `pr-gates`) is gone or the value cannot be read, stop where you are and report. Stay within the run's caps.

## Skills and fallbacks

Skill names in backticks that start with `software-factory-` are this suite's. Other skill names in backticks come from pstack (if installed): invoke one when it is in your skill list, otherwise use the fallback.

| Job | pstack (if installed) | Fallback |
|---|---|---|
| Remove justification comments from a diff | `no-comments` | List comments the diff adds. For each, fix the root cause or encode the constraint as a type, test or lint rule, then delete it |
| Risky diffs | `blast-radius` | Name the one fact the change's safety depends on. Prove it by running code. Report the proof level: 1 said so, 2 file:line, 3 bad case shown impossible, 4 ran it, 5 reproduced in the running app |
| State machines for review | `statechart` | Mermaid `stateDiagram-v2` in user words. Replay any counterexample against the real code as a test |
| A formal model out of step with the code | `maintain-formal-verification-skill` | Compare the model with the code it describes, bring it back in step in its own commit, and show the property still fails on its broken variant |
| Contested design | `interrogate` | Ask two or three models from different vendors to attack it |
| Compare approaches on a big change | `arena` | Build N candidates in separate worktrees and pick a base on evidence |
| Long or unattended runs | `show-me-your-work` | Append-only TSV decision log: ts, phase, decision, why, evidence, result. End the report with an "Attention" section |
| Verify the real thing | `principle-prove-it-works` | Check the real output directly: the running app, the file on disk, the stored record |

## Mode `author`: prepare the PR

Repeat planning preflight before opening the PR (setup guide, section j). Stop if the approved scope, budget, available model pair, authenticated identities or merge path cannot be verified.

1. **Pass `check`.** Run the one `check` command until it passes; CI runs the same command. When a rule fires, its message names the fix: fix the cause instead of patching around it.
2. **Clean the diff.** Run `no-comments`, or the fallback. A comment that explains a workaround means the workaround should not exist.
3. **Commit, then verify like a user.** Use the project's verification skill (for example `.agents/skills/verify-<app>/`): launch, doctor, then drive the real user path for each claim the PR makes. Capture the action and the resulting state, record a video for multi-step flows if the driver supports it, and check side effects where they land. Mock only at production boundaries. Record what any dry run skipped. Cleanup prints the evidence line, `verified <sha> clean artifacts/verify/<run-id>`. Only a clean tree at the same commit counts.
4. **Risky diff?** A path on the high-risk list, persisted data, auth, payments, permissions, migrations, or concurrency. Run `blast-radius`, or the fallback. Look where grep stops: library source, timing, wire formats, flags. Hand back what the change does, the safety fact with its proof level, risks with file:line, cleared items and the cheapest pre-merge test. A risky change merges only with its safety fact at level 4 or 5.
5. **State machine, protocol or modeled code changed?** Attach a state chart in user words and the model-check result. If the diff changes code a formal model covers (its coverage record lists the paths), bring the model in step in this PR, in its own commit: `maintain-formal-verification-skill`, or the fallback. Show each property still fails on its broken variant and passes on the new code. If the sync does not fit this PR, flag it under Risk; never leave a model silently out of step.
6. **Second opinion.** Send the same review prompt, the diff and the evidence to another vendor's model; the builder is never its own reviewer. Settle each point it raises by running something, or record why not. Use `interrogate` for a contested design and `arena` for a big change.
7. **Re-verify if anything changed.** If steps 2 to 6 changed the code, rerun step 3 so the evidence line names the head commit.
8. **Open or update the PR.** One verifiable unit. Fill in Goal, Change, Evidence and Risk (the template is in section i). Evidence carries the line for the current head commit and a link to the uploaded artifacts; before and after screenshots, or a video for multi-step flows; a state chart or model-check result if a state machine or protocol changed; the blast-radius result if risky.
9. **Every push moves the head commit.** The evidence check reruns on each push and on each body edit, so refresh the evidence line after every push.
10. **Leave the review and the merge to others.** The evidence reviewer reads the PR once `check` passes, and the merge gate decides. Every push needs a new verdict, so the gate holds the PR again until the reviewer has read the new head. If a human corrects the PR, address the correction; `software-factory-corrections` turns it into a check after the review.

Spend most tokens on verification, and give each role its model (section j): the verifier can be a cheaper worker model, because it runs a tested driver instead of improvising scripts; code, prose and judgment go to the strongest model; the reviewer comes from another vendor. You own every subagent's work: review its diff and write your own summary.

## Mode `fix-gate`: read the gate, fix the cause

Read the failing job's log from the first error. The message names the fix. If the same check is red on main too, the failure is not this PR's to fix: report it.

| Gate and what it says | What to do | Never |
|---|---|---|
| `check`: a lint, type, test, format or dependency-graph error | Fix the cause the message names; rerun `check` locally | Disable the rule, widen an ignore, add an exception to get green |
| Ratchet: "New violations. Fix them; never raise the baseline." | Fix the new violations in the files and rules it lists | Raise the baseline |
| Ratchet: "file/rule pairs improved. Run with --update and commit the lower baseline." | Run the ratchet with `--update` (for example `bash scripts/lint.sh --update`) and commit the lower baseline | |
| Exceptions: "Exception without an expiry" or "Expired exception" | Fix the cause and delete the exception. A new or extended exception needs a reason, an expiry and a human's approval of the head commit | Extend the date yourself |
| Baseline guard: "Baselines only shrink." | Fix the violations that raised the count | Move the change into a guardrail-only PR to raise counts; that path is for new rules and stricter settings, with code-owner review |
| `verify-smoke` | Download the `verify-<sha>` artifacts and read `commands.jsonl` from the first error. Stale build or dead app: follow doctor's message. Product bug: findings stay findings; fix it here if this PR caused it, otherwise file it. Harness gap: fix the driver, with a test, in its own PR | Shorten the journey, mock the thing under test |
| `evidence`: "need the evidence line for <sha> on a clean tree" | Commit everything, rerun the journey with the verification skill, paste the new line under Evidence | Paste an old line, edit the SHA |
| `merge-gate`: "Held for a human approval of <sha>: <reasons>" | Per reason: high-risk paths, request a code owner's review and give them the evidence and the blast-radius result; over the size limit, split into verifiable units; adds exceptions, remove them by fixing the cause, or leave the approval of the head commit to a human; draft, mark it ready when it is; "no evidence review of <sha>", nothing to fix, the reviewer runs once `check` passes on that commit (if `check` is green and no verdict comes, hand the PR to a human); "the evidence review asks for a human", read its reasons, fix what an agent can (missing evidence, a point you can settle by running something) and push, which starts a new review, otherwise a human reviews; author not in `AUTOMERGE_LOGINS` or auto-merge off, nothing to fix, a human reviews | Merge it yourself, queue auto-merge, move code to dodge the high-risk list, post a verdict on your own PR |
| `merge-gate`: "stopped before a decision, so the check fails closed" | The gate could not decide: an unreadable list, a failed API call, a malformed variable. Report it to the human with the log | Edit the gate, its list or its variables in this PR |
| Formal or property check | Replay the counterexample against the real code as a test. A real bug stays a finding: fix it here if this PR caused it, otherwise file it. If the model no longer matches legitimately changed code, sync the model in its own commit and show the property still fails on its broken variant | Weaken the property |
| Performance budget | Profile the path users feel and fix the regression | Raise the budget |

## Mode `review`: review by evidence

In CI this mode is the evidence reviewer: the `review` job starts it with the PR number and the head commit whose `check` passed. In a session, a human asked for it.

First, check the head. Read the PR's current head commit (`gh pr view <n> --json headRefOid`). If it is not the commit this run was started for, stop without a verdict: the push that moved it starts a new review.

1. **Read the Evidence section first.** The evidence line must name the current head commit and `clean`. Open the artifacts: screenshots or video, `commands.jsonl`, `manifest.json`. Compare them with CI's own smoke artifacts for the same commit (`verify-<sha>`): the smoke job tests the head commit itself, so the `manifest.json` inside must name the same commit as the artifact's name and the evidence line, and say the tree was clean. If the three disagree, the verdict is `human`. The evidence check binds evidence to a commit; it cannot prove the journey ran as described, which is why you open the artifacts.
2. **Check the journey.** The PR's Risk section is filled in with the safety fact and what could break; a blank or "none" Risk section on a risky diff is `human`. The end-to-end run covers every screen, route or job the diff changes; a changed path the run never reaches is `human` until it is covered. The real user path; the action and the resulting state captured; side effects checked where they land; mocks only at production boundaries; dry-run skips recorded.
3. **Read the chart before the code.** For a state machine or protocol, review the state chart in user words and the model-check result next to the videos and screenshots.
4. **Hold risky changes to level 4 or 5.** No safety fact at level 4 or 5, no merge.
5. **Decide whether a human must read the diff.** Use these defaults unless a current, owner-authorized base-policy exception explicitly covers the trigger (setup guide, section j). A path suspension alone is not a review exception. The sample gate still holds high-risk paths until it independently implements any applicable path exception under section j. Require a human when the path is on the high-risk list (auth, payments, permissions, migrations, persistence formats, the guardrail files themselves); when the evidence for the safety fact is below level 4; when the PR introduces a new pattern, since agents will copy it and the first instance deserves the most care; or when a reviewer model raised a point that nobody settled by running something.
6. **Judge bot review comments on their merits.** Diverse review panels run one reviewer each on three vendors' models.
7. **Return the verdict text** in the trusted gate's format. The sample uses `evidence-review: ok` when no human needs to read the diff, or `evidence-review: human` with reasons. Include what was verified and how, what was not and unsettled points. End with an Attention section. Do not write files or submit the review.

Your review is not a human correction and does not count as one, unless the human has decided that the review agent's blockers count (see "Guardrails" in `software-factory-corrections`); then each blocker in a `human` verdict is a correction and your observations are not, so keep the two apart. Corrections a human makes after reading it reach `software-factory-corrections` either way.

## Publisher handoff (outside review mode)

The trusted publisher rechecks policy, reviewer provenance, author, authenticated login and head. Discard stale results. Check for a prior submission before writing; resolve uncertain outcomes by readback, never blind retry. Pass the unmodified text on stdin:

```bash
gh api "repos/{owner}/{repo}/pulls/<n>/reviews" -f commit_id="$HEAD_SHA" -f event=COMMENT -F body=@-
```

Verify the returned login, body and commit. Never approve or request changes. The sample gate reads the first line from a login in `REVIEWER_LOGINS` other than the author on exactly the head commit.

The orchestrator reconciles review rounds and required corrections before further dispatch.

## Report

End each run with: the PR and its head commit; each gate's state; the verdict returned or posted, if any, and the commit it names; what you changed and the proof (command and output, or artifact link); what you could not fix and why; and an Attention section with every decision only a human can make. Say "not verified" plainly; never imply a check ran when it did not.
