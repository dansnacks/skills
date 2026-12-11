---
name: software-factory-planning
description: Turn an approved issue into PR-sized work before a builder starts. Split a parent issue into sub-issues, one per verifiable unit and one PR each, with at most one high-risk area per sub-issue; split again when a review blocker belongs to another unit or a closed PR mixed units. Covers when sub-issues inherit the parent's approval and why the closed-PR budget follows the work, not the issue number. Run at intake of every approved issue, when a review blocker falls outside the PR's unit, and before rethinking a closed PR. Use when planning an approved issue or milestone, when a ticket is too big for one PR, when a review asks for work another unit owns, or when a PR was closed after its last review round.
---

# Software factory planning

One PR per verifiable unit starts before the PR. The other suite skills start at an open PR; this one starts at an approved issue in the tracker and turns it into sub-issues that each map to one PR. A ticket that holds several units produces a PR that mixes them, and a mixed PR collects blockers from every unit at once, spends its review rounds on all of them and auto-merges none of them.

Part of the software factory suite; `software-factory-setup` installs it. Shared reference: `guide.md` in the `software-factory-setup` folder (`../software-factory-setup/guide.md` when the suite is installed side by side). Sections (i), (k) and (l) apply.

Terms: the tracker is wherever the repo's issues live. The approved label marks an issue the human approved for building. A parent issue holds the approved scope; a sub-issue is one PR-sized unit inside it. A high-risk area is one directory or concern on the merge gate's high-risk list, such as payments or migrations. The closed-PR budget is how many PRs the repo lets one piece of work close unmerged before it must be split or brought to the human.

## Trigger and cadence

| What fires it | Mode | How it is wired |
|---|---|---|
| A builder picks up an approved issue | `intake` | The instruction file names this skill before any build starts. Nothing to schedule. |
| A review blocker asks for work outside the PR's unit | `blocker` | The authoring agent, while it reads the review (`software-factory-pr-gates`, `fix-gate`). |
| A PR closed after its last review round, and it mixed units | `rethink` | The authoring agent, before it opens the replacement PR. |

## Guardrails

Read these first. They override everything below. Every skill in the suite carries the same six.

1. **Ask before anything irreversible or outward-facing.** Never do these without the human's explicit approval in this session: deploys or releases; force-push or history rewrites on shared branches; enabling auto-merge, or merging a PR yourself (the merge gate queues agent merges); changing branch protection, rulesets, required checks or CODEOWNERS; turning on scheduled or release-triggered agents; deleting data, including data directories you did not create; messaging users or customers; spending more than the agreed budget; creating tokens or granting permissions. Prepare these as PRs or written proposals. The human flips the switch.
2. **One PR per verifiable unit.** One rule, one boundary, one skill, or one cleanup batch per PR. Each PR carries its own proof.
3. **Never weaken a check to make it pass.** No lowering severities, widening ignores, raising baselines, skipping or quarantining tests, mocking the thing under test, or shortening a verification journey. Exceptions need an inline reason, an expiry and human approval. If a check is wrong, say so and fix the check in its own PR.
4. **Findings stay findings.** If verification finds a product bug, report it. Do not change the harness or the property to hide it.
5. **Prove, don't assert.** A check counts once you have seen it fail on a real past violation and pass on main; when the repo has no such history, a labeled fixture that reproduces the mistake as it was seen stands in. A skill counts once it has run end to end. Proxies do not count: "it compiles", self-reports, file timestamps, cached output. A number you could not measure is `unavailable`, never zero.
6. **Clean up only what you started.** Show that a process or directory is yours before you stop or delete it, wait for processes to exit before deleting their data, and never wipe or reuse a directory you did not just create. Evidence survives cleanup.

For this skill:

- **Splitting never adds scope.** A sub-issue holds only what its parent already holds. Anything new is a proposal for the human, never a sub-issue.
- **Splitting never resets a budget.** See "The closed-PR budget follows the work".
- **Sub-issues inherit approval only where the human said so.** Without that decision in the setup notes, ask the human before a builder starts on any sub-issue.

## When to split

At `intake`, before any builder starts, split the parent when it:

- holds more than one piece that can be verified on its own;
- mixes high-risk paths with paths outside the high-risk list, so one part would wait for a human and the rest could auto-merge;
- touches more than one high-risk area.

At `blocker`, a review blocker that belongs to another unit becomes a new sub-issue, not a bigger PR. Fix in this PR only what its own unit needs, and say in the PR which blocker went to which sub-issue.

At `rethink`, a PR closed under the repo's round limit that mixed units is split before anything is rebuilt. Each unit gets its own sub-issue and its own fresh PR.

## How to split

1. **One sub-issue per verifiable unit.** Each maps to exactly one PR and holds at most one high-risk area.
2. **Write each one so a builder needs nothing else:** scope, the tests that must fail first, and done-when criteria, each copied or narrowed from the parent. Never widen them.
3. **Order them.** Name any sub-issue that must merge first.
4. **Link both ways.** Comment on the parent, listing its sub-issues, and on each sub-issue, naming its parent and what it carries over (its approval, and any closed PRs counted against it).

## Approval inheritance

A sub-issue wholly inside an approved parent's scope inherits the parent's approval, but only where the repo's human has granted this in their own words, recorded in the repo's setup notes. Then the agent gives the sub-issue the approved label and cites the parent and that record in a comment. Anything outside the parent's scope still goes through a proposal, however it was found.

## The closed-PR budget follows the work

The budget counts closed PRs against the work, not the issue number. A sub-issue that re-attempts work a closed PR attempted starts with that PR counted against it, so splitting never resets the count. When work from one closed PR lands in several sub-issues, each of them carries that closed PR. Name the carried PRs in the sub-issue's first comment.

## Template text for a repo's instruction file

Add this to the instruction file, adapted to the repo's tracker and terms:

```markdown
## Planning

- Before any build starts, split an approved issue into sub-issues, one per verifiable unit and one PR each, with at most one high-risk area each (`software-factory-planning`).
- A review blocker that belongs to another unit becomes a new sub-issue, not a bigger PR.
- A sub-issue wholly inside its approved parent's scope inherits the approval <only if the human granted this: "(granted by <human>, <date>, in the setup notes)">. New scope goes through a proposal.
- The closed-PR budget follows the work: a sub-issue that re-attempts closed work keeps that work's closed-PR count.
```

And this row in the rule table:

| Rule | Enforced by | Fix named in the message |
|---|---|---|
| Milestones split into sub-issues per PR-sized unit; sub-issues inherit approval only inside the parent's scope; closed-PR budget follows the work | judgment (review agent) | |

## Report

End each run with: the parent issue; each sub-issue with its unit, high-risk area if any, order, and the closed PRs it carries; where the approval came from for each; anything left out as new scope and the proposal filed for it; and an Attention section with every decision only the human can make.
