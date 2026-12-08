---
name: software-factory-release-fuzz
description: The outer loop of a software factory. When a release is published, build it once in its own read-only checkout, drive the build like a user with its verification driver, one run handle per worker, confirm and deduplicate findings, and file issues (shadow mode); once approved, open one fix PR per bug from the default branch, each starting from a failing repro. Covers the newest published release and reports any it skipped. Runs only after its readiness gate holds and a human turned it on. Use when wiring or running release fuzzing, rerunning it on a release, or reading its run reports.
---

# Software factory release fuzz

Foundations before factories. If the inner loop produces bad code, automating it produces more bad code, faster. Once the codebase, static analysis and verification are in place, the flagship job is release fuzzing: whenever a new release is cut, agents use the release build like real users, find bugs, and open a fix PR for each one. That works only because the codebase is good enough that pull requests tend to be good by default. It rolls out in stages, each behind its own gate and a human decision: issues only (stage B), fix PRs merged by humans (stage C), then auto-merge for low-risk fixes (stage D).

Part of the software factory suite; `software-factory-setup` installs it at Stage B. Shared reference: `guide.md` in the `software-factory-setup` folder (`../software-factory-setup/guide.md` when the suite is installed side by side). Sections (f), (g), (k), (m) and (o) apply.

## Trigger and cadence

- **What fires it:** a published release (`release: published`), using the release build, not main. That event is the only automated handoff: publishing automation publishes with a token whose events start workflows (the default `GITHUB_TOKEN` starts none), and no workflow ever dispatches this one. An operator, a person listed in `FACTORY_OPERATORS`, may rerun it on a published release by dispatching the workflow with the tag. A rerun runs in the mode `FACTORY_FUZZ` holds, never while it is off.
- **Coverage: the newest release.** One run at a time, and a newer release replaces one still pending, because the newer build is the one users get. Each run report lists the published releases since the last fuzzed one that no run fuzzed. A skipped release breaks the streak of releases fuzzed in a row and never counts toward gates C and D; an operator may rerun it by tag.
- **How it is wired:** `.github/workflows/release-fuzz.yml`, the skeleton in guide section (m) with the additions in section (o): two checkouts, a dispatch with a `tag` input, read-only permissions for the workflow's own token, one run at a time, a run name that carries the tag, and the factory identity's token for everything the run writes.

  ```yaml
  run-name: release-fuzz ${{ github.event.release.tag_name || inputs.tag }}
  on:
    release:
      types: [published]
    workflow_dispatch:
      inputs:
        tag:
          type: string
          required: true
  permissions:
    contents: read
  jobs:
    fuzz:
      if: >-
        (vars.FACTORY_FUZZ == 'shadow' || vars.FACTORY_FUZZ == 'prs')
        && (github.event_name == 'release' || contains(fromJSON(vars.FACTORY_OPERATORS || '[]'), github.triggering_actor))
      concurrency:
        group: release-fuzz
        cancel-in-progress: false
  ```

  Its steps resolve the tag to the commit of a published release (a draft or an unknown tag stops the run), check out the default branch into `factory/` with the factory identity's token, check out that commit into `release/` without credentials, build the release once in `release/` with no write token, and run `scripts/agent-run.sh --skill software-factory-release-fuzz` from `factory/` with the mode, the caps, `--tag` and `--release ../release`.
- **The switch** is `FACTORY_FUZZ`: `shadow` files issues only (stage B), `prs` also opens fix PRs (stage C), anything else is off. `software-factory-setup` proposes the workflow at Stage B with the variable unset. The human sets `shadow` once gate B holds and `prs` once gate C holds. Stage D is not this skill's call: the merge gate auto-merges the factory's low-risk fixes only after a human adds the factory's identity to `AUTOMERGE_LOGINS`.
- **Caps per run:** PRs, money and wall-clock time; the sketch uses 10 PRs, 50 USD and 120 minutes.

## Guardrails

Read these first. They override everything below. Every skill in the suite carries the same six.

1. **Ask before anything irreversible or outward-facing.** Never do these without the human's explicit approval in this session: deploys or releases; force-push or history rewrites on shared branches; enabling auto-merge, or merging a PR yourself (the merge gate queues agent merges); changing branch protection, rulesets, required checks or CODEOWNERS; turning on scheduled or release-triggered agents; deleting data, including data directories you did not create; messaging users or customers; spending more than the agreed budget; creating tokens or granting permissions. Prepare these as PRs or written proposals. The human flips the switch.
2. **One PR per verifiable unit.** One rule, one boundary, one skill, or one cleanup batch per PR. Each PR carries its own proof.
3. **Never weaken a check to make it pass.** No lowering severities, widening ignores, raising baselines, skipping or quarantining tests, mocking the thing under test, or shortening a verification journey. Exceptions need an inline reason, an expiry and human approval. If a check is wrong, say so and fix the check in its own PR.
4. **Findings stay findings.** If verification finds a product bug, report it. Do not change the harness or the property to hide it.
5. **Prove, don't assert.** A check counts once you have seen it fail on a real past violation and pass on main; when the repo has no such history, a labeled fixture that reproduces the mistake as it was seen stands in. A skill counts once it has run end to end. Proxies do not count: "it compiles", self-reports, file timestamps, cached output. A number you could not measure is `unavailable`, never zero.
6. **Clean up only what you started.** Show that a process or directory is yours before you stop or delete it, wait for processes to exit before deleting their data, and never wipe or reuse a directory you did not just create. Evidence survives cleanup.

For this skill:

- **The switch decides the stage.** Check `FACTORY_FUZZ` at the start of the run, and again before each issue, push or PR, reading the live value (`gh variable get FACTORY_FUZZ`). `shadow` never opens a PR. If it reads anything other than `shadow` or `prs`, or cannot be read, stop where you are and report.
- **Two checkouts, never mixed.** `release/` is the build under test: drive it, never edit it, never push from it, and never run its scripts with a write token. `factory/` is the default branch: the runner, this skill, the caps and every fix branch come from there.
- **Caps are hard limits.** Stop at the PR, money or time cap and say so in the report.
- **Same gates.** Factory PRs get no shortcuts: `check`, verification smoke, evidence, the evidence review and the merge gate, like any agent PR (`software-factory-pr-gates`).
- **Product gaps go to people.** A finding that needs a product decision is reported, not fixed or papered over.
- **Its own identity.** The factory runs as its own identity, listed in `AGENT_LOGINS` and `FACTORY_LOGINS`, and not in `AUTOMERGE_LOGINS` before stage D.
- **When nobody is there to ask** (the release event started this run): every decision goes in the run report's Attention section.

## Skills and fallbacks

Skill names in backticks that start with `software-factory-` are this suite's. Other skill names in backticks come from pstack (if installed): invoke one when it is in your skill list, otherwise use the fallback.

| Job | pstack (if installed) | Fallback |
|---|---|---|
| Fan out one worker per feature | `swarm` | One recipe, one verification contract, N workers, one report |
| Keep the decision log | `show-me-your-work` | Append-only TSV decision log: ts, phase, decision, why, evidence, result. End the report with an "Attention" section |
| A feature map that matches the build | `maintain-verification-skill` | `software-factory-garden`, task 5; gate B requires it to run on a schedule |
| Prove each fix | `principle-prove-it-works` | The repro fails before the fix and passes after, both shown in the PR |

## Steps

1. **Preflight.** Read the mode the workflow passed (`--mode`, the value of `FACTORY_FUZZ`), the tag, the release checkout (`--release`) and the caps; stop unless the mode is `shadow` or `prs`. The workflow has already built the release in `release/`. List the published releases since the last fuzzed one that no run fuzzed: compare `gh release list --exclude-drafts` with the release-fuzz runs, whose names carry their tags (`gh run list --workflow release-fuzz.yml --json displayTitle,conclusion`). Start the decision log.
2. **Prove the build.** From `release/`, with the release's own verification driver, launch the build from an empty profile under a coordinator handle (`VERIFY_HANDLE=coordinator`), run doctor, then clean that run up. If doctor fails, stop and report: a release build you cannot launch is a finding for a human, not something to fuzz around.
3. **Fan out** one worker per feature file in the release's verification skill `features/` directory (`swarm`, or the fallback), each under its own run handle (`VERIFY_HANDLE=w-<feature>`), so every worker launches, drives and cleans up its own run, with its own profile, port and artifacts directory, from the one build. If the release's driver predates run handles, run the workers one at a time instead, and say so in the report. Write the recipe, the verification contract and the fences below as one brief that workers read and cannot edit.
4. **Explore like a user.** Each worker walks its feature's sub-features and random sequences of driver steps (open, pin, rename, delete, search, and so on), and checks invariants after every step: no crash, no uncaught errors in the console, no stuck loading state, plus the assertions in the feature file, such as no duplicate rows and counts that match. This is property-based UI testing with the driver; a dedicated UI property-testing tool can stand in.
5. **Confirm each finding.** Shrink the failing sequence to the shortest one that still fails. Rerun that repro on three fresh launches, each under the worker's own handle; drop it as flaky unless it fails at least twice. Fingerprint it (feature, first failing step, normalized error) and skip it if an open issue has the same fingerprint.
6. **File** an issue per confirmed finding, with the release tag, the driver commands as the repro and the evidence (screenshots, `commands.jsonl`).
7. **Fix (mode `prs` only).** One fix PR per bug, as the factory's identity, on a branch from the default branch in `factory/`. First build `factory/` and rerun the repro there with its own driver: if it no longer fails, the bug is already fixed on the default branch, so say so on the issue instead of opening a PR. Otherwise the fix starts from the failing repro, as a test or a driver journey that fails before the fix; it fixes the bug and runs the same gates as any PR (`software-factory-pr-gates`, mode `author`). The PR shows the repro failing before the fix and passing after.
8. **Merge with a risk split,** which is the merge gate's job, not this skill's. Once gate D holds, low-risk fixes auto-merge. Before that, and always for high-risk fixes, a human reviews the evidence.
9. **Clean up** every run the workers launched, each through the driver's cleanup under its own handle, so evidence survives and nothing from the run is left alive. Then check that no handle is still active (`release/.verify/` and `factory/.verify/` hold no run).
10. **Report** (format below). Someone owns the run reports and reads them; that is a gate B item.

## Worker brief: recipe, contract, fences

- **Recipe:** launch through the release's driver under your own run handle, never an improvised script and never another worker's handle; doctor before the first drive and after any failure; one feature per worker; random step sequences from that feature's driver commands; invariants after every step; cleanup of your own handle at the end, even after a failure.
- **Verification contract:** a finding counts only when its shrunk repro fails on at least two of three fresh launches, with evidence attached and a fingerprint computed.
- **Fences:** no edits in `release/`; no product-code edits in `shadow` mode; no edits to the verification skill, the brief, the gates or any guardrail file; never touch another worker's run; no merging; stop at the caps; report product gaps instead of fixing around them.

## Run report

1. **Release** and mode, the time and money spent, and which caps were reached.
2. **Coverage:** the published releases since the last fuzzed one that no run fuzzed, by tag; each breaks the streak and never counts toward gates C and D.
3. **Findings:** each confirmed finding with its fingerprint, issue link and repro; dropped flakes listed apart; duplicates skipped; bugs already fixed on the default branch.
4. **PRs** (mode `prs`): each fix PR with its repro failing before and passing after.
5. **Product gaps** that need a human decision.
6. **Attention:** decisions for the human, anything not verified, and whether the next stage's gate is closer. Say "not verified" plainly.
