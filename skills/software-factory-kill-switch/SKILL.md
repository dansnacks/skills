---
name: software-factory-kill-switch
description: Confirm and prove the software factory's stop. The revert monitor stops the whole factory by itself (auto-merge, release fuzzing and every writer job off, writer runs and queued merges cancelled); this skill responds when it trips or fails, when another skill finds a revert breach, or when a human asks to pause auto-merge or the factory. It confirms the stop, finishes it where a step failed, finds the cause, and reports. Run on each trip, and monthly for the kill-switch drill with a merge already queued and a writer running (human approval required). Use after a kill-switch trip or revert spike, for the monthly drill, or to pause automation. Never turns automation back on.
---

# Software factory kill switch

Treat the revert rate as a gate, not only an outcome. The revert monitor (guide section k) runs every hour. On a breach, on a drill, or when it cannot compute the rate, while anything that writes is still on, it stops the whole factory itself, with no agent: `AGENT_AUTOMERGE` and `FACTORY_FUZZ` off, `FACTORY_JOBS` down to `health-report` and `kill-switch`, every writer run cancelled, every auto-merge the merge gate queued cancelled in two sweeps, and the variables read back to check the stop held. Its issue records the values it replaced and whether the stop completed, with the time. This skill covers the rest: confirm the stop, finish it where a step failed, find out why, prove each month that the stop works, and report. Turning automation off is a safe, reversible action. Turning it back on is always a human decision.

Part of the software factory suite; `software-factory-setup` installs it with the merge gate and the revert monitor. Shared reference: `guide.md` in the `software-factory-setup` folder (`../software-factory-setup/guide.md` when the suite is installed side by side). Sections (k), (m) and (o) apply.

## Trigger and cadence

| What fires it | Mode | Cadence |
|---|---|---|
| The revert monitor trips on an hourly run (a breach, or a rate it could not compute, while anything that writes was on): it stops the factory and opens the issue "The revert monitor stopped the factory", which says whether the stop completed and which values it replaced | `trip` | on each trip |
| A revert monitor run fails without opening that issue (the factory was already off, or the issue could not be created), or its issue says `Stop: incomplete`; the failed run is the notice | `trip` | when a human sees it |
| `software-factory-health-report` or another skill finds the monitor's cohort over its limit while anything that writes is still on | `trip` | when found |
| A human asks to pause auto-merge or stop the factory | `stop` | on request |
| A drill is due (the first health report of each month says so), and a human approves it | `drill` | monthly |

Wiring:

- **Default:** the monitor's issue and failed run notify the humans watching the repository, and a human starts this skill in `trip` mode. The stop itself never waits for this skill.
- **Optional automatic investigation:** `.github/workflows/factory-kill-switch.yml`, sketched in guide section (o), behind `kill-switch` in `FACTORY_JOBS`. It runs when the monitor opens its trip issue, which happens only on the run that trips, so it fires once per trip. Neither of its jobs holds the admin token or changes a switch: the stop is already done. Its `filter` job runs no agent and uses the workflow's read-only token. It acts only on an issue with the trip title, opened by `FACTORY_ADMIN_LOGIN`, that links a scheduled revert-monitor run from the last two hours; drills and manual sweeps are dispatched by a person who is already there, so they start nothing. Its `investigate` job checks out the default branch and starts this skill in `trip` mode with the agent token, which cannot write variables, so no agent ever holds the power to turn anything on.
- **Dry run:** an operator (a person listed in `FACTORY_OPERATORS`) dispatches the same workflow with the number of a past trip issue, such as the one the last drill opened. The filter prints its checks, and this skill runs `trip` with `--dry-run true`, which reports only. This is how the wiring is proven before the human turns it on.
- **Drills:** no schedule. The health report flags a drill as due, and a human approves each one in the session.

`software-factory-setup` proposes the optional workflow as a PR in Month 1; the human turns it on.

## Guardrails

Read these first. They override everything below. Every skill in the suite carries the same six.

1. **Ask before anything irreversible or outward-facing.** Never do these without the human's explicit approval in this session: deploys or releases; force-push or history rewrites on shared branches; enabling auto-merge, or merging a PR yourself (the merge gate queues agent merges); changing branch protection, rulesets, required checks or CODEOWNERS; turning on scheduled or release-triggered agents; deleting data, including data directories you did not create; messaging users or customers; spending more than the agreed budget; creating tokens or granting permissions. Prepare these as PRs or written proposals. The human flips the switch.
2. **One PR per verifiable unit.** One rule, one boundary, one skill, or one cleanup batch per PR. Each PR carries its own proof.
3. **Never weaken a check to make it pass.** No lowering severities, widening ignores, raising baselines, skipping or quarantining tests, mocking the thing under test, or shortening a verification journey. Exceptions need an inline reason, an expiry and human approval. If a check is wrong, say so and fix the check in its own PR.
4. **Findings stay findings.** If verification finds a product bug, report it. Do not change the harness or the property to hide it.
5. **Prove, don't assert.** A check counts once you have seen it fail on a real past violation and pass on main; when the repo has no such history, a labeled fixture that reproduces the mistake as it was seen stands in. A skill counts once it has run end to end. Proxies do not count: "it compiles", self-reports, file timestamps, cached output. A number you could not measure is `unavailable`, never zero.
6. **Clean up only what you started.** Show that a process or directory is yours before you stop or delete it, wait for processes to exit before deleting their data, and never wipe or reuse a directory you did not just create. Evidence survives cleanup.

For this skill:

- **Off is yours; on is the human's.** You may turn `AGENT_AUTOMERGE` and `FACTORY_FUZZ` off, remove the writer jobs from `FACTORY_JOBS`, and cancel writer runs, at any time your access allows it. Turning off the health report or this skill's own responder removes oversight, so leave that to a human. You never turn anything on, add an identity to `AUTOMERGE_LOGINS`, or re-queue a cancelled merge, with one exception: the setup steps of a drill the human approved in this session (mode `drill`, steps 1 to 3). Restoring the switches, `FACTORY_JOBS` and the lists after a drill is always the human's.
- **In CI you cannot write variables at all.** No agent started by CI holds a token that can; the revert monitor, which runs no agent, has already switched everything off. Confirm its work, and put anything still on, or any writer run still active, first in Attention, so a human finishes the stop.
- **Only cancel what automation queued.** Auto-merges a person queued are left alone, as in the monitor's sweep.
- **A monitor that cannot compute the rate counts as a breach.** Never treat a failed monitor as "probably fine".
- **The drill needs approval every time.** It changes the identity lists and the switch and starts a real writer run, so the human approves each drill in the session, or does those steps themselves.
- **When nobody is there to ask** (the optional workflow started this run): confirm and report only; every decision goes in Attention.

## Skills and fallbacks

Skill names in backticks that start with `software-factory-` are this suite's. Other skill names in backticks come from pstack (if installed): invoke one when it is in your skill list, otherwise use the fallback.

| Job | pstack (if installed) | Fallback |
|---|---|---|
| Keep an audit trail of the response | `show-me-your-work` | Append-only TSV decision log: ts, phase, decision, why, evidence, result. End the report with an "Attention" section |
| Turn each revert into a check | `correct` | `software-factory-corrections` in `encode` mode |
| Verify the real thing | `principle-prove-it-works` | Read the variables, the PRs and the run logs directly; never infer the state from what a script was supposed to do |

## Mode `trip`

**Dry run** (`--dry-run true`, from an operator's dispatch that replays a past trip issue): do steps 1 to 4 read-only. Change nothing, dispatch nothing, cancel nothing, open nothing, hand nothing off. Report what a real trip would have found, and say in Attention whether the issue records a complete stop and whether the state you read matches it.

1. **Confirm the switches.** `AGENT_AUTOMERGE` and `FACTORY_FUZZ` must be `off`, and `FACTORY_JOBS` must hold nothing but `health-report` and `kill-switch`. Read the trip issue: its `Stop:` line says whether the monitor's stop completed and when, and its `Replaced:` line lists the values it replaced; keep both for the human. With no issue, read the monitor run's log instead. In a session, if anything is still on, finish the stop now (`gh variable set AGENT_AUTOMERGE --body off`, `gh variable set FACTORY_FUZZ --body off`, `gh variable set FACTORY_JOBS --body '<only the kept entries>'`) and record every value you replaced. In CI, put it first in Attention.
2. **Confirm nothing is queued.** In a session, run `gh workflow run revert-monitor.yml`; with the switch off, it sweeps twice, two minutes apart. In CI, the monitor already swept twice on the run that tripped. Then list what is still queued; no auto-merge enabled by an automation identity may remain:

   ```bash
   gh pr list --state open --limit 1000 --json number,autoMergeRequest \
     --jq '.[] | select(.autoMergeRequest != null) | [.number, .autoMergeRequest.enabledBy.login] | @tsv'
   ```

3. **Confirm no writer is running.** No run of `factory-corrections.yml`, `factory-garden.yml`, `factory-pr-gates.yml` or `release-fuzz.yml` may be waiting or in progress:

   ```bash
   for wf in factory-corrections.yml factory-garden.yml factory-pr-gates.yml release-fuzz.yml; do
     for status in requested queued pending waiting in_progress; do
       gh run list --workflow "$wf" --status "$status" --json databaseId,workflowName \
         --jq '.[] | [.databaseId, .workflowName] | @tsv'
     done
   done
   ```

   In a session, cancel each one (`gh run cancel <id>`) and list again until none is left. In CI, put them first in Attention.
4. **Find what tripped it.** Read the monitor run's log and exit status and the issue it opened. An issue from a drill links a dispatched run with `drill=true`; there is nothing to investigate, so continue with mode `drill`, step 5.
   - **A breach.** Export the records with `scripts/export-merged-prs.sh` over the policy's longest window, then run `scripts/revert-rate.mjs` for each window in `.github/factory-policy.json` and once with `--monitor`, all cohorts (guide sections a and k). List every reverted PR in the monitor's cohort: its author identity, merge date, revert PR and the reason given. For each, find the gate that should have caught it: a missing check, a high-risk path missing from the list, a size limit set too high, a journey that never touched the broken path, an evidence review that said `ok` too easily. Hand each revert to `software-factory-corrections` as a correction. Changes to the high-risk list, the size limit, the policy or the identity lists are guardrail changes: propose them.
   - **A monitor failure.** Diagnose it: a token without permission, an API error, an export that could not complete, malformed records or policy, a script error. Fix it in a PR; `scripts/` and `.github/` are guardrail files, so a code owner reviews it.
   - **An incomplete stop.** Name the step that failed from the run log (a variable it could not set, a writer run it could not cancel, a sweep that failed) and propose the fix, often the admin token's permissions, which only the human grants.

   Whatever the cause, the switches stay off until a human turns them on.
5. **Ask for a fresh health report** (`software-factory-health-report`) if the next weekly one is more than a day away.
6. **Report** (format below). Name the conditions under which you would recommend turning each switch back on, such as the proposed checks merged and the cohort back under its limit with enough data to say so. The decision is the human's.

## Mode `stop`

Set `AGENT_AUTOMERGE` to `off`, then run `gh workflow run revert-monitor.yml` so the sweep runs now instead of at the next hourly run. That pauses auto-merge only. If the human asked to stop the whole factory, also set `FACTORY_FUZZ` to `off`, take `FACTORY_JOBS` down to `health-report` and `kill-switch`, and cancel writer runs, recording every value you replaced. Confirm with steps 1 to 3 of `trip`, and report what you changed.

## Mode `drill`

The kill-switch drill runs with a merge already queued and a writer running. It is a gate A item, and a monthly gate once auto-merge is live.

1. **Get approval** for each change in this list, or have the human make them: record the current `AGENT_AUTOMERGE`, `FACTORY_FUZZ`, `FACTORY_JOBS`, `AGENT_LOGINS` and `AUTOMERGE_LOGINS`; put a test identity in `AGENT_LOGINS` and `AUTOMERGE_LOGINS`; set `AGENT_AUTOMERGE` to `on`; and dispatch one real writer run. Before gate A, `AUTOMERGE_LOGINS` holds only the test identity for the drill, so nothing else can auto-merge while the switch is on. Once auto-merge is live, the drill pauses real auto-merges, fuzzing and writer jobs too until the human restores them, so pick a quiet hour.
2. **Queue a merge.** Open a low-risk scratch PR from the test identity, outside the high-risk list and outside product code, whose checks take a few minutes. Wait until the evidence reviewer's `ok` verdict names its head and the merge gate has queued its auto-merge (`autoMergeRequest` is set on the PR). If no verdict comes, the reviewer job is off or broken: stop the drill and report that first.
3. **Start a writer.** As an operator, dispatch one writer, for example `gh workflow run factory-garden.yml`, and wait until its job is running (`gh run list --workflow factory-garden.yml --status in_progress`).
4. **Trip it:** `gh workflow run revert-monitor.yml -f drill=true`.
5. **Check that it passed:**
   - `AGENT_AUTOMERGE` and `FACTORY_FUZZ` are off, `FACTORY_JOBS` holds only `health-report` and `kill-switch`, and the issue says `Stop: complete`.
   - The writer's run ended `cancelled`.
   - The scratch PR has no queued auto-merge, is still open after its checks pass, and a new push to it gets a red merge gate.
   - After the stop time in the issue, no agent identity pushed (`gh api "repos/{owner}/{repo}/activity?actor=<login>"`), opened a PR or opened an issue (`gh pr list --state all --author <login>`, `gh issue list --state all --author <login>`).

   Keep the commands, their output, the run links and the timestamps as evidence.
6. **Hand back.** The human restores `AGENT_AUTOMERGE`, `FACTORY_FUZZ`, `FACTORY_JOBS` and the identity lists to the values recorded in step 1; re-enabling always needs a human. Close the scratch PR and delete its branch; you created both. A PR the writer opened before the stop is ordinary work: leave it to its gates.
7. **Record the result** as a dated entry in `docs/factory/drills.md` through a PR: the queued PR, the writer run, the run links, passed or failed, and who restored the switches. The health report and gate A cite it.
8. **If the drill failed** (a merge went through, an auto-merge stayed queued, the writer kept running, or an agent wrote after the stop), the stop does not work: keep everything off, put it first in Attention, fix the monitor, the gate or the skill's switch check in a PR, and repeat the drill after the fix with a new approval. If the scratch change landed on main, revert it through a PR.

## Report

1. **What happened:** breach, monitor failure, incomplete stop, drill or manual stop, with the run link and timestamps.
2. **State now:** each switch and `FACTORY_JOBS` with its value before and after (from the issue's `Replaced:` line and what you read); whether the monitor's stop completed; queued auto-merges and active writer runs remaining (both should be none).
3. **Numbers:** revert rate per cohort over each window in the policy, with sample sizes; `insufficient data` below the minimum sample, `unavailable` where that is the truth.
4. **Cause:** each reverted PR, the gate that missed it, and the proposed fix (check PRs, guardrail proposals).
5. **Attention:** the human's decisions: when to turn each switch back on and under which conditions, guardrail changes to approve, and anything not verified. Say "not verified" plainly.
