---
name: software-factory-planning
description: Turn an approved issue into PR-sized work before a builder starts. Split a parent issue into sub-issues, one per unit and one PR each, where a unit is work that can be verified and merged independently; work that cannot be separated is one unit and is never split. Each sub-issue may cover at most one high-risk area. If an inseparable unit spans more than one, keep it together and bring it to the human for a scope decision before building. Ask the same question when a review blocker falls outside the PR or a PR closed after its last review round. Covers when sub-issues inherit the parent's approval and why the closed-PR budget follows the work, not the issue number. Run at intake of every approved issue, when a review blocker falls outside the PR's unit, and before rethinking a closed PR. Use when planning an approved issue or milestone, when a ticket is too big for one PR, when a review asks for work another unit owns, or when a PR was closed after its last review round.
---

# Software factory planning

One PR per verifiable unit starts before the PR. The other suite skills start at an open PR; this one starts at an approved issue in the tracker and turns it into sub-issues that each map to one PR. A ticket that holds several units produces a PR that mixes them, and a mixed PR collects blockers from every unit at once, spends its review rounds on all of them and auto-merges none of them.

Part of the software factory suite; `software-factory-setup` installs it. Shared reference: `guide.md` in the `software-factory-setup` folder (`../software-factory-setup/guide.md` when the suite is installed side by side). Sections (i), (k) and (l) apply.

Terms: the tracker is wherever the repo's issues live. The approved label marks an issue the human approved for building. A parent issue holds the approved scope; a sub-issue is one unit inside it. A unit is work that can be verified and merged independently of the rest, and maps to one PR. A high-risk area is one directory or concern on the merge gate's high-risk list, such as payments or migrations. The closed-PR budget is how many PRs the repo lets one piece of work close unmerged before it must be split or brought to the human.

The setup notes record two answers from the human, each in their own words: the split grant, whether agents may split approved issues into sub-issues without asking, and the inheritance grant, whether sub-issues wholly inside an approved parent inherit its approval. They are separate permissions. A missing answer counts as no.

## Trigger and cadence

| What fires it | Mode | How it is wired |
|---|---|---|
| A builder picks up an approved issue | `intake` | The instruction file names this skill before any build starts. Nothing to schedule. |
| A review blocker asks for work outside the PR's unit | `blocker` | The authoring agent, while it reads the review (`software-factory-pr-gates`, `fix-gate`). |
| A PR closed after its last review round | `rethink` | The authoring agent, before it opens the replacement PR. |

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
- **Split only with the split grant.** Without it, propose the split on the parent issue and wait for the human.
- **Build a sub-issue only once it is approved,** through the inheritance grant or by the human directly. Without either, ask.
- **Build within the high-risk-area cap.** Each sub-issue may cover at most one high-risk area. If an inseparable unit spans more than one, keep it together and bring it to the human for a scope decision before building.
- **Open no PR past the closed-PR budget.** At the limit, the work goes to the human.

## When to split

One question decides, every time:

> "Can these pieces be verified and merged independently?" Split only if yes. If no, they are one unit: one PR, never split again, and built only within the high-risk-area cap.
>
> Each sub-issue may cover at most one high-risk area. If an inseparable unit spans more than one, keep it together and bring it to the human for a scope decision before building.

Mixing high-risk paths with paths outside the high-risk list, or touching more than one high-risk area, is a reason to ask the question, never an answer to it. An inseparable change, such as a high-risk contract change and the ordinary caller it breaks, stays one unit and goes through the high-risk review.

- At `intake`, before any builder starts, ask it of every approved issue's pieces. A sub-issue this skill wrote already answered no, so it is never split again; it is built once the high-risk-area cap and its approval allow.
- At `blocker`, ask it of the review blocker and the PR. If yes, the blocker becomes a new sub-issue, not a bigger PR; say in the PR which blocker went to which sub-issue. If no, the blocker is this PR's own work.
- At `rethink`, ask it of the closed PR's pieces before anything is rebuilt. If yes, each piece gets its own sub-issue, and each carries the closed PR. If no, the work stays one unit and carries it. A replacement PR follows only where the budget check allows it.

## How to split

Check the split grant first. Without it, comment the proposed split on the parent issue, written as in the steps below, and stop until the human answers. With it, create the sub-issues.

1. **One sub-issue per unit.** Each maps to exactly one PR, and its own pieces cannot be verified and merged independently. Each sub-issue may cover at most one high-risk area. If an inseparable unit spans more than one, keep it together and bring it to the human for a scope decision before building.
2. **Write each one so a builder needs nothing else:** scope, the tests that must fail first, and done-when criteria, each copied or narrowed from the parent. Never widen them.
3. **Order them.** Name any sub-issue that must merge first.
4. **Link both ways.** Comment on the parent, listing its sub-issues, and on each sub-issue, naming its parent and what it carries over (its approval, and any closed PRs counted against it).

## Approval inheritance

With the inheritance grant, a sub-issue wholly inside an approved parent's scope inherits the parent's approval: the agent gives it the approved label and cites the parent and the grant in a comment. Without the grant, no sub-issue is built until the human approves it: ask on the sub-issue and wait. Either way, anything outside the parent's scope goes through a proposal, however it was found.

## The closed-PR budget follows the work

The budget counts closed PRs against the work, not the issue number. A sub-issue that re-attempts work a closed PR attempted starts with that PR counted against it, so splitting never resets the count. When work from one closed PR lands in several sub-issues, each of them carries that closed PR. Name the carried PRs in the sub-issue's first comment.

Before opening any PR for a sub-issue that carries closed PRs, compare the carried count with the repo's limit. Below it, build. At it, open no PR: follow the repo's escalation rule, which by default is to bring the work to the human with the closed PRs, their reviews and what you would try next.

## Dispatch preflight

Before dispatch and again before PR creation, apply the trusted base policy (setup guide, section j). Recheck approval, dependencies, carried closures, switches, provider availability, independent model routing, distinct authorized opener and publisher logins and a viable merge path. On restart reconcile live tracker, PR and worker state before assigning anything. Record a hold once with its evidence and next decision; continue unrelated eligible work unless the kill switch or a disabled `FACTORY_JOBS` entry stops it. Recheck grant expiry; missing, expired or unverifiable grants restore the conservative defaults.

## Template text for a repo's instruction file

Add this to the instruction file, adapted to the repo's tracker and terms. Fill each `<...>` from the setup notes, and pick the line that matches each recorded answer; a missing answer takes the "no" line.

```markdown
## Planning

- Before any build starts, ask of every approved issue's pieces (`software-factory-planning`): "Can these pieces be verified and merged independently?" Split only if yes. If no, they are one unit: one PR, never split again, and built only within the high-risk-area cap. A split makes one sub-issue per unit, one PR each.
- Mixing high-risk paths with other paths, or touching more than one high-risk area, is a reason to ask, never an answer. An inseparable change stays one unit and goes through the high-risk review.
- Each sub-issue may cover at most one high-risk area. If an inseparable unit spans more than one, keep it together and bring it to the human for a scope decision before building.
- <split grant line>
- <inheritance grant line>
- New scope goes through a proposal, never a sub-issue.
- A review blocker that can be verified and merged apart from the PR becomes a new sub-issue, not a bigger PR.
- The closed-PR budget follows the work: a sub-issue that re-attempts closed work keeps that work's closed-PR count. Before opening its PR, compare the count with the limit; at the limit, open no PR and bring the work to <human>.
```

| Answer | Split grant line | Inheritance grant line |
|---|---|---|
| yes | Agents split approved issues without asking (<human>, <date>: "<their words>"). | A sub-issue wholly inside its approved parent's scope inherits the approval (<human>, <date>: "<their words>"). |
| no, or missing | Agents propose the split on the parent issue and split only once <human> approves it. | A sub-issue does not inherit its parent's approval: it is built only once <human> approves it. |

And this row in the rule table:

| Rule | Enforced by | Fix named in the message |
|---|---|---|
| Approved issues split into sub-issues only where their pieces can be verified and merged independently, and work that cannot is one unit, never split again. Each sub-issue may cover at most one high-risk area. If an inseparable unit spans more than one, keep it together and bring it to the human for a scope decision before building. Agents split and sub-issues inherit approval only as the setup notes grant. The closed-PR budget follows the work. | judgment (review agent) | |

## Report

End each run with: the parent issue; the split and inheritance grants as the setup notes record them; each sub-issue with its unit, its high-risk areas if any, order, and the closed PRs it carries; where the approval came from for each; any unit held at the high-risk-area cap or the closed-PR budget; anything left out as new scope and the proposal filed for it; and an Attention section with every decision only the human can make.
