---
name: software-factory-garden
description: Tend a software factory codebase on a schedule so agents only find good patterns to copy. Burn down ratcheted violations so counts only shrink, enforce the near-total comment ban on existing code, delete dead and unreachable code and finish half-done migrations, fix exceptions before they expire, prune rule-table rows and prose that no longer apply, hand new fences and broken enforcers to the corrections skill, refresh the verification skill's feature map, and keep formal models in step with the code. Run nightly (burn-down) or weekly (all upkeep). Use for scheduled upkeep, ratchet burn-down, comment cleanup, dead-code removal, drift, or a stale feature map.
---

# Software factory garden

The codebase is a garden. Agents generate their output from their input, and the codebase is one of their largest inputs: any workaround, anti-pattern, deprecated code or stale doc in it is likely to be copied, because it looks like the established pattern. Ratchets stop new violations; this skill burns down the old ones so counts only shrink, and catches drift before agents copy it. Each run is a batch of small PRs, each with its proof.

Part of the software factory suite; `software-factory-setup` installs it. Shared reference: `guide.md` in the `software-factory-setup` folder (`../software-factory-setup/guide.md` when the suite is installed side by side). Sections (b), (c), (e), (f) and (g) apply.

## Trigger and cadence

| Mode | Cadence | Tasks |
|---|---|---|
| `nightly` | nightly, from Stage A | 1 and 2, within the cap |
| `weekly` | weekly | all seven |
| on request | a human asks; `software-factory-setup` runs the dead-code task once in Week 1 | the named task |

Wiring: `.github/workflows/factory-garden.yml`, sketched in full in guide section (o). Its trigger block:

```yaml
on:
  schedule:
    - cron: '23 3 * * 1'     # weekly: every task
    - cron: '41 3 * * 2-6'   # nightly burn-down: switched on at Stage A
  workflow_dispatch:
    inputs:
      mode:
        type: choice
        options: [weekly, nightly]
        default: weekly
```

Two switches in `FACTORY_JOBS`, so turning on one never turns on the other: `garden` for the weekly run and `garden-nightly` for the nightly burn-down. The workflow's `if:` and its mode both key on the nightly cron, so the weekly cron and a dispatch without a mode mean `weekly`. A dispatch runs while the switch is off only for a person listed in `FACTORY_OPERATORS`; an empty or missing list lets none through. `software-factory-setup` proposes the workflow, with both schedules, as one PR in Month 1, when feature-map upkeep is due. The human adds `garden` then, and `garden-nightly` at Stage A, where the rollout schedules ratchet burn-down; until then, burn-down runs inside the weekly run with a low cap. Either way, every burn-down PR waits for a human: it lowers a baseline under `.ratchet/`, a guardrail path that is on the high-risk list and under CODEOWNERS, so set the nightly cap to what the code owners can review. Default caps, to set with the human: 5 PRs, a money budget and 90 minutes per run.

## Guardrails

Read these first. They override everything below. Every skill in the suite carries the same six.

1. **Ask before anything irreversible or outward-facing.** Never do these without the human's explicit approval in this session: deploys or releases; force-push or history rewrites on shared branches; enabling auto-merge, or merging a PR yourself (the merge gate queues agent merges); changing branch protection, rulesets, required checks or CODEOWNERS; turning on scheduled or release-triggered agents; deleting data, including data directories you did not create; messaging users or customers; spending more than the agreed budget; creating tokens or granting permissions. Prepare these as PRs or written proposals. The human flips the switch.
2. **One PR per verifiable unit.** One rule, one boundary, one skill, or one cleanup batch per PR. Each PR carries its own proof.
3. **Never weaken a check to make it pass.** No lowering severities, widening ignores, raising baselines, skipping or quarantining tests, mocking the thing under test, or shortening a verification journey. Exceptions need an inline reason, an expiry and human approval. If a check is wrong, say so and fix the check in its own PR.
4. **Findings stay findings.** If verification finds a product bug, report it. Do not change the harness or the property to hide it.
5. **Prove, don't assert.** A check counts once you have seen it fail on a real past violation and pass on main; when the repo has no such history, a labeled fixture that reproduces the mistake as it was seen stands in. A skill counts once it has run end to end. Proxies do not count: "it compiles", self-reports, file timestamps, cached output. A number you could not measure is `unavailable`, never zero.
6. **Clean up only what you started.** Show that a process or directory is yours before you stop or delete it, wait for processes to exit before deleting their data, and never wipe or reuse a directory you did not just create. Evidence survives cleanup.

For this skill:

- **When nobody is there to ask.** If a schedule started this run, "ask" means: do not act; put the decision in the report's Attention section or open it as a PR for a human. Check the switch before anything else, and again before each push or PR, reading the live value (`gh variable get FACTORY_JOBS`): if this mode's entry is gone or the value cannot be read, stop where you are and report. Stay within the run's caps (PRs, money, time).
- **New checks are not garden work.** Garden PRs lower counts and delete; they never add a rule, a fence or a rule table row. A fence around a legacy module, a rule a comment states, or a row whose enforcer is gone goes in Attention as a proposal, and `software-factory-corrections` encodes it once a human approves.
- **Counts only go down.** Never raise a baseline, widen the comment allowlist or an ignore, extend an exception, or shorten a journey to make garden work pass. Widening anything is a guardrail change for a human.
- **Delete only what you can show is unused.** Deleting code goes through a PR with proof. Deleting data is never garden work.
- **Verification upkeep edits only the verification skill's directory,** never product code in the same PR. Product gaps go to a human.
- **Garden PRs get no shortcuts.** They pass the same gates as any agent PR, with evidence for user-visible paths (`software-factory-pr-gates`).

## Skills and fallbacks

Skill names in backticks that start with `software-factory-` are this suite's. Other skill names in backticks come from pstack (if installed): invoke one when it is in your skill list, otherwise use the fallback.

| Job | pstack (if installed) | Fallback |
|---|---|---|
| Delete old ways and dead code an agent would copy; burn down ratchets | `correct` | Tasks 1 and 3 below |
| Remove comments that justify workarounds | `no-comments` | Task 2 below, file by file |
| Keep the verification skill current | `maintain-verification-skill` | Task 5 below |
| Keep formal models in step | `maintain-formal-verification-skill` | Task 6 below |
| Prune agent-facing prose | `no-prose` | Task 7 below |
| Cleanups that repeat | `principle-build-the-lever` | Fix one instance by hand, build the codemod or script, rerun it on that instance |
| Fan-out work | `swarm` | One recipe, one verification contract, N workers, one report |
| Long or unattended runs | `show-me-your-work` | Append-only TSV decision log: ts, phase, decision, why, evidence, result. End the report with an "Attention" section |

## Steps

1. **Preflight.** If a schedule started this run, read `FACTORY_JOBS` (the workflow passes it in the environment) and stop unless it lists the entry for this run's mode: `garden` for `weekly`, `garden-nightly` for `nightly`. Read it live again before each push or PR, because a trip turns it off mid-run. Read the caps. Start the decision log.
2. **Pick the work.** Take the tasks due for this mode. Within the PR cap, go in this order: exceptions that expire soonest (an expired exception turns `check` red on main for everyone), then verification drift (a stale feature map sends agents back to guessing), then burn-down.
3. **Do each task below.** One PR per verifiable unit, each with its proof. Stop at the cap.
4. **Report** (format at the end).

## Tasks

### 1. Ratchet burn-down

- Read the baselines: `.ratchet/*.tsv` (`count<TAB>file<TAB>rule`), the dependency-graph baseline, and `eslint-suppressions.json` if the repo uses ESLint's bulk suppressions.
- Rank the file and rule pairs: rules with the most occurrences first, since each occurrence is a pattern agents copy; then files changed most recently (`git log --since="30 days ago" --name-only`), since agents read those most.
- Fix a few per run at the cause the rule's message names. One PR per file and rule. Never move a violation elsewhere or rename around the rule.
- Lower the baseline in the same PR: `bash scripts/lint.sh --update`, `node scripts/ratchet.mjs <baseline> --update` for other tools, or `npx eslint . --prune-suppressions`. `check` fails until the lower baseline is committed, which keeps it equal to the real counts.
- When the fix repeats, build the lever: fix one instance by hand, write the codemod or script, rerun it on that instance, then apply it in small batches, still one PR per file and rule.
- Prove: `check` is green, the baseline is lower, and behavior is unchanged: tests pass, and for user-visible paths the verification skill's evidence line names the head commit.

### 2. The comment ban

- Burn down the comment ratchet the same way. For each comment: it justifies a workaround, so fix the root cause and delete it; it states a rule ("do not remove", "must run first"), so encode it as a type or a test and delete it, or, when only a lint rule would hold it, propose that rule for `software-factory-corrections` and leave the comment until the rule lands; it explains what the code does, so rename or extract until the code says it; it is commented-out code, so delete it.
- Audit what survives: only machine-read directives, such as lint disables that carry a `-- reason`, `@ts-expect-error` with a description, triple-slash references, license headers, and pragmas a tool needs. Each pattern on the allowlist is an escape hatch; widening it is a human decision.
- Workaround markers point at the same debt: `git grep -nIiE 'workaround|hack|for now|temporar|TODO|FIXME|XXX'`.

### 3. Dead code and duplicate ways

- Run a dead-code finder and delete what it finds, in small PRs: `npx knip` for TypeScript, `vulture` for Python, `deadcode ./...` or staticcheck's unused check for Go. A finder can be wrong about dynamic or public entry points; delete only what you can show is unused, and fix the finder's config in its own PR.
- Find code that is built but never reachable from the running app: no route, job, CLI or entry point reaches it, even if tests import it. A test import is not use. Wire it in through its intended entry point, or delete it.
- Finish or revert half-done migrations. Two live ways to do one job is the worst case, because agents will pick either. Migrate the callers, then delete the legacy API.
- Delete commented-out code and stale examples in docs.
- If a legacy module cannot go yet, propose a fence in Attention: a dependency rule that forbids new importers, with the current importers baselined. A fence is a new check, so `software-factory-corrections` encodes it in `encode` mode once a human approves, as a guardrail-only PR proven like any check.

### 4. Exceptions nearing expiry

List exceptions that expire within two weeks (on macOS, `date -u -v+14d +%F`). Match only exception lines, with the same markers as `scripts/exceptions.sh` and the merge gate, so a date in a doc or a string never shows up:

```bash
soon=$(date -u -d '14 days' +%F)
git grep -nE '(eslint-disable|@ts-expect-error|noqa|type: *ignore|nolint).*until [0-9]{4}-[0-9]{2}-[0-9]{2}' -- src \
  | while IFS= read -r hit; do
      expiry=$(grep -oE 'until [0-9]{4}-[0-9]{2}-[0-9]{2}' <<<"$hit" | head -1 | cut -d' ' -f2)
      [[ "$expiry" > "$soon" ]] || echo "$expiry  $hit"
    done | sort
```

For each, fix the cause and delete the exception in a PR, or report it in Attention for a human. Never extend an expiry yourself: a new date is a new exception, and the merge gate holds it for a human approval of the head commit.

### 5. Verification upkeep and the feature map

Run `maintain-verification-skill`, or this fallback loop:

- Edit only the verification skill's directory, never product code.
- Send one read-only subagent per feature file to explain the feature from source and flag drift. Sweep recent merged changes for user-facing surfaces the map does not cover.
- Do a live pass even when the source looks clean: doctor before the first drive and after any failure, evidence that survives cleanup, and nothing a drive started left running.
- Sort findings into doc drift (fix the feature file), harness gaps (fix the driver, with a test), and product gaps (report them; never paper over them).
- The outcome is clean, changed (one PR of proven fixes) or blocked. Gate B needs this upkeep on a schedule, with its last run clean or changed with proven fixes.

### 6. Formal model sync

The PR that changes code a model covers syncs the model (`software-factory-pr-gates`). This task is the weekly backstop: find every model whose covered code changed since its last sync commit and sync it. Run `maintain-formal-verification-skill`, or the fallback: compare each model with the code it describes, using its coverage record and last sync commit; bring the model back in step; show each property still fails on its broken variant; replay any bug path against the real code as a test; record the new sync commit. Never weaken a property, and say what the model leaves out. A real bug found here is a finding for a human.

### 7. Prose and the rule table

- Check every row: it names an enforcer that still exists (the rule in the lint config, the script in `check`) or says "judgment". A row whose enforcer is gone goes to `software-factory-corrections` as a proposed repair in Attention; never relabel it "judgment". Delete a row only once its mistake can no longer happen, for example because the API it guarded is gone, and show why in the PR.
- Once the table has absorbed enough rules, prune the instruction files: `no-prose`, or the fallback. Restates code: delete it. Enforceable: hand it to `software-factory-corrections` and delete the line once the check is proven. Judgment: keep it, or move it to a skill or a path-scoped rule so it only loads where it applies. Keep operational and security guardrails in prose until real enforcement exists, and keep always-on root files short.
- To prove that surviving prose helps, run the blinded ablation eval from section (e) before a large prune.

## Report

1. **Per task:** clean, changed (PRs, each with its verifiable unit and proof) or blocked (the evidence and what would unblock it).
2. **What this run lowered:** for each burn-down PR, its file and rule and the count before and after; exceptions expiring within two weeks. Totals, trends and the prose ratio belong to `software-factory-health-report`.
3. **Verification upkeep** outcome, with doc drift, harness gaps and product gaps listed apart.
4. **Attention:** product gaps, exceptions a human must decide, fences, rules and enforcer repairs proposed for `software-factory-corrections`, finder or allowlist changes waiting for a human, caps reached, and anything not verified. Say "not verified" plainly.
