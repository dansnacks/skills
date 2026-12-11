# Building a software factory: an implementation guide

A software factory is a codebase where coding agents do most of the work and most of their pull requests merge without deep human review. This guide sets one up on a real repository. It treats the factory as a trust problem: invest in the agents' environment until you can trust them to do the right thing by default, and only then automate.

How to read it:

- Each step opens with its principle, then gives the practice, then the configs and scripts.
- Skill names in backticks that start with `software-factory-` are the suite's own skills, described below. Other skill names in backticks, such as `correct` or `blast-radius`, are skills from pstack (if installed). Every pstack skill has a fallback you can run by hand, and the table "Principles and their mechanisms" near the end pairs each principle with both, and with the suite skill that applies it.
- The procedures an agent follows are a suite of skills, each run at its own time. This guide is the reasoning and the reference they draw on. It lives in the `software-factory-setup` folder, and the other skills read it from there.

| Skill | Runs | Draws on |
|---|---|---|
| `software-factory-setup` | once, then at each phase transition and a monthly re-audit; the entry point, which installs the rest and proposes their triggers | (a) to (n), "Phased rollout", the readiness checklists |
| `software-factory-planning` | at intake of every approved issue, on a review blocker that belongs to another unit, before rethinking a closed PR | (i), (k), (l) |
| `software-factory-corrections` | after each PR review or merge, a weekly sweep, after long agent sessions | (a), (b) to (e), (h) |
| `software-factory-pr-gates` | on every agent PR: before each push, when a gate fails or holds it, for evidence review | (i), (j), (k), (l) |
| `software-factory-garden` | nightly burn-down, weekly upkeep | (b), (c), (e), (f), (g) |
| `software-factory-health-report` | weekly, with monthly checks | (a), (k), "Metrics to track" |
| `software-factory-kill-switch` | on a revert-monitor trip, and for the monthly drill | (k), (m), (o) |
| `software-factory-release-fuzz` | on the newest published release, once gate B holds | (f), (g), (k), (m), (o) |

Section (o) says what fires each skill, how to wire it, and the switches that keep every recurring job off until a human turns it on.
- The configs and scripts are unexecuted sketches. Prove each one on your repo before you rely on it: a check must fail on a real past violation, or on a labeled fixture when the repo has no such history, and pass on main. Section (h) shows how.
- Numbers such as four weeks, two weeks, 50% and 1% are targets. Set your own from your baseline before a phase starts. The exit table under "Phased rollout" marks which rows are adjustable targets and which are gates that hold as written.

Examples are TypeScript and React first, with notes for Python and Go. The running example is a desktop chat app built on Electron. Paths such as `src/framework/` and `src/electron-main/` are example names. The verification skill lives at `.agents/skills/verify-app/` in the examples; adapt that path to your agent tool's skills directory.

## TL;DR

- Treat the software factory as a trust problem. Invest in the agents' environment until you can trust them to do the right thing by default. Prompts do not create that trust; structure, checks and verification do.
- Spend effort in inverse-pyramid order: the codebase itself (API design, architecture) gets the most, then lint rules, types, compilers and tests, then runtime and formal verification. Prose gets only a little, for judgment.
- The codebase is one of the agents' largest inputs. Agents copy whatever looks like the established pattern, including workarounds and deprecated code, so keep it pristine.
- Anything that needs nuance to use well tends to be misused. Ban such APIs in product code and allow them only inside one framework directory; useEffect in React is the classic case. Encode boundaries in directory names and enforce them with a dependency-graph check.
- Ban about 99% of comments. Agents use them to justify workarounds, they go stale, and they are not enforceable.
- Turn every correction into a deterministic check whose error message points at the root cause. Ratchet what already exists. Do it enough and nothing is left to review, so agents merge most of their own PRs.
- Review verification artifacts instead of diffs: videos, screenshots, diagrams, formal verification results. Build a runtime verification skill with a feature map and a reusable, tested CLI driver.
- Add formal verification (TLA+, Lean) and property-based tests, including for the UI, as further layers. Spend most of your tokens on verification.
- Foundations before factories. If the inner loop produces bad code, automating it produces more bad code. Once the foundations hold, add an outer loop, such as a release-triggered agent that fuzzes the build like a user and opens a fix PR for each bug it finds.
- Make it operational with ratchets, a rule table, CI gates, a merge gate that decides for each head commit, a revert-rate kill switch that stops every writer and cancels queued merges, and a phased rollout in which every switch has its own entry gate.

## Principles

### Trust is the goal

The engineer's job is now to maintain, and even improve, the quality of the code while massively increasing output. Some call the result a software factory. This method frames it as trust. Not blind trust: an investment in the agents' environment, so that you can trust them to do the right thing by default. A longer prompt does not earn that trust. Constraints in the code, deterministic checks and verification do.

### The inverse pyramid

The inverse pyramid says where to spend time on the agents' environment. The widest layer, at the top, gets the most effort. The narrowest, at the bottom, is a little prose.

| Layer | What goes in it | Role |
|---|---|---|
| 1. The codebase | good API design, architecture, refactoring | deterministic: the code itself constrains what agents write |
| 2. Static checks and tests | lint rules, type systems, compilers, different kinds of tests | deterministic |
| 3. Verification | runtime and formal verification, property-based tests | finds bugs, checks properties and invariants, and checks that the agent understood your intent |
| 4. Prose | rules, skills, AGENTS.md | only the things that require judgment |

Layers 1 and 2 work together to constrain what agents can do and force them to do the right thing by default. The working rule that follows: whenever you correct an agent, ask how to make the correction a deterministic check instead of another line in a rules file or AGENTS.md. A check in code is reproducible, so you can trust it. A line of prose is a request.

### The codebase is a garden

Agents generate their output from their input, and the codebase is one of their largest inputs. When every engineer directs a team of hundreds of agents, new code arrives as a near-continuous stream, far more than anyone can review line by line. The constraints you impose become the foundations that new code grows around, and the engineer's job starts to look like gardening. Code that grows around good constraints forms an organic architecture.

The flip side: any workaround, anti-pattern, deprecated code or tech debt in the codebase is likely to be copied by the next agent, because it looks like the established pattern. Make the codebase as pristine as possible, so that agents always copy the good parts. The same logic applies to APIs: anything that requires nuance to use well tends to be misused, so take the nuance out of the agents' hands.

### Every correction becomes a check

Every time a human corrects an agent, the correction turns into a deterministic check, or into a design change that categorically removes the problem through better API design or architecture. The check's error message names the root-cause fix, so the agent fixes the real problem instead of patching around it. Do this enough times and there is less and less to look for in review, until nothing is left to review and agents merge most of their own PRs.

### Foundations before factories

Whenever you correct an agent, improve the codebase first. Start with a lint rule that prevents new occurrences of the anti-pattern, then clean up the old occurrences. Then make the verification story strong. Most of this work is a prerequisite to automation anyway.

If the inner coding loop produces bad code, automating that loop produces more bad code, and you end up throwing more and more tokens at the problem. Once the codebase, static analysis and verification are in place, building a factory on top of them is easy.

### Guardrails

Six guardrails apply to every step in this guide and to every skill in the suite. `software-factory-setup` spells them out, and each suite skill carries the same six.

1. Ask before anything irreversible or outward-facing: deploys, force-pushes to shared branches, enabling auto-merge or merging a PR yourself, changing branch protection or CODEOWNERS, turning on scheduled agents, deleting data, messaging users, spending past the budget.
2. One PR per verifiable unit, each with its own proof.
3. Never weaken a check to make it pass.
4. Findings stay findings: report product bugs instead of hiding them.
5. Prove, don't assert: a check counts once it has failed on a real violation (or a labeled fixture, when there is no history) and passed on main. A number you could not measure is "unavailable", never zero.
6. Clean up only what you started: show that a process or directory is yours before you stop or delete it, and wait for processes to exit before deleting their data. Evidence survives cleanup.

### What success looks like

Measure against your own baseline from section (a), not against anyone else's numbers.

| Signal | What healthy looks like |
|---|---|
| Throughput | merged PRs per week rise, and agents merge most of their own |
| Quality under volume | the share of merged PRs that get reverted holds steady or falls while throughput rises |
| Release cadence | stable releases ship often without a rising revert rate |
| Contributors | people with little context, including drive-by contributors, land good PRs because the checks carry the context |
| Performance | the paths users feel (startup, typing, opening and switching views) get faster, not slower |
| Verification findings | formal verification and property-based tests find real bugs that example tests missed |
| Review | most product code no longer needs deep human review; reviewers read evidence |
| Outer loop | a release-triggered agent finds bugs by using the build like a real user, and its fix PRs merge cleanly |

## Step-by-step setup

Each step opens with its principle. Where a pstack (if installed) skill automates part of a step, the step names it and gives the fallback.

### (a) Audit the repo and baseline metrics

You cannot show that the investment worked without a before number. The health signals are throughput, release cadence, revert rate and user-facing performance, plus the review load that remains. Mistake classes come from the record of past corrections: commits, reverts, review comments, instruction files and workaround comments. A class counts once it has happened twice, on two different PRs or in two different sessions. With pstack (if installed), `correct` does the mining; without it, use the commands below.

Record these on day 1 in a dated file such as `docs/factory/baseline.md`. `software-factory-setup` writes it, and `software-factory-health-report` compares against it every week.

| Metric | How to get it | Why it matters |
|---|---|---|
| Merged PRs per week, by cohort | merged-PR records, below | throughput |
| Revert rate by cohort, over each window in the policy (30 and 90 days among them) | `scripts/revert-rate.mjs` from section (k), over the same records | the quality signal that matters under high volume |
| Human review comments per merged PR (median, p90), agent PRs and human PRs separately | `scripts/review-load.sh`, below | what review still catches by hand |
| Recurring correction classes, with counts | review comments, reverts, instruction files, workaround comments | the backlog for section (h) |
| Agent instruction size | lines in AGENTS.md, CLAUDE.md, rules directories | prose you will convert or delete |
| Escape hatches | counts of `eslint-disable`, `@ts-ignore`, `as any`, `# type: ignore`, `noqa`, `//nolint` | where checks are already bypassed |
| Ways to do each common job | for example the number of HTTP clients or data-fetching patterns | each extra way is a pattern agents will copy |
| Time to a verified run | can an agent launch the app from an empty data dir and see one feature work, and how long does it take? | readiness for section (f) |
| User-facing performance | the paths users feel, such as startup and input latency | more code must not mean a slower app |

If you cannot measure a metric yet (a new repository, no merged PRs, no agent PRs, no API access), write `unavailable: <reason>` in its place. Never write zero for a number you could not measure. Exit rows and readiness items that depend on it stay unmet until there is enough history.

Merged-PR records are the one source for throughput, the revert rate, review load and the revert monitor, so every number in this guide is computed the same way. Two pieces keep the baseline, the weekly report and the hourly monitor in step.

The policy, `.github/factory-policy.json`, holds every number they share: the windows, the minimum sample, the monitor's cohort, window and limits, and the review-load window and comment types. It lives under `.github/`, so CODEOWNERS and the high-risk list (section k) cover it, and changing a limit is a reviewed, human decision. `docs/factory/baseline.md` quotes it. The values below are placeholders; set them from your baseline.

```json
{
  "minSample": 30,
  "windowsDays": [7, 28, 30, 90],
  "monitor": { "cohort": "agent-auto", "days": 7, "maxRate": 1.0, "maxReverted": 1 },
  "reviewLoad": { "days": 30, "types": ["inline", "conversation", "review-body"] },
  "dispatch": {
    "routes": [{"builder": "provider-a/model-a", "reviewer": "provider-b/model-b"}],
    "identities": {
      "agents": ["build-bot", "review-bot"],
      "openers": ["build-bot"],
      "publishers": ["review-bot"],
      "autoMergeAuthors": []
    },
    "maxRounds": 3,
    "maxClosedAttempts": 2,
    "exceptions": []
  }
}
```

For unattended operation (section j), replace the sample routes with approved provider/model pairs. Reject unknown builders, ambiguous routes and self-review. Each optional exception must specify `ownerDecision`, `evidenceUrl`, `scope` (target branch, trigger and paths) and `expiresAt` (UTC timestamp). Validate the owner evidence and scope; never treat a missing expiry as permanent permission.

The base policy wins. `AGENT_LOGINS`, `REVIEWER_LOGINS` and `AUTOMERGE_LOGINS` in the sample workflows are mirrors of `dispatch.identities.agents`, `.publishers` and `.autoMergeAuthors`, respectively. Check exact set equality in trusted CI and at runtime before dispatch, publication and merge. Fail closed on missing values or drift; do not union the lists. Require disjoint opener and publisher sets, both subsets of agents in the sample, and restrict auto-merge authors to openers. Recheck actual author and publisher membership and separation at the gate. The variable-only examples in sections k and o omit this validation: install it before enabling unattended jobs, including a required check independent of any login-filtered trigger. Test by changing just one mirror and by making the author a publisher; both must block.

The exporter, `scripts/export-merged-prs.sh`, pulls the records one day at a time, so no single query reaches GitHub search's cap of 1,000 results, removes duplicates, and fails instead of returning a partial list (`date -d` is GNU; use `date -v` on macOS):

```bash
#!/usr/bin/env bash
set -euo pipefail

days=${1:?usage: scripts/export-merged-prs.sh <days>}
limit=1000
out=$(mktemp -d)
trap 'rm -rf "$out"' EXIT
for ((ago = days; ago >= 0; ago--)); do
  day=$(date -u -d "$ago days ago" +%F)
  gh pr list --state merged --search "merged:$day" --limit "$limit" \
    --json number,title,body,author,mergedAt,mergedBy,mergeCommit,labels > "$out/$day.json"
  count=$(jq length "$out/$day.json")
  if [ "$count" -ge "$limit" ]; then
    echo "Incomplete export: $day has $limit or more merged PRs. Export that day in smaller slices." >&2
    exit 1
  fi
done
jq -s 'add | unique_by(.number)' "$out"/*.json
```

```bash
bash scripts/export-merged-prs.sh 90 > merged-prs.json
export AGENT_LOGINS='["coding-agent[bot]"]' FACTORY_LOGINS='[]'
node scripts/revert-rate.mjs --days=30 < merged-prs.json
node scripts/revert-rate.mjs --days=90 < merged-prs.json
```

`AGENT_LOGINS` lists every agent identity, and `FACTORY_LOGINS` the outer loop's identity once it exists (section m). Cohort membership comes from these identity variables, so every caller (the baseline, the health report, the monitor) passes the same ones. The script prints one JSON line per cohort: merged PRs, merged PRs per week, reverted PRs, and the revert rate, or `insufficient data` below the policy's minimum sample. On another host, write an exporter with the same fields and the same rule: fail rather than truncate.

Review load is counted per merged PR, over one declared window, so every PR in the sample has had its comments looked up. A comment file pulled for a shorter period than the PRs it is joined to would turn every older reviewed PR into a zero. `scripts/review-load.sh` reads the exported records, keeps the PRs merged within the policy's review-load window, and asks the API for each one's comments of the types the policy names: inline review comments, conversation comments, and review bodies (a change request counts even without a body). It counts only people with write access, never the PR's author or an identity in `AGENT_LOGINS`, which also catches agent accounts that are plain users. It prints `number, author, count` per PR. A PR counts zero only after its lookup succeeded; any failed or incomplete lookup fails the script, and the metric is `unavailable`, never a smaller number. The baseline and every weekly comparison use this collector, with the same window and comment types.

```bash
#!/usr/bin/env bash
set -euo pipefail

policy=.github/factory-policy.json
days=$(jq -er .reviewLoad.days "$policy")
types=$(jq -ec .reviewLoad.types "$policy")
agents=${AGENT_LOGINS:?AGENT_LOGINS is not set}
owner=$(gh repo view --json owner --jq .owner.login)
name=$(gh repo view --json name --jq .name)
since=$(date -u -d "$days days ago" +%FT%TZ)
query='query($owner: String!, $name: String!, $number: Int!) {
  repository(owner: $owner, name: $name) {
    pullRequest(number: $number) {
      author { login }
      comments(first: 100) { totalCount nodes { author { login } authorAssociation } }
      reviews(first: 100) {
        totalCount
        nodes {
          author { login }
          authorAssociation
          body
          state
          comments(first: 100) { totalCount nodes { author { login } authorAssociation } }
        }
      }
    }
  }
}'
count='def id: sub("^app/"; "") | sub("\\[bot\\]$"; "");
def human($author; $skip):
  (.author.login // "" | id) as $login
  | $login != $author and ($login | IN($skip[]) | not)
    and (.authorAssociation | IN("OWNER", "MEMBER", "COLLABORATOR"));
.data.repository.pullRequest as $pr
| ($pr.author.login // "" | id) as $author
| ($agents | map(id)) as $skip
| if $pr.comments.totalCount > 100 or $pr.reviews.totalCount > 100
     or any($pr.reviews.nodes[]; .comments.totalCount > 100)
  then error("PR \($number) has more than 100 comments or reviews; count it by hand")
  else
    [ (if "conversation" | IN($types[]) then $pr.comments.nodes[] | select(human($author; $skip)) else empty end),
      (if "review-body" | IN($types[]) then $pr.reviews.nodes[]
         | select(human($author; $skip) and ((.body // "") != "" or .state == "CHANGES_REQUESTED")) else empty end),
      (if "inline" | IN($types[]) then $pr.reviews.nodes[].comments.nodes[] | select(human($author; $skip)) else empty end) ]
    | [$number, $author, (length | tostring)] | @tsv
  end'

jq -r --arg since "$since" '.[] | select(.mergedAt >= $since) | .number' |
  while read -r number; do
    gh api graphql -f query="$query" -f owner="$owner" -f name="$name" -F number="$number" < /dev/null |
      jq -r --argjson agents "$agents" --argjson types "$types" --arg number "$number" "$count"
  done
```

Take the median and p90 per cohort, agent PRs (authors in `AGENT_LOGINS`) and human PRs apart, with `insufficient data` below the minimum sample:

```bash
bash scripts/review-load.sh < merged-prs.json > review-load.tsv
jq -Rn --argjson agents "$AGENT_LOGINS" --argjson min "$(jq -er .minSample .github/factory-policy.json)" '
  def id: sub("^app/"; "") | sub("\\[bot\\]$"; "");
  def pick($p): sort | .[(length - 1) * $p | floor];
  [inputs | split("\t") | {agent: (.[1] | id | IN($agents[] | id)), n: (.[2] | tonumber)}]
  | group_by(.agent)[] | (map(.n)) as $n
  | {cohort: (if .[0].agent then "agent" else "human" end), prs: ($n | length),
     median: (if ($n | length) >= $min then ($n | pick(0.5)) else "insufficient data" end),
     p90: (if ($n | length) >= $min then ($n | pick(0.9)) else "insufficient data" end)}' review-load.tsv
```

It costs one API call per PR, so on a busy repository give it a token whose rate limit covers the window. Month 1 compares agent PRs with the agent-PR number. If there were no agent PRs yet, record that number as unavailable and take it from the first 30 merged agent PRs, dated.

Raw material for correction classes. Review comments from the last 30 days are enough to find classes: inline comments live under `pulls/comments`, and conversation comments under `issues/comments`, so pull both if your team uses both. Keep only people with write access outside `AGENT_LOGINS`, as the corrections loop does. The rules-directory pattern matches any tool's `.<tool>/rules/` folder:

```bash
since=$(date -u -d '30 days ago' +%Y-%m-%dT%H:%M:%SZ)
gh api --paginate "repos/{owner}/{repo}/pulls/comments?since=$since&per_page=100" \
  | jq -r --argjson agents "$AGENT_LOGINS" '.[]
      | select((.author_association | IN("OWNER", "MEMBER", "COLLABORATOR")) and (.user.login | IN($agents[]) | not))
      | [(.pull_request_url | split("/") | last), .user.login, (.body | gsub("\\s+"; " ") | .[0:200])] | @tsv' \
  > review-comments.tsv
cut -f1 review-comments.tsv | sort | uniq -c | sort -rn | head
git log --since="90 days ago" --format='%h %s' | grep -iE 'revert|address review|follow-?up|fix (lint|types|tests)'
git grep -nIiE 'workaround|hack|for now|temporar|TODO|FIXME|XXX' -- src
git grep -cIE 'eslint-disable|@ts-ignore|@ts-expect-error|as any' -- src
git ls-files | grep -iE '(^|/)(agents|claude)\.md$|^\.[^/]+/rules/|copilot-instructions\.md$' | xargs wc -l
```

Give `review-comments.tsv`, the revert PRs in `merged-prs.json` and the grep output to an agent and ask for mistake classes, each with its occurrences and their links; `software-factory-corrections` does this in its `backfill` mode, and keeps doing it after each review and in a weekly sweep. An occurrence is one mistake seen once: one class on one PR, or in one session. A review body, its inline comments, a follow-up fix and a revert that all describe the same mistake on the same PR are one occurrence with several links, never several. Keep the result as a ledger, for example `docs/factory/corrections.tsv` with the columns `date, class, occurrence, examples, status, enforcer`: one row per occurrence, keyed by an ID such as `pr-123/raw-timers`, with every link that reports it in `examples`. A class's count is its number of rows. Every line in an existing AGENTS.md or rules file is a past correction in disguise, so add those too, keyed by file and line. A young repository may have fewer than five classes, or none that has repeated yet; record what exists and add classes as corrections happen. With none, the first check encodes an invariant a human chooses instead (see "Day 1" under "Phased rollout"). The ledger drives sections (c), (e) and (h).

Dead code and duplicate patterns: `npx knip` for TypeScript, `vulture` for Python, `deadcode ./...` (from `golang.org/x/tools/cmd/deadcode`) or staticcheck's unused check for Go.

#### Score the repo

Collect the evidence above before scoring. `software-factory-setup` uses the same rubric. Score each dimension:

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

### (b) Architecture that constrains

The codebase is the first and widest layer. Eliminate mistakes with architecture before reaching for any check: one owner per state, one supported way per concern, hidden internals, a single source of truth, and deletion of old ways and dead code an agent would copy. With pstack (if installed), `correct` applies this order and `architect` lays out types, signatures and modules before code.

#### One supported way per concern

List the concerns agents touch most: data fetching, state, subscriptions, scheduling, IPC or RPC, persistence, errors, logging, feature flags, styling. Name one supported way for each. Put anything that needs nuance behind a small API in one place, and ban the raw primitive everywhere else.

React's useEffect is the classic case. It requires a lot of nuance to use well, and agents are not good at using it. So ban it in product code and allow it only inside a small framework layer the team owns. That layer's value is its constraints and lint rules, each of which encodes a lesson learned about the platform. Once the ban is in place, the problem is categorically eliminated, and nobody needs to catch it in code review again.

A sketch of the pattern. The nuanced primitive lives in `src/framework/`, and product code imports the wrapper.

`src/framework/subscription.ts`:

```ts
import { useSyncExternalStore } from 'react';

export interface Source<T> {
  subscribe: (onChange: () => void) => () => void;
  getSnapshot: () => T;
}

export function createSource<T>(initial: T): Source<T> & { set: (next: T) => void } {
  let value = initial;
  const listeners = new Set<() => void>();
  return {
    subscribe: (onChange) => {
      listeners.add(onChange);
      return () => {
        listeners.delete(onChange);
      };
    },
    getSnapshot: () => value,
    set: (next) => {
      value = next;
      listeners.forEach((listener) => listener());
    },
  };
}

export function useSubscription<T>(source: Source<T>): T {
  return useSyncExternalStore(source.subscribe, source.getSnapshot);
}
```

Product code now has one way to read external state, with no effect and no cleanup to forget:

```tsx
const status = useSubscription(connectionStatus);
```

#### Directory structure as context

Directory names tell an agent where code runs. Put the code for each runtime in its own top-level directory, and forbid imports across the line with a dependency-graph analyzer and lint rules. In an Electron app, that means two directories named for the processes, `src/electron-main/` and `src/electron-renderer/`, with imports between them banned. Without the split, agents import main-process code into the renderer, which moves Node work onto the UI thread and causes long tasks and jank. With it, the convention is obvious from the path, and the dependency check makes the wrong import impossible to merge. These are simple rules to set up, and each one is one less thing to review.

Apply the same idea to whatever split matters in your stack: `server/` and `client/` in a web app, `domain/` and `infra/` in a backend, `internal/` in Go.

dependency-cruiser resolves real files, including tsconfig path aliases, so it catches imports that string matching misses. `.dependency-cruiser.cjs`:

```js
module.exports = {
  forbidden: [
    {
      name: 'renderer-imports-main',
      severity: 'error',
      comment:
        'Renderer code must not import main-process code; it moves Node work onto the UI thread. ' +
        'Call the typed IPC client in src/shared/ipc instead.',
      from: { path: '^src/electron-renderer/' },
      to: { path: '^src/electron-main/' },
    },
    {
      name: 'main-imports-renderer',
      severity: 'error',
      comment: 'Main-process code must not import renderer code. Move shared logic to src/shared.',
      from: { path: '^src/electron-main/' },
      to: { path: '^src/electron-renderer/' },
    },
    {
      name: 'shared-imports-process-code',
      severity: 'error',
      comment: 'src/shared runs in both processes. It may only import other shared code.',
      from: { path: '^src/shared/' },
      to: { path: '^src/electron-(main|renderer)/' },
    },
    {
      name: 'no-circular',
      severity: 'error',
      comment: 'Break the cycle by moving the shared piece into a module both sides import.',
      from: {},
      to: { circular: true },
    },
  ],
  options: {
    doNotFollow: { path: 'node_modules' },
    tsConfig: { fileName: 'tsconfig.json' },
    tsPreCompilationDeps: true,
  },
};
```

Run it with a reporter that prints each rule's `comment`, so the agent reads the fix:

```bash
npx depcruise src --config .dependency-cruiser.cjs --output-type err-long
```

If the boundary already has violations, record them once and fail only on new ones. The baseline file goes under the same ownership rules as the lint baselines in section (k):

```bash
npx depcruise-baseline src --config .dependency-cruiser.cjs
npx depcruise src --config .dependency-cruiser.cjs --ignore-known --output-type err-long
```

ESLint's `no-restricted-imports` is a faster first layer with editor feedback. It matches the import string, not the resolved file, so treat it as a convenience and the graph check as the gate. Section (c) shows it in the full config. If you would rather keep boundary rules inside ESLint, eslint-plugin-boundaries defines element types by folder pattern and declares which types may import which, using a module resolver for the real file paths.

Python, with import-linter in `pyproject.toml` (run `lint-imports`). import-linter prints the contract name on failure, so put the fix in the name:

```toml
[tool.importlinter]
root_package = "myapp"

[[tool.importlinter.contracts]]
name = "HTTP handlers do not touch myapp.db; call myapp.services instead"
type = "forbidden"
source_modules = ["myapp.api"]
forbidden_modules = ["myapp.db"]

[[tool.importlinter.contracts]]
name = "Layers import downward only: api, then services, then domain"
type = "layers"
layers = ["myapp.api", "myapp.services", "myapp.domain"]
```

Go: the compiler already enforces one boundary. A package under `internal/` can only be imported from code rooted at the parent of that `internal/` directory, so use it as free directory-as-context. For rules inside a module, use depguard through golangci-lint (the full `.golangci.yml` is in section c):

```yaml
depguard:
  rules:
    handlers:
      files:
        - "**/internal/http/**"
      deny:
        - pkg: "example.com/app/internal/db"
          desc: "Handlers must not query the database. Call a method on service.Store."
```

#### Delete the patterns you do not want copied

Agents copy what looks established, so dead code is not harmless. Migrate the callers, then delete the legacy API.

1. Run a dead-code finder (knip, vulture, deadcode) and delete what it finds, in small PRs.
2. Finish or revert half-done migrations. Two live ways to do one job is the worst case, because agents will pick either.
3. Delete commented-out code and stale examples in docs.
4. If you cannot delete a legacy module yet, fence it: a dependency rule that forbids new importers, with the current importers baselined. A fence is a new check, so in the suite `software-factory-garden` proposes it and `software-factory-corrections` lands it.

#### Fix the clash, not the symptom

When agents keep reaching for the same workaround, look for the mismatch they are patching. Imperative timers are a common case: agents reach for setTimeout, requestAnimationFrame and requestIdleCallback as quick fixes. Usually the timers patch over an architecture clash, such as an imperative host API meeting a declarative framework like React. The clash makes both the app and the agents worse. Timers created and destroyed in bulk cause frequent major garbage collection, which shows up as lag and jank. Each timer is also a pattern the next agent copies, until the whole app's performance suffers.

Ban the workaround so it stops spreading (section c). Then add a boundary that makes the right thing easy, such as the `createSource` adapter above, which turns imperative events into state React can read declaratively.

### (c) Lint rules that name the fix

When a correction becomes a lint rule, the error message is the fix. A good message points the agent at the root cause, so it fixes the real problem rather than patching around it. Prevent new occurrences first, then clean up the old ones. Prove each check fails on a real past mistake, run the same command locally and in CI, and allow exceptions only inline, with a reason, an expiry and human approval. With pstack (if installed), `correct` drafts and proves these rules and `no-comments` cleans justification comments out of each diff; without it, use the configs below.

A message that works for an agent has four parts. It says what is banned, why in one clause, what to use instead (with the import path), and where to add a capability if the replacement does not fit, for example "add it to src/framework with a test". It never suggests disabling the rule.

#### Ban risky APIs with built-in rules

`eslint.config.js` (ESLint 9 flat config with typescript-eslint). One gotcha shapes the layout: when two config objects match the same file, the later object replaces a rule's options instead of merging them. So all `no-restricted-imports` options for one set of files live in one object.

```js
import tseslint from 'typescript-eslint';
import noUseEffect from './eslint-rules/no-use-effect.js';
import noComments from './eslint-rules/no-comments.js';

const effectMessage =
  'useEffect is banned in product code. Derive values during render, handle user actions in event handlers, ' +
  'fetch with useQuery from src/framework/data, and read external state with useSubscription from src/framework/subscription. ' +
  'If none fit, add a named hook to src/framework with a test.';

const timerMessage =
  'Timers in product code hide ordering and state bugs and add garbage-collection churn. ' +
  'React to the event that changes the state, derive the value during render, or use scheduleAfterCommit from src/framework/schedule. ' +
  'If none fit, add the capability to src/framework with a test.';

const TIMERS = 'setTimeout|setInterval|requestAnimationFrame|requestIdleCallback';

const reactEffectBan = {
  name: 'react',
  importNames: ['useEffect', 'useLayoutEffect'],
  message: effectMessage,
};

export default [
  ...tseslint.configs.recommended,
  { linterOptions: { reportUnusedDisableDirectives: 'error' } },
  {
    files: ['src/**/*.{ts,tsx}'],
    ignores: ['src/framework/**'],
    plugins: { local: { rules: { 'no-use-effect': noUseEffect, 'no-comments': noComments } } },
    rules: {
      'no-restricted-imports': ['error', { paths: [reactEffectBan] }],
      'no-restricted-syntax': [
        'error',
        { selector: "MemberExpression[object.name='React'][property.name=/^use(Layout)?Effect$/]", message: effectMessage },
        { selector: `CallExpression[callee.name=/^(${TIMERS})$/]`, message: timerMessage },
        {
          selector: `CallExpression[callee.object.name=/^(window|globalThis|self)$/][callee.property.name=/^(${TIMERS})$/]`,
          message: timerMessage,
        },
        {
          selector: "JSXAttribute[name.name='dangerouslySetInnerHTML']",
          message: 'Render text, or use <SafeHtml> from src/framework/html, which sanitizes.',
        },
      ],
      '@typescript-eslint/no-explicit-any': 'error',
      '@typescript-eslint/no-non-null-assertion': 'error',
      '@typescript-eslint/ban-ts-comment': [
        'error',
        { 'ts-expect-error': 'allow-with-description', minimumDescriptionLength: 10 },
      ],
      'local/no-comments': 'error',
    },
  },
  {
    files: ['src/electron-renderer/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        {
          paths: [reactEffectBan],
          patterns: [
            {
              group: ['**/electron-main/**'],
              message: 'Renderer code must not import main-process code. Use the IPC client in src/shared/ipc.',
            },
          ],
        },
      ],
    },
  },
];
```

`src/framework/` is the one place the raw primitives are allowed. Ban timers, like every other rule here, only if your corrections ledger says agents misuse them.

#### A custom rule when the right fix depends on context

A built-in rule gives one message for every case. A small custom rule can look at what the effect does and name the matching replacement. The ban stays total; the text check only picks which fix to suggest, so a wrong guess costs a less precise hint, not a missed violation. If you turn on `local/no-use-effect`, drop the useEffect entries from `no-restricted-imports` and `no-restricted-syntax` so agents see one message, not two.

`eslint-rules/no-use-effect.js`:

```js
const EFFECT = /^use(Layout)?Effect$/;

const HINTS = [
  ['fetching', /\bfetch\(|\baxios\b|\.then\(|\bawait\b/],
  ['subscribing', /\.(addEventListener|subscribe|on)\(/],
  ['copyingState', /\bset[A-Z]\w*\(/],
];

function isEffectCall(callee) {
  if (callee.type === 'Identifier') return EFFECT.test(callee.name);
  return (
    callee.type === 'MemberExpression' &&
    !callee.computed &&
    callee.object.type === 'Identifier' &&
    callee.object.name === 'React' &&
    EFFECT.test(callee.property.name)
  );
}

export default {
  meta: {
    type: 'problem',
    docs: { description: 'Ban useEffect in product code and name the replacement for this effect' },
    schema: [],
    messages: {
      fetching: 'Data fetching in useEffect races and double-fires. Use useQuery from src/framework/data.',
      subscribing:
        'Subscribing in useEffect leaks or tears. Wrap the source with createSource and read it with useSubscription from src/framework/subscription.',
      copyingState:
        'This effect copies a value into state. Compute it during render (or with useMemo) and delete the extra state.',
      other:
        'useEffect is banned in product code. If this responds to a user action, move it into the event handler. Otherwise add a named hook to src/framework with a test and call that.',
    },
  },
  create(context) {
    return {
      CallExpression(node) {
        if (!isEffectCall(node.callee)) return;
        const body = node.arguments[0] ? context.sourceCode.getText(node.arguments[0]) : '';
        const messageId = HINTS.find(([, pattern]) => pattern.test(body))?.[0] ?? 'other';
        context.report({ node, messageId });
      },
    };
  },
};
```

#### Comment policy

Ban about 99% of comments, for four reasons. Comments go stale easily. People rarely bother to read them. They give an agent an escape hatch: a place to justify not doing the right thing because the right thing is hard. And they are not enforceable. The typical failure: an agent ships a quick fix with a comment explaining why the quick fix is justified, the next agent copies both, and the workaround spreads.

The 1% that survives is what machines read. Ban comments in product code except machine-read directives, with a custom rule and a ratchet for existing comments. Before review, clean every agent diff: delete comments that justify workarounds and fix the cause instead, and for constraint comments such as "do not remove", offer an encoding (type, runtime check, test or lint) before deleting them. `no-comments` from pstack (if installed) does this pass; without it, list the comments the diff adds and handle each one by hand. `software-factory-pr-gates` runs this pass before each push, and `software-factory-garden` burns down the ratchet on existing comments.

`eslint-rules/no-comments.js`:

```js
const ALLOWED = [
  /^\s*eslint-disable(-next-line|-line)?\s.*\s--\s+\S/,
  /^\s*eslint-enable\b/,
  /^\s*@ts-expect-error\b/,
  /^\/\s*<reference\s/,
  /^!/,
  /@license\b/,
];

export default {
  meta: {
    type: 'suggestion',
    docs: { description: 'Ban comments in product code except machine-read directives' },
    schema: [],
    messages: {
      noComment:
        'Comments are banned in product code. If this justifies a workaround, fix the root cause instead. ' +
        'If it states a rule ("do not remove", "must run first"), encode it as a type, test or lint rule. ' +
        'If it explains what the code does, rename or extract until the code says it.',
    },
  },
  create(context) {
    return {
      Program() {
        for (const comment of context.sourceCode.getAllComments()) {
          if (comment.type === 'Shebang') continue;
          if (ALLOWED.some((pattern) => pattern.test(comment.value))) continue;
          context.report({ loc: comment.loc, messageId: 'noComment' });
        }
      },
    };
  },
};
```

The allowlist admits lint disables that carry a `-- reason`, `@ts-expect-error` (which `ban-ts-comment` forces to carry a description), triple-slash references and license headers. Add a tool pragma only when a tool needs it; each pattern is an escape hatch. If you publish a library with documented public APIs, scope the rule to application code rather than widening the allowlist.

Python: ruff has no rule that bans all comments, but `ERA001` (commented-out code), `PGH003` and `PGH004` (blanket ignores) and `FIX001` to `FIX004` (FIXME, TODO, XXX, HACK) cover the worst cases. For a full ban, count comments with the standard library and feed the ratchet below. `scripts/py_comments.py`:

```python
import sys
import tokenize

ALLOWED = ("#!", "# -*-", "# noqa:", "# type: ignore[", "# pragma: no cover")

for path in sys.argv[1:]:
    with open(path, "rb") as source:
        for token in tokenize.tokenize(source.readline):
            if token.type == tokenize.COMMENT and not token.string.startswith(ALLOWED):
                print(f"{path}\tno-comments")
```

Go: the same policy fits application code under `cmd/` and `internal/`. Go convention expects doc comments on exported library APIs, so scope the policy rather than fight the convention there.

#### Ratchets: block new violations, burn down old ones

Start with a lint rule that prevents new occurrences of an anti-pattern, then clean up the old occurrences. When a pattern is already common, the rule fails only on additions. That is a ratchet: counts can go down, never up. `software-factory-corrections` lands the rule and its baseline; `software-factory-garden` burns the baseline down.

Option 1, ESLint only: ESLint 9.24 and later has bulk suppressions built in. Check `npx eslint --help` for the exact flags in your version.

```bash
npx eslint . --suppress-rule local/no-comments
npx eslint .
npx eslint . --prune-suppressions
```

The first command records current violations of one rule in `eslint-suppressions.json`. The second fails only on violations above the recorded counts. The third lowers the counts after a cleanup.

Option 2, any linter: a ratchet that counts violations per file and rule and never lets a count grow. It reads `file<TAB>rule` lines on stdin, so any tool with JSON output can feed it. `--init` writes a baseline from the current counts; land it in a guardrail-only PR, described below. The default mode fails on any increase, and also fails when counts have dropped so the lower baseline gets committed, which keeps the baseline equal to the real counts. `--update` only ever lowers counts.

`scripts/ratchet.mjs` (no dependencies):

```js
import { existsSync, mkdirSync, readFileSync, writeFileSync } from 'node:fs';
import { dirname } from 'node:path';

const [baselinePath, mode = '--check'] = process.argv.slice(2);
if (!baselinePath || !['--check', '--init', '--update'].includes(mode)) {
  console.error('usage: <"file<TAB>rule" lines on stdin> | node scripts/ratchet.mjs <baseline.tsv> [--check|--init|--update]');
  process.exit(2);
}

const parse = (text, add) => {
  const counts = new Map();
  for (const line of text.split('\n')) if (line.trim()) add(counts, line.split('\t'));
  return counts;
};

const current = parse(readFileSync(0, 'utf8'), (counts, [file, rule]) => {
  const key = `${file}\t${rule}`;
  counts.set(key, (counts.get(key) ?? 0) + 1);
});

const baseline = existsSync(baselinePath)
  ? parse(readFileSync(baselinePath, 'utf8'), (counts, [count, file, rule]) => {
      counts.set(`${file}\t${rule}`, Number(count));
    })
  : new Map();

const save = (counts) => {
  const rows = [...counts]
    .filter(([, n]) => n > 0)
    .sort(([a], [b]) => a.localeCompare(b))
    .map(([key, n]) => `${n}\t${key}`);
  mkdirSync(dirname(baselinePath), { recursive: true });
  writeFileSync(baselinePath, rows.length ? `${rows.join('\n')}\n` : '');
};

if (mode === '--init') {
  save(current);
  console.log(`baseline written to ${baselinePath}`);
  process.exit(0);
}

const grew = [];
const shrank = [];
for (const key of new Set([...current.keys(), ...baseline.keys()])) {
  const now = current.get(key) ?? 0;
  const allowed = baseline.get(key) ?? 0;
  if (now > allowed) grew.push(`${key.replace('\t', '  ')}  ${allowed} -> ${now}`);
  if (now < allowed) shrank.push(key);
}

if (mode === '--update' && shrank.length) {
  save(new Map([...baseline].map(([key, n]) => [key, Math.min(n, current.get(key) ?? 0)])));
  console.log(`lowered ${shrank.length} baseline entries`);
}

if (grew.length) {
  console.error(`New violations. Fix them; never raise the baseline.\n${grew.join('\n')}`);
  process.exit(1);
}
if (mode === '--check' && shrank.length) {
  console.error(`${shrank.length} file/rule pairs improved. Run with --update and commit the lower baseline.`);
  process.exit(1);
}
console.log('ratchet ok');
```

`scripts/lint.sh` wires it to ESLint. ESLint exits 1 for lint errors and 2 when it cannot run, so a crash is never mistaken for a clean ratchet. Run `--init` on a tree with no parse errors.

```bash
#!/usr/bin/env bash
set -uo pipefail

mkdir -p reports
rm -f reports/eslint.json
npx eslint . --format json --output-file reports/eslint.json
status=$?
if [ "$status" -gt 1 ]; then
  echo "ESLint did not run cleanly (exit $status). Fix the config or the parse error first." >&2
  exit "$status"
fi

jq -r --arg root "$PWD/" '
  .[] | .filePath as $file | .messages[]
  | select(.severity == 2)
  | [($file | ltrimstr($root)), (.ruleId // "parse-error")] | @tsv
' reports/eslint.json | node scripts/ratchet.mjs .ratchet/eslint.tsv "$@"
```

The same script ratchets other tools:

```bash
npx tsc --noEmit --pretty false \
  | grep -oE '^[^(]+\([0-9]+,[0-9]+\): error TS[0-9]+' \
  | awk -F'[(]|: error ' '{ print $1 "\t" $3 }' \
  | node scripts/ratchet.mjs .ratchet/tsc.tsv

ruff check --exit-zero --output-format json . \
  | jq -r --arg root "$PWD/" '.[] | [(.filename | ltrimstr($root)), (.code // "syntax-error")] | @tsv' \
  | node scripts/ratchet.mjs .ratchet/ruff.tsv

git ls-files '*.py' | xargs python3 scripts/py_comments.py | node scripts/ratchet.mjs .ratchet/comments.tsv
```

The first pipeline lets you turn on a stricter TypeScript flag today and fail only on new type errors. Go has a diff-based version built in: `golangci-lint run --new-from-rev=origin/main` reports only issues in new code. If your CI image has no Node, port the ratchet to Python; it is about 40 lines.

Guard the baselines. In an ordinary PR they only shrink. Counts may rise in one case: a guardrail-only PR, which changes nothing but guardrail files (lint and type config, rule sources, baselines, scripts, CI, package manifests, the instruction file). That is how a first baseline, a new rule or a stricter setting lands. Such a PR changes no product code, so the counts it records are exactly what the new rule finds on the base revision's code; the ratchet's own check in `check` proves the baseline equals those counts, and CODEOWNERS (section k) puts a human on it. Renames that git detects keep their counts under the new path. `scripts/ratchet-guard.mjs`:

```js
import { execFileSync } from 'node:child_process';
import { existsSync, readdirSync, readFileSync } from 'node:fs';

const base = process.argv[2] ?? 'origin/main';
const GUARDRAILS =
  /^(\.github\/|\.agents\/skills\/|\.ratchet\/|\.dependency-cruiser|eslint\.config\.js$|eslint-rules\/|eslint-suppressions\.json$|scripts\/|tsconfig[^/]*\.json$|AGENTS\.md$)|(^|\/)package(-lock)?\.json$/;

const git = (...args) => execFileSync('git', args, { encoding: 'utf8' });
const lines = (text) => text.split('\n').filter(Boolean);
const parse = (text) =>
  new Map(
    lines(text).map((line) => {
      const [count, file, rule] = line.split('\t');
      return [`${file}\t${rule}`, Number(count)];
    }),
  );

git('rev-parse', '--verify', `${base}^{commit}`);
const range = `${base}...HEAD`;
const changed = lines(git('diff', '--name-only', '--no-renames', range));
const renamed = new Map(
  lines(git('diff', '--name-status', '--find-renames', range))
    .filter((line) => line.startsWith('R'))
    .map((line) => line.split('\t').slice(1)),
);
const guardrailOnly = changed.every((path) => GUARDRAILS.test(path));

let raised = 0;
for (const name of existsSync('.ratchet') ? readdirSync('.ratchet') : []) {
  if (!name.endsWith('.tsv')) continue;
  const path = `.ratchet/${name}`;
  const onBase = git('ls-tree', '--name-only', base, '--', path).trim() !== '';
  const allowed = new Map();
  for (const [key, count] of parse(onBase ? git('show', `${base}:${path}`) : '')) {
    const [file, rule] = key.split('\t');
    allowed.set(`${renamed.get(file) ?? file}\t${rule}`, count);
  }
  for (const [key, count] of parse(readFileSync(path, 'utf8'))) {
    if (guardrailOnly || count <= (allowed.get(key) ?? 0)) continue;
    console.error(`${path}: ${key.replace('\t', ' ')} raised from ${allowed.get(key) ?? 0} to ${count}`);
    raised += 1;
  }
}

if (raised) {
  console.error(
    'Baselines only shrink. Fix the new violations. A first baseline, a new rule or a stricter setting ' +
      "lands in a PR that changes only guardrail files, so its counts are the base revision's.",
  );
  process.exit(1);
}
console.log(guardrailOnly ? 'ratchet guard ok: guardrail-only PR, counts re-measured for code-owner review' : 'ratchet guard ok');
```

A git error (an unknown base, a failed `git show`) throws, so the guard fails instead of passing. If git does not see a move as a rename because the file also changed a lot, move it in its own PR first, or fix the violations. Keep the guardrail pattern in step with CODEOWNERS and the high-risk list in section (k). ESLint's bulk suppressions file has no count guard here; its place on the high-risk list and in CODEOWNERS sends every change to it to a person.

#### Exceptions

Exceptions live inline, with a reason, an expiry and human approval. One way to make that mechanical:

Format: `// eslint-disable-next-line local/no-use-effect -- until 2027-01-31: vendor chart needs a DOM measurement, see #123`

`scripts/exceptions.sh` fails on any exception without an expiry or past it:

```bash
#!/usr/bin/env bash
set -euo pipefail

today=$(date -u +%F)
status=0
while IFS= read -r hit; do
  expiry=$(grep -oE 'until [0-9]{4}-[0-9]{2}-[0-9]{2}' <<<"$hit" | cut -d' ' -f2 || true)
  if [ -z "$expiry" ]; then
    echo "Exception without an expiry: $hit"
    status=1
  elif [[ "$expiry" < "$today" ]]; then
    echo "Expired exception: $hit"
    status=1
  fi
done < <(git grep -nE 'eslint-disable|@ts-expect-error' -- src || true)
exit "$status"
```

Approval is enforced by the merge gate in section (k), a required check. Any PR whose diff adds an exception (`eslint-disable`, `@ts-expect-error`, `@ts-ignore`, `noqa`, `type: ignore` or `nolint`) fails it until a human other than the author approves the current head commit. A valid reason and expiry do not change that; they only keep `scripts/exceptions.sh` green. An agent PR that adds an exception never auto-merges. An expired exception turns `check` red on main, so `software-factory-garden` lists the ones expiring within two weeks, fixes their causes or hands them to a human, and never extends a date itself.

#### What to ban first

Ban what your corrections ledger says agents get wrong, not a generic list. In a React codebase the usual first targets are useEffect, imperative timers and imports across a process boundary. Common candidates across stacks:

| Concern | TypeScript and React | Python | Go |
|---|---|---|---|
| Effects and sleeping | useEffect, timers (above) | `time.sleep` in app code (ruff `TID251` banned-api) | `time.Sleep` outside tests (forbidigo) |
| Raw I/O outside the data layer | `fetch` or `axios` outside `src/framework/data` | `requests` outside one client module (`TID251`) | `net/http` clients outside one package (depguard) |
| Type escape hatches | `any`, `!`, unchecked `as` (typescript-eslint) | `Any`, blanket `type: ignore` (`PGH003`) | `any` in domain types (review, or a custom analyzer) |
| Unsafe HTML or shell | `dangerouslySetInnerHTML` (above) | `subprocess` with `shell=True` (ruff `S602`) | shelling out with user input (gosec) |

Python, in `pyproject.toml`. `TID251` reports the configured message, so name the fix there:

```toml
[tool.ruff.lint]
extend-select = ["TID251", "ERA001", "PGH003", "PGH004", "S602"]

[tool.ruff.lint.flake8-tidy-imports.banned-api]
"time.sleep".msg = "Do not sleep to wait for state. Wait on the event, or use myapp.testing.wait_for in tests."
"requests".msg = "Use myapp.http.client. It sets timeouts, retries and auth in one place."
```

Go, in `.golangci.yml` (golangci-lint v2 format):

```yaml
version: "2"
linters:
  enable:
    - depguard
    - forbidigo
  settings:
    depguard:
      rules:
        handlers:
          files:
            - "**/internal/http/**"
          deny:
            - pkg: "example.com/app/internal/db"
              desc: "Handlers must not query the database. Call a method on service.Store."
    forbidigo:
      forbid:
        - pattern: ^time\.Sleep$
          msg: "Do not sleep to wait for state. Select on a channel or the caller's context; inject a clock in tests."
  exclusions:
    rules:
      - path: _test\.go
        linters:
          - forbidigo
```

### (d) Types and tests

Type systems, compilers and tests are the deterministic layer just below the codebase itself. Enforce with types before lint, then test behavior. Model the domain so that illegal states cannot be written down, and test through the surfaces that users and callers see. With pstack (if installed), `architect` writes the types and signatures before code, and its principles cover type-system discipline, domain modeling and testing behavior rather than implementation.

#### Make illegal states unrepresentable

Start with strict compiler settings. In `tsconfig.json`:

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "noPropertyAccessFromIndexSignature": true
  }
}
```

On a large codebase, turn a flag on and ratchet the resulting errors (section c) instead of waiting for a cleanup that never comes.

Then model states as tagged unions instead of loose booleans. Four booleans allow sixteen combinations, most of them nonsense, and an agent will happily write code for the nonsense ones.

```ts
type ChatState =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'streaming'; messages: Message[]; partial: string }
  | { status: 'ready'; messages: Message[] }
  | { status: 'failed'; error: ChatError };

export function assertNever(value: never): never {
  throw new Error(`Unhandled state: ${JSON.stringify(value)}`);
}

function title(state: ChatState): string {
  switch (state.status) {
    case 'idle':
      return 'New chat';
    case 'loading':
      return 'Loading';
    case 'streaming':
    case 'ready':
      return `${state.messages.length} messages`;
    case 'failed':
      return state.error.summary;
    default:
      return assertNever(state);
  }
}
```

Adding a sixth state now breaks the build at every switch that forgets it. Other cheap wins:

- Branded IDs, so a `ChatId` cannot be passed where a `UserId` is expected: `type ChatId = string & { readonly __brand: 'ChatId' }`.
- Parse at the boundaries (IPC, HTTP, storage) and trust types inside:

```ts
import { z } from 'zod';

const ChatSummary = z.object({ id: z.string(), title: z.string(), pinned: z.boolean() });
export type ChatSummary = z.infer<typeof ChatSummary>;

export function parseChatList(raw: unknown): ChatSummary[] {
  return z.array(ChatSummary).parse(raw);
}
```

Python: run pyright in strict mode or `mypy --strict`. Use `Literal`, frozen dataclasses or `TypedDict` for states, `typing.assert_never` (Python 3.11 and later) for exhaustive matches, `NewType` for IDs, and pydantic or similar at the boundaries. Go: use named types for IDs and enums, constructors that validate, unexported fields so invalid values cannot be built from outside the package, and the `exhaustive` linter for switches over enum-like constants.

#### Test behavior, not implementation

Test through the surface a user or caller sees: rendered UI by role and accessible name, HTTP responses, CLI output, files on disk. A test that asserts internal calls passes while the feature is broken and fails on every refactor, which teaches agents to edit tests instead of code.

```tsx
import { render, screen, within } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

test('a pinned chat stays pinned after the app reloads', async () => {
  const storage = createMemoryStorage();
  const user = userEvent.setup();

  const first = render(<App storage={storage} />);
  await user.click(screen.getByRole('button', { name: 'Pin Trip plan' }));
  first.unmount();

  render(<App storage={storage} />);
  const pinned = screen.getByRole('list', { name: 'Pinned' });
  expect(within(pinned).getByText('Trip plan')).toBeVisible();
});
```

The implementation-coupled version would assert `expect(pinStore.setPinned).toHaveBeenCalledWith('chat-1', true)`. It proves nothing about what the user sees.

Mock only at production boundaries: payment providers, third-party APIs, the clock. The same rule governs verification evidence in section (f).

For pure logic, add property-based tests. They are cheap, and they often find the case nobody thought to write. This one checks a virtualized list's visible range. For an algorithm like this, a proof in Lean can establish the property for every input size (section g); a property test is a cheaper first step for the same class of bug.

```ts
import fc from 'fast-check';
import { visibleRange } from './virtual';

const sum = (values: number[]) => values.reduce((total, value) => total + value, 0);

test('the visible rows always cover the viewport', () => {
  fc.assert(
    fc.property(
      fc.array(fc.integer({ min: 1, max: 400 }), { minLength: 1, maxLength: 500 }),
      fc.nat({ max: 100_000 }),
      fc.integer({ min: 1, max: 2_000 }),
      (heights, rawScroll, viewport) => {
        const total = sum(heights);
        const scrollTop = Math.min(rawScroll, Math.max(0, total - viewport));
        const { start, end } = visibleRange(heights, scrollTop, viewport);
        expect(sum(heights.slice(0, start))).toBeLessThanOrEqual(scrollTop);
        expect(sum(heights.slice(0, end))).toBeGreaterThanOrEqual(Math.min(total, scrollTop + viewport));
      },
    ),
  );
});
```

Python has Hypothesis. Go has `testing/quick` in the standard library and `pgregory.net/rapid`.

### (e) Rules files: a short AGENTS.md with a rule table

Prose is the last and smallest layer, reserved for things that require judgment. A correction becomes a check, not another line in a rules file or AGENTS.md. Prose fails in two ways. Agents use Markdown, rules and skills included, to write down their justifications for not doing the right thing. And agents over-rotate: they treat a small, one-off correction as a hard rule that can never be broken again, and apply it everywhere. If the fix is structural, use only the structural fix; the instruction is the symptom. When a lesson needs judgment and cannot be encoded, make the instruction more prominent and add an example of the failure mode.

With pstack (if installed), `no-prose` classifies and prunes agent-facing prose, `correct` keeps the rule table, and `principle-encode-lessons-in-structure` states the rule above. Without it, prune by hand as described below. In the suite, `software-factory-corrections` owns the table: it adds a row for each new check and repairs a row whose enforcer is gone. `software-factory-garden` prunes on a schedule: it deletes rows whose mistake can no longer happen and prose the table has absorbed, and hands anything that needs a new or repaired check to corrections.

What belongs in prose and what does not:

| Keep in prose | Keep out of prose |
|---|---|
| Judgment that cannot be checked yet: design trade-offs, product taste | Anything a type, lint rule, test or CI check enforces (point to the enforcer instead) |
| The one command to run, and where the skills live | Restatements of what the code already shows, such as the framework name or a folder list an agent can read itself |
| Operational and security guardrails until they are enforced, such as "never deploy" | One-off corrections, which agents over-rotate on |
| The rule table, as an index of enforcers | Justifications for workarounds |
| Pointers to on-demand skills and path-scoped rules | Style a formatter owns |

To prune an existing file, go line by line. Restatement: delete it. Enforceable: write the check, prove it fails on a real violation, delete the line and add a table row. Judgment: keep it, or move it to a skill or a path-scoped rule so it only loads where it applies. Keep operational and security guardrails in prose until real enforcement exists, and keep always-on root files short. To prove that the surviving prose helps, run a blinded ablation eval: three conditions (the full file, domain rules only, a minimal file), three replicates each, a prune rule written down before the runs, and grading by another vendor's model that does not know which condition it is grading.

Keep one file. Write AGENTS.md and point tool-specific files at it, for example a CLAUDE.md that only imports AGENTS.md.

A sample skeleton, under 60 lines on purpose:

```markdown
# AGENTS.md

Rules that can be checked are checked. The table says where. If a check fails, its message names the fix.

## Before you push
- Run `npm run check`. CI runs the same command.
- Do not edit lint config, baselines (`.ratchet/`), CI files or this file to get a green build. Those changes need a human.

## Verify like a user
- Use the `verify-app` skill for any user-visible change. Attach its evidence to the PR (see the PR template).
- Feature names and user vocabulary are in `.agents/skills/verify-app/features/README.md`.

## Rules and their enforcers
| Rule | Enforced by | Fix named in the message |
|---|---|---|
| No useEffect in product code | `local/no-use-effect` (ESLint) | yes |
| No timers in product code | `no-restricted-syntax` (ESLint) | yes |
| Renderer never imports main-process code | dependency-cruiser `renderer-imports-main` | yes |
| No comments except directives | `local/no-comments` + ratchet | yes |
| Chat state is a tagged union | TypeScript (`ChatState`) | compile error |
| Lint exceptions need a reason, an expiry and a human approval | `scripts/exceptions.sh`, `merge-gate` | yes |
| Prefer deleting a code path over adding a flag to it | judgment | |

## Judgment (not enforceable yet)
- Prefer deleting a code path over adding a flag to it.
- Irreversible actions (deploys, force-push, data deletion, messages to users) need a human.

## Where things live
- `src/electron-main`, `src/electron-renderer`, `src/shared`: what runs where. Imports across them are checked.
- `src/framework`: the only place raw React effects and timers are allowed. Add capabilities here, with tests.
```

Keep the table honest. Drop a row once its mistake can no longer happen. When the same correction happens twice for a rule marked "judgment", fix it structurally: change the row to name an enforcer, or delete it once the mistake is impossible.

### (f) A runtime verification skill that drives the app like a user

Code review shrinks to reviewing verification artifacts, so agents need a way to produce them. Runtime verification is the most basic form: give the agent a way to run the code itself and to use the debugging tools human developers use, such as the Chrome DevTools Protocol. Package it as a skill with two parts that carry most of the value.

- **A feature map:** a site map of every feature in the application, from the user's point of view. It gives humans and agents a shared vocabulary, so an agent does not have to guess which feature you mean when you describe it loosely.
- **A custom CLI driver** inside the skill. Agents reuse the same CLI and driver every time, which cuts token usage, and the driver can itself be tested. An agent that writes a fresh browser script for every check spends tokens on it and can make new mistakes each time; a driver with named commands is reviewed and tested once.

With pstack (if installed), `create-verification-skill` generates the skill and `maintain-verification-skill` keeps it current. Without it, follow this section and the verification skill fallback in `software-factory-setup`.

#### Interview the repo first

Answer five questions before writing anything:

| Point | Questions |
|---|---|
| Surface | What does the user touch: a desktop window, web pages, a CLI, an HTTP API? |
| Run | What exact command starts it from a clean checkout? How do you know it is usable, not just started? |
| Drive | How does a program act on it: CDP, Playwright, a pty, HTTP calls? Which handles are stable (roles, accessible names, test IDs)? |
| Observe | Where do results land: the DOM, logs, files, a database, network calls? |
| Isolate | How do runs avoid colliding: a new temp directory and a free port per run, a throwaway account, a separate database? |

#### Layout

Put the skill in your agent tool's project skills directory. The examples use `.agents/skills/verify-app/`; adapt the path to your tool.

```text
.agents/skills/verify-app/
├── SKILL.md                 Launch, Doctor, Drive, Evidence, Cleanup, Helpers
├── features/
│   ├── README.md            index: feature name, what users call it, file
│   ├── chat-composer.md
│   ├── chat-list.md
│   └── settings.md
├── bin/
│   └── verify               entry point: exec npx tsx "$(dirname "$0")/../driver/cli.ts" "$@"
└── driver/
    ├── cli.ts               launch, doctor, shot, restart, smoke, cleanup, feature steps
    ├── features/
    │   └── chat-list.ts     one module per feature file
    └── cli.test.ts          the driver's own tests, run in CI
artifacts/verify/<run-id>/   gitignored; evidence lands here and survives cleanup
.verify/<handle>             gitignored; names the active run's directory, one file per run handle (current by default)
```

#### SKILL.md for the verification skill

The skill has six sections: Launch, Doctor, Drive, Evidence, Cleanup and Helpers. The text inside them is a sample for an Electron app.

```markdown
---
name: verify-app
description: Launch the desktop app from an empty profile, drive it like a user, and capture evidence. Use before opening any PR that changes user-visible behavior.
---

# Verify the app

## Launch
`bin/verify launch` creates a new run: a new temp directory it never reuses, an empty profile inside it, a free CDP port, and `artifacts/verify/<run-id>/`. It returns only when the main window accepts input. It refuses to start while another run is active under the same handle: `VERIFY_HANDLE`, `current` by default. Parallel workers in one checkout each set their own handle, so each gets its own run, profile, port and artifacts directory, and they share only the build. `bin/verify launch <fixture-dir>` starts from a copy of a saved profile instead of an empty one. Teardown is `bin/verify cleanup`.

## Doctor
`bin/verify doctor` is read-only and answers one question: is this instance worth driving? It checks that this run's app is alive, that CDP answers, and that the build SHA in the window matches both the commit at launch and `git rev-parse HEAD`. Each failure prints the fix. Run it before the first drive and after any failure.

## Drive
Find the feature in `features/README.md` using the user's words, then use the commands in its "Driving it" section. Selectors are roles and accessible names, never CSS classes. If a step you need is missing, add it to the driver with a test. Do not script around the driver inline.

## Evidence
Follow the real user path. For each claim in the PR, capture the action and the resulting state with `bin/verify shot <name>`, and record a video for multi-step flows if the driver supports it. Check side effects where they land: the file on disk, the stored record, the network call. Mock only at production boundaries. If a command has a dry-run mode, record what the dry run skipped. Never weaken the journey to make it pass. Every command and its result goes to `commands.jsonl` in the run's artifacts. Commit before you verify: the evidence line names the commit, and only a clean tree counts.

## Cleanup
`bin/verify cleanup` stops only processes it can show belong to this run: the process group launch started, and any process whose command line names this run's profile. It waits until none is left, writes `manifest.json`, and only then deletes the run's directory. If anything survives, it keeps the data and names the processes. It prints the evidence line for the PR: `verified <sha> clean artifacts/verify/<run-id>`. Evidence in `artifacts/verify/` stays.

## Helpers
- `bin/verify launch [fixture-dir]`, `bin/verify doctor`, `bin/verify cleanup`
- `bin/verify restart`: stop the app, wait for it to exit, and start it again on the same profile
- `bin/verify shot <name>`
- `bin/verify smoke`: launch, doctor, one journey per top feature, then cleanup even when a step fails (used by CI)
- `bin/verify <feature> <step> [args]`: see each feature file
```

#### The feature map

`features/README.md`:

```markdown
# Feature map

One file per user-facing feature. Names match the UI. "Users call it" lists the words people actually use.

| Feature | Users call it | File |
|---|---|---|
| Chat composer | the input box, the prompt | chat-composer.md |
| Chat list | the left sidebar, history | chat-list.md |
| Settings | preferences, the gear | settings.md |
```

A feature file uses four headings: "Sub-features", "How to get to it (user POV)", "Driving it with <harness>" and "Gotchas". `features/chat-list.md`:

```markdown
# Chat list

The list of past chats on the left of the main window. Users call it "history" or "the sidebar".

## Sub-features
- Open a chat
- Pin and unpin a chat. Pinned chats appear in a "Pinned" group at the top.
- Rename a chat: double-click the title, or use the row menu
- Delete a chat: row menu, then confirm
- Search chats with the field above the list

## How to get to it (user POV)
Visible on launch at the left edge of the main window. In a narrow window the sidebar collapses; click "Show sidebar" in the top-left corner.

## Driving it with bin/verify
- `bin/verify chat-list seed 5` creates "Chat 1" to "Chat 5" through the UI, not by writing files. A new profile is empty, so seed before any other step.
- `bin/verify chat-list pin "Chat 3"`
- `bin/verify chat-list rename "Chat 3" "Trip plan"`
- `bin/verify chat-list assert-pinned "Trip plan"`
- `bin/verify restart`, then `assert-pinned` again, to prove persistence

## Gotchas
- Pins are written to disk after the next idle tick. Assert persistence only after `bin/verify restart`, which keeps the profile; `bin/verify launch` always starts a new one. Reading the store file proves nothing about what the user sees.
- The list truncates titles at 40 characters. Assert on the accessible name, which is not truncated.
- Search is debounced. The driver's `search` step waits until the result count settles.
```

Start with the top three to five features, and grow the map as features change.

#### The custom CLI driver

A sketch in TypeScript with Playwright attached over CDP. It shows the shape that matters: one command per user-level step, one line of JSON out, errors that name the next command to run, a new directory and port for every run, and cleanup that touches only what it can show launch started. It uses POSIX `ps` and process groups; on Windows, use a job object instead. Run it from the repo root.

`driver/cli.ts`:

```ts
import { execFileSync, spawn } from 'node:child_process';
import { appendFileSync, cpSync, existsSync, mkdirSync, mkdtempSync, readFileSync, rmSync, writeFileSync } from 'node:fs';
import { createServer, type AddressInfo } from 'node:net';
import { tmpdir } from 'node:os';
import { basename, dirname, join } from 'node:path';
import { chromium, type Page } from 'playwright';
import { chatList } from './features/chat-list';

type Run = {
  id: string;
  dir: string;
  profile: string;
  artifacts: string;
  head: string;
  clean: boolean;
  port: number;
  pid: number;
};

const RUNS = join(tmpdir(), 'verify-app');
const HANDLE = process.env.VERIFY_HANDLE || 'current';
const CURRENT = join('.verify', HANDLE);

const git = (...args: string[]) => execFileSync('git', args, { encoding: 'utf8' }).trim();
const sleep = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms));
const save = (run: Run) => writeFileSync(join(run.dir, 'run.json'), JSON.stringify(run));

function current(): Run {
  if (!existsSync(CURRENT)) throw new Error('No active run. Run `bin/verify launch` first.');
  const dir = readFileSync(CURRENT, 'utf8').trim();
  if (dirname(dir) !== RUNS || !basename(dir).startsWith('run-')) {
    throw new Error(`${CURRENT} does not name a run under ${RUNS}. Check it and delete it by hand.`);
  }
  return JSON.parse(readFileSync(join(dir, 'run.json'), 'utf8'));
}

function freePort(): Promise<number> {
  return new Promise((resolve, reject) => {
    const server = createServer();
    server.on('error', reject);
    server.listen(0, '127.0.0.1', () => {
      const { port } = server.address() as AddressInfo;
      server.close(() => resolve(port));
    });
  });
}

function ours(run: Run): number[] {
  return execFileSync('ps', ['-A', '-ww', '-o', 'pid=,args='], { encoding: 'utf8' })
    .split('\n')
    .filter((line) => line.includes(`--user-data-dir=${run.profile}`))
    .map((line) => Number.parseInt(line, 10));
}

function signal(pid: number, name: NodeJS.Signals) {
  try {
    process.kill(pid, name);
  } catch (error) {
    if ((error as NodeJS.ErrnoException).code !== 'ESRCH') throw error;
  }
}

async function stop(run: Run): Promise<boolean> {
  for (const name of ['SIGTERM', 'SIGKILL'] as const) {
    const pids = ours(run);
    if (pids.length === 0) return true;
    if (run.pid > 0 && pids.includes(run.pid)) signal(-run.pid, name);
    pids.forEach((pid) => signal(pid, name));
    for (let waited = 0; waited < 10_000 && ours(run).length > 0; waited += 250) await sleep(250);
  }
  return ours(run).length === 0;
}

async function withPage<T>(run: Run, fn: (page: Page) => Promise<T>): Promise<T> {
  const browser = await chromium.connectOverCDP(`http://127.0.0.1:${run.port}`);
  try {
    const page = browser.contexts()[0]?.pages()[0];
    if (!page) throw new Error('No app window. Run `bin/verify doctor`.');
    return await fn(page);
  } finally {
    await browser.close();
  }
}

async function start(run: Run): Promise<void> {
  const port = await freePort();
  const child = spawn('npx', ['electron', '.', `--remote-debugging-port=${port}`, `--user-data-dir=${run.profile}`], {
    detached: true,
    stdio: 'ignore',
  });
  if (child.pid === undefined) throw new Error('Electron did not start. Run `npm ci`, then `bin/verify restart`.');
  child.unref();
  const started = { ...run, port, pid: child.pid };
  save(started);
  const deadline = Date.now() + 30_000;
  while (Date.now() < deadline) {
    try {
      await withPage(started, (page) => page.getByRole('main').waitFor({ timeout: 1_000 }));
      return;
    } catch {
      await sleep(250);
    }
  }
  throw new Error('App not usable after 30 s. Check that the build succeeded, then run `bin/verify restart`.');
}

const commands: Record<string, (...args: string[]) => Promise<unknown>> = {
  async launch(fixture = '') {
    if (existsSync(CURRENT)) throw new Error(`A run is active under handle ${HANDLE}. Run \`bin/verify cleanup\` first.`);
    mkdirSync(RUNS, { recursive: true });
    const dir = mkdtempSync(join(RUNS, 'run-'));
    const id = basename(dir);
    const run: Run = {
      id,
      dir,
      profile: join(dir, 'profile'),
      artifacts: join('artifacts', 'verify', id),
      head: git('rev-parse', 'HEAD'),
      clean: git('status', '--porcelain') === '',
      port: 0,
      pid: 0,
    };
    mkdirSync(run.profile);
    if (fixture) cpSync(fixture, run.profile, { recursive: true });
    mkdirSync(dirname(run.artifacts), { recursive: true });
    mkdirSync(run.artifacts);
    save(run);
    mkdirSync(dirname(CURRENT), { recursive: true });
    writeFileSync(CURRENT, dir);
    await start(run);
    return { run: id, artifacts: run.artifacts, clean: run.clean };
  },
  async doctor() {
    const run = current();
    if (!ours(run).includes(run.pid)) throw new Error(`The app for ${run.id} is not running. Run \`bin/verify restart\`.`);
    const head = git('rev-parse', 'HEAD');
    const sha = await withPage(run, (page) => page.evaluate(() => document.documentElement.dataset.buildSha));
    if (sha !== run.head || head !== run.head) {
      throw new Error(
        `Stale build: app ${sha}, launched at ${run.head}, HEAD ${head}. Rebuild, then \`bin/verify cleanup\` and \`bin/verify launch\`.`,
      );
    }
    return { ok: true, run: run.id, sha, clean: run.clean };
  },
  async restart() {
    const run = current();
    if (!(await stop(run))) throw new Error(`Processes for ${run.id} did not exit: ${ours(run).join(' ')}.`);
    await start(run);
    return { restarted: run.id, profile: 'kept' };
  },
  async shot(name = 'step') {
    const run = current();
    const path = join(run.artifacts, `${Date.now()}-${name}.png`);
    await withPage(run, (page) => page.screenshot({ path }));
    return { path };
  },
  'chat-list': (step = '', ...args) => withPage(current(), (page) => chatList(page, step, args)),
  async smoke() {
    if (existsSync(CURRENT)) throw new Error(`A run is active under handle ${HANDLE}. Run \`bin/verify cleanup\` first.`);
    try {
      await invoke('launch', []);
      await invoke('doctor', []);
      await invoke('chat-list', ['seed', '3']);
      await invoke('chat-list', ['pin', 'Chat 2']);
      await invoke('restart', []);
      await invoke('chat-list', ['assert-pinned', 'Chat 2']);
      await invoke('shot', ['smoke']);
    } finally {
      if (existsSync(CURRENT)) await invoke('cleanup', []);
    }
    return { ok: true };
  },
  async cleanup() {
    const run = current();
    if (!(await stop(run))) {
      throw new Error(`Still running for ${run.id}: ${ours(run).join(' ')}. Data kept. Stop them, then rerun \`bin/verify cleanup\`.`);
    }
    const clean = run.clean && git('status', '--porcelain') === '' && git('rev-parse', 'HEAD') === run.head;
    const evidence = `verified ${run.head} ${clean ? 'clean' : 'dirty'} ${run.artifacts}`;
    writeFileSync(join(run.artifacts, 'manifest.json'), JSON.stringify({ run: run.id, head: run.head, clean, evidence }));
    rmSync(run.dir, { recursive: true, force: true });
    rmSync(CURRENT);
    return { evidence };
  },
};

async function invoke(name: string, args: string[]): Promise<unknown> {
  const command = commands[name];
  if (!command) throw new Error(`Unknown command "${name}".`);
  const log = (entry: object) => {
    if (!existsSync(CURRENT)) return;
    appendFileSync(join(current().artifacts, 'commands.jsonl'), `${JSON.stringify({ command: [name, ...args], ...entry })}\n`);
  };
  try {
    const result = await command(...args);
    log({ result });
    return result;
  } catch (error) {
    log({ error: error instanceof Error ? error.message : String(error) });
    throw error;
  }
}

const [name = 'help', ...args] = process.argv.slice(2);
if (!/^[\w-]+$/.test(HANDLE)) {
  console.error(`VERIFY_HANDLE may hold only letters, digits, "_" and "-", not "${HANDLE}".`);
  process.exit(2);
}
if (!Object.hasOwn(commands, name)) {
  console.error(`Unknown command "${name}". Commands: ${Object.keys(commands).join(', ')}`);
  process.exit(2);
}
invoke(name, args).then(
  (result) => {
    console.log(JSON.stringify(result));
    process.exit(0);
  },
  (error: unknown) => {
    console.error(error instanceof Error ? error.message : String(error));
    process.exit(1);
  },
);
```

`launch` never deletes anything: `mkdtemp` gives each run a new directory, and launch refuses while another run is active under the same handle. Runs under different handles (`VERIFY_HANDLE=w-chat-list`, `VERIFY_HANDLE=w-settings`) run side by side from one build, which is how release fuzzing gives each worker its own run. `restart` keeps the profile, which is what persistence checks need. `cleanup` and `restart` signal only processes they can tie to this run, and wait for them to exit before touching its files, so a recycled PID or another run's app is never hit. `smoke` refuses while another run is active and cleans up its own run in a `finally`, so a failed launch or journey still leaves nothing running. The evidence line says `clean` only if the tree was clean at launch and is still clean, at the same commit, at cleanup. The doctor's build check assumes the app stamps its commit on the root element (`<html data-build-sha="...">`), which is worth adding: driving a stale build is a common way to "verify" code that never ran. The driver lives outside `src/`, so product-code rules such as the timer ban do not apply to it.

`driver/features/chat-list.ts` keeps feature steps next to the feature file they serve:

```ts
import type { Locator, Page } from 'playwright';

async function rename(page: Page, sidebar: Locator, from: string, to: string) {
  await sidebar.getByRole('button', { name: `Rename ${from}`, exact: true }).click();
  await page.getByRole('textbox', { name: 'Chat title' }).fill(to);
  await page.keyboard.press('Enter');
}

export async function chatList(page: Page, step: string, [title = '', newTitle = '']: string[]) {
  const sidebar = page.getByRole('navigation', { name: 'Chats' });
  switch (step) {
    case 'seed': {
      const count = Number(title || '1');
      for (let i = 1; i <= count; i += 1) {
        await page.getByRole('button', { name: 'New chat', exact: true }).click();
        await rename(page, sidebar, 'New chat', `Chat ${i}`);
      }
      return { seeded: count };
    }
    case 'pin':
      await sidebar.getByRole('button', { name: `Pin ${title}`, exact: true }).click();
      return { pinned: title };
    case 'rename':
      await rename(page, sidebar, title, newTitle);
      return { renamed: title, to: newTitle };
    case 'assert-pinned':
      await sidebar
        .getByRole('list', { name: 'Pinned' })
        .getByText(title, { exact: true })
        .waitFor({ state: 'visible', timeout: 5_000 });
      return { pinned: true, title };
    default:
      throw new Error(`Unknown chat-list step "${step}". Steps: seed, pin, rename, assert-pinned.`);
  }
}
```

The driver's own tests (`cli.test.ts`) run in CI. Point each command at a small fixture app and assert that it prints one line of JSON; that unknown commands exit 2 with the command list; that launch refuses while a run is active; that chats seeded before `restart` are still there after it; that `cleanup` spares a decoy process started with another profile, deletes the profile only after its own processes have exited, and keeps artifacts; that two runs under different handles run at once, and cleaning up one leaves the other usable; and that `smoke` cleans up when a step fails. That is what a testable driver buys: a broken driver fails its own tests instead of failing an agent's verification run in a confusing way.

Other stacks:

- Web apps: let Playwright launch the browser against a dev or preview server started by `launch`.
- CLIs: the driver runs the built binary in a temp HOME with fixture inputs. Evidence is the captured stdout, stderr and resulting files.
- HTTP services: `launch` starts the real binary with a temp database (Docker Compose or testcontainers). Evidence is request and response logs plus the stored rows.
- Python and Go: Playwright has a Python API; chromedp drives CDP from Go. For services, build the real binary and drive it over HTTP rather than calling handlers in-process.

#### Prove it, then keep it current

A skill that was never executed is a draft, not a deliverable. Before you call the skill done, have a fresh agent session run it end to end from a clean checkout. Then check three things: the evidence exists after cleanup, no process the run started is still alive (`pgrep -f` with the run's profile path finds nothing), and doctor fails when you point it at a stale build.

Keep it current on a schedule, with `maintain-verification-skill` from pstack (if installed) or by hand with the same loop; `software-factory-garden` runs this loop every week. Edit only the verification skill's directory, never product code. Send one read-only subagent per feature file to explain the feature from source and flag drift, and sweep recent changes for surfaces the map does not cover. Do a live pass even when the source looks clean: doctor before the first drive and after any failure, evidence that survives cleanup, and nothing a drive started left running. Sort findings into doc drift, harness gaps and product gaps. Product gaps are reported, not papered over. The outcome is clean, changed (one PR of proven fixes) or blocked.

### (g) Formal verification and property-based testing

Runtime verification is the basic case. Formal verification and property-based testing are further layers. They reach cases that example tests and scripted drives rarely hit, such as rare orderings of events and properties that must hold for every input size. They also help you reason about how the product should work, and whether your agents really understand your intent and goals. They are not a silver bullet: treat each one as another layer, and expect it to find bugs.

With pstack (if installed), `create-formal-verification-skill` picks targets and tools, `maintain-formal-verification-skill` keeps models in step with the code, and `statechart` draws state machines for review. Without it, use the decision table and the musts below. In the suite, `software-factory-setup` picks the first target, `software-factory-pr-gates` syncs a model in the PR that changes the code it covers and reads a model check that fails on a PR, and `software-factory-garden` catches any drift on a weekly schedule.

#### When

After runtime verification works. Treat the first target as an experiment with a clear success test: did it find a real bug, or prove a property you could not test cheaply?

#### Pick the first target

Pick a promise the code makes, where a break harms users and tests rarely reach the case that breaks it. Good places to look are sync across devices, retries and offline queues, notifications across devices and platforms, session and auth state machines, upload pipelines, ordering in event streams, and algorithms whose properties must hold for all sizes (virtualization, diffing and merging, pagination, scheduling).

Let the question pick the tool:

| Question | Tool | Example |
|---|---|---|
| Can some order of events break a promise? | Model checker; TLA+ with TLC is the default | notification delivery across devices and platforms |
| Does a property hold for every size of input? | Proof assistant, such as Lean | a virtualized list that never flickers or jitters while scrolling |
| Is there a verifier for the language the code is written in? | Code verifier | |
| No verifier fits | Property-based tests on the real code | the visible-range property in section (d) |
| Does the real UI keep its promises under random interaction? | UI property-based testing | random driver sequences with invariants, below |

#### The musts

The spec or proof must be:

- True to the code, not to an idealized design.
- Able to fail: show each property failing on a broken variant.
- Honest: findings stay findings. Never weaken a property to make it pass.
- Honest about scope: say what the model leaves out.
- Readable without the tool.
- Cheap to rerun, so it can run in CI.
- Kept in step with the code, with a coverage record and a sync commit.

Two practices make models reviewable. Draw state machines as Mermaid charts in the user's or operator's words, with the model's rules as INVARIANTs and bug paths shown as plain steps, so a human reviews them next to the videos and screenshots. And when a model describes code, replay each bug path against the real code as a test or a live repro. `statechart` from pstack (if installed) runs TLC or Lean and draws these charts.

#### A small example

A model of "read" state syncing across devices. It is a sketch: run it through TLC before you rely on it. `ReadSync.tla`:

```tla
---- MODULE ReadSync ----
CONSTANT Devices
VARIABLES read, pending

vars == <<read, pending>>

Init == read = [d \in Devices |-> FALSE] /\ pending = {}

MarkRead(d) ==
    /\ ~read[d]
    /\ read' = [read EXCEPT ![d] = TRUE]
    /\ pending' = pending \cup (Devices \ {d})

Deliver(d) ==
    /\ d \in pending
    /\ read' = [read EXCEPT ![d] = TRUE]
    /\ pending' = pending \ {d}

Next == \E d \in Devices : MarkRead(d) \/ Deliver(d)

Spec == Init /\ [][Next]_vars

Converged == pending = {} => \A d, e \in Devices : read[d] = read[e]
====
```

`ReadSync.cfg`. The deadlock check is off because a fully synced system has nothing left to do:

```text
CONSTANT Devices = {phone, laptop, tablet}
SPECIFICATION Spec
INVARIANT Converged
CHECK_DEADLOCK FALSE
```

Run `java -cp tla2tools.jar tlc2.TLC -config ReadSync.cfg ReadSync.tla`. Then prove the property can fail. Add a broken variant where the network drops a sync message, and add `\/ Drop(d)` to `Next`:

```tla
Drop(d) ==
    /\ d \in pending
    /\ pending' = pending \ {d}
    /\ UNCHANGED read
```

TLC should report a trace: the phone marks the item read, both messages drop, nothing is pending, and the laptop still shows it unread. If your real sync code can lose messages, that trace is a bug report. Replay it against the real code as a test.

The chart a reviewer reads, in user words:

```mermaid
stateDiagram-v2
    [*] --> Unread
    Unread --> ReadHere: user opens it on this device
    ReadHere --> ReadEverywhere: sync reaches every other device
    Unread --> ReadEverywhere: read on another device, sync arrives here
```

#### Property-based UI testing

Dedicated UI property-based testing tools exist, Bombadil among them; see the tool's documentation for usage. You can get part of the benefit with the pieces from section (f). Generate random sequences of feature-map steps (open, pin, rename, delete, search), run them through the driver, and check invariants after every step: no uncaught errors in the console, no duplicate rows in the Pinned group, the header count equals the number of rows, no spinner visible for more than a few seconds. Shrink any failing sequence to the shortest one that still fails, and file it with the driver commands as the repro.

### (h) The correction loop: every correction becomes a check

Every time you correct an agent, the correction turns into a deterministic check, or into a design change that categorically eliminates the problem through better API design or better architecture. Do this enough times and there is less to look out for in code review, until nothing is left to review.

Frame the job as a task: the same corrections keep coming up in this repo, so change the repo so the next agent cannot make those mistakes. Assume every contributor is an agent that sees only the files it opened, copies the nearest example, and takes the shortest path that compiles.

`software-factory-corrections` runs this loop after each PR review or merge, in a weekly sweep over review comments and reverts, and after long agent sessions. With pstack (if installed), `correct` runs this loop, `reflect` mines sessions for corrections, and `no-prose` and `no-comments` remove the prose the checks replace. Without it, run the loop by hand:

1. **Capture.** Every human correction goes in the ledger from section (a): review comments, chat corrections, reverts, follow-up fixes. Group them by occurrence: one mistake on one PR, or in one session, is one row however many comments, fixes or reverts describe it, and each of their links goes in that row. After a long session, mine its history for corrections, discovered quirks, skipped checks and skills that should have fired. Route enforceable items to a backlog for lints and scripts, not to prose, and get approval before editing any skill.
2. **Classify.** A mistake class counts once it has happened twice: two occurrences, on two PRs or in two sessions.
3. **Fix at the highest level that works:**
   1. Eliminate it with architecture: one owner per state, one supported way, hidden internals, a single source of truth, and deletion of old ways and dead code an agent would copy.
   2. Enforce it with types. Failing that, a lint rule or CI check whose error names the replacement. If the pattern is already common, fail only on additions.
   3. Test the behavior.
   4. Write docs or rules last, and only for judgment.
4. **Prove it.** Each new check must fail on a real past mistake, not only on a made-up example, and run as the same command locally and in CI. When the repo has no such history (a new repo, or a mistake caught before it landed), reproduce the mistake as it was seen and label the proof `fixture`. Ways to do both are below.
5. **Ratchet and clean up.** Baseline the existing occurrences in a guardrail-only PR (section c), then burn them down. Build the lever for the cleanup: when the work is not trivial, build the tool that does it (a codemod, script, generator or rerunnable check) instead of doing it by hand. Fix the first instance by hand, then build the tool and rerun it on that instance. `principle-build-the-lever` states this rule.
6. **Update the table, delete the prose.** Add the rule table row with its enforcer (section e). Delete any instruction the check now covers. If the fix is structural, use only the structural fix; the instruction is the symptom.
7. **Watch for repeats.** A repeat correction on an unenforced rule must be fixed structurally. A repeat correction on an enforced rule is a bug in the enforcer, so fix the check.

Proving a check against a real past violation: find the commit that introduced the mistake, then lint the old version of the file with the new rule, without checking it out:

```bash
git show 3f2c1ab:src/electron-renderer/chat/ChatList.tsx \
  | npx eslint --stdin --stdin-filename src/electron-renderer/chat/ChatList.tsx
```

It must exit 1 and print the new message. Python works the same way:

```bash
git show 3f2c1ab:myapp/api/chats.py | ruff check --stdin-filename myapp/api/chats.py -
```

For graph rules (dependency-cruiser, import-linter, depguard), check out the violating commit in a separate worktree, copy in the new config, and run the check there. It must fail with the new rule's name. Paste the command and its output into the PR.

With no past violation to point at, pipe a minimal reproduction of the mistake, as the correction described it, through the same command:

```bash
printf "import { useEffect } from 'react';\n" \
  | npx eslint --stdin --stdin-filename src/electron-renderer/chat/Repro.tsx
```

For a custom rule, add the reproduction as an `invalid` case in the rule's RuleTester test, so CI keeps proving it. Quote the correction it came from, and label the proof `fixture` in the PR.

Run `no-comments` on every agent diff before review, and `no-prose` on the instruction files once the table has absorbed enough rules. `software-factory-pr-gates` does the first before each push; `software-factory-garden` does the second on a schedule.

A PR that adds a check contains:

- [ ] The mistake class, with at least two real occurrences linked (two PRs or sessions). The exceptions name the person who chose them: the Day 1 invariant when no class has repeated, and a fence `software-factory-garden` proposed.
- [ ] The check, at the highest level that works, with a message that names the fix.
- [ ] Proof: the command and output showing it fails on a real past violation (or a labeled fixture when there is none), and passes on main.
- [ ] If old occurrences remain, the rule lands with its baseline in a guardrail-only PR, and the cleanup follows in its own PRs.
- [ ] The new rule table row, and the deleted prose it replaces.
- [ ] The same command wired into `check`, so local runs and CI agree.

### (i) The review loop: review evidence, not diffs

Code review shrinks to looking at verification artifacts instead of diffs: videos, screenshots, diagrams, formal verification results. A state chart in user words is much easier to review alongside the videos and screenshots than the code that implements it. Once the foundations hold, most product code no longer needs deep human review, and review effort goes to the evidence, the risky paths and the first instance of each new pattern.

With pstack (if installed), `blast-radius` proves the safety of risky diffs, `show-me-your-work` keeps decision logs, and `interrogate` and `arena` bring in other models. Without it, use the template, the ladder and the rules below. `software-factory-pr-gates` carries both sides of this loop: the author prepares the evidence before each push, and the reviewer reads it first.

A PR template that makes the evidence the first thing a reviewer sees. `.github/pull_request_template.md`:

```markdown
## Goal
One sentence, in user-visible terms.

## Change
The smallest change that meets the goal. Link the rule table row if a rule changed.

## Evidence
- Verification run: the line `bin/verify cleanup` printed for the current head commit (`verified <sha> clean artifacts/verify/<run-id>`), and a link to the uploaded artifacts
- Before and after screenshots, or a video for multi-step flows
- State chart or model-check result, if a state machine or protocol changed
- Blast radius, if risky: the safety fact, its proof level (1 to 5), the cheapest pre-merge test

## Risk
Computed by CI from the changed paths. See `.github/high-risk-paths.txt`.
```

For a risky diff, find the one fact the change's safety depends on and prove it by running code. The evidence ladder:

1. Said so.
2. Pointed at file:line.
3. Showed the bad case cannot happen.
4. Ran it: a script or test against the real code.
5. Reproduced it in the running app.

Look where grep stops: library source, timing, wire formats, flags. Hand back what the change does, the safety fact with its proof level, risks with file:line, cleared items and the cheapest pre-merge test. For big changes, build candidates on several models and compare them (`arena`). Policy: a risky change merges only with its safety fact at level 4 or 5.

Second opinions come from a different vendor: a second opinion is the same prompt on another vendor's model. Diverse review panels run one reviewer each on three vendors' models. For a contested design, run an adversarial review across models from different vendors (`interrogate`). Judge bot review comments on their merits. And you own every subagent's work: review the diff and write your own summary. pstack (if installed) encodes these rules in its operating-mode skill.

For long or unattended runs, keep one append-only TSV decision log (timestamp, phase, decision, why, evidence pointer, result). Audit the log against what actually happened in the session, have another vendor's model review the trail, and end the report with an "Attention" section. Reviewers read that section first. `show-me-your-work` does all of this.

When a human still reads the diff:

- The path is on the high-risk list: auth, payments, permissions, migrations, persistence formats, the guardrail files themselves.
- The evidence for the safety fact is below level 4.
- The PR introduces a new pattern. Agents will copy it, so the first instance deserves the most care.
- A reviewer model raised a point that nobody settled by running something.

The path list is machine-readable; the other triggers require judgment. Bind the independent verdict to the reviewed head (section j). The sample gate in section k requires `evidence-review: ok` for automatic queueing. Only humans may use the sample gate’s separate head approval path. Agents never approve or bypass holds.

### (j) Model and role split

Spend most of your tokens on verification, and give each role the model it needs. Run subagents in the background with an explicit model per role. Code, prose and judgment go to the strongest model at high reasoning. Diverse review panels use one reviewer each on three different vendors' models. Verification runs on a cheaper worker model. Fix rounds use fresh subagents by default, and every subagent kickoff starts by pointing at a shared brief, such as "Read <path>/worker.md before anything else." pstack (if installed) encodes this split in its operating-mode skill and sets per-role models and reasoning levels in its own setup skill.

| Role | Job | Model |
|---|---|---|
| Owner | Restates the goal and the smallest change, splits the work, owns every subagent's output, writes the summary | strongest, high reasoning |
| Planner and architect | Names the data shape, types, signatures and module layout before code (`architect`) | strongest, high reasoning |
| Builder | Writes code and tests | strongest, high reasoning |
| Verifier | Runs `check`, drives the app through the verification skill, collects evidence | cheaper worker model |
| Reviewer | Second opinion on the diff and the evidence | another vendor's model; three vendors for a diverse panel |

Two notes:

- Most token usage should go to verification. That is where a cheaper verifier model saves the most, and where deterministic tools matter most. A cheap model running a tested CLI driver is reliable; a cheap model improvising browser scripts is not.
- Never let a builder review its own work. A different vendor's model has different blind spots.

#### Reliable dispatch and recovery

These are requirements for an unattended installation, not capabilities supplied by the sample workflows. Until wired and tested, keep dispatch supervised.

1. **Resolve policy once per snapshot.** Use the trusted target branch's `.github/factory-policy.json` for allowed providers, models, reviewer routing by actual builder, identities, review limits and exceptions. Use the same resolver in planning, dispatch, review and merge. Generate or check active instructions and installed skills against it in CI. A proposed policy cannot authorize its own builder. Bootstrap changes separately under existing rules. Route in-flight work by recorded authorship, not today's default.
2. **Preflight twice.** Before launching a builder and again before opening a PR, verify approved scope, dependencies, inherited attempt budget, enabled switches, available providers, independent reviewer and a viable gate for the intended base. Check authenticated logins against authorized roles; the PR opener and verdict publisher must differ. Verify the actual PR author after opening. Classify agent work even when an authorized human opens it: if the sample login-only classifier cannot do that, block that route until adapted. Never borrow an account. Missing or contradictory facts hold the affected work.
3. **Separate review from publication.** A fresh reviewer with no part in the change returns verdict text without write credentials. A trusted publisher verifies provenance, current base policy, PR author and unchanged head, then submits the exact text as a comment review on that SHA. Verify the returned login, body and SHA. A distinct login does not prove independent review. Keep publishing credentials away from PR code and tests.
4. **Default to human review** for section i's triggers. A temporary exception requires a recorded owner decision, evidence link, exact scope and machine-checkable end condition. Recheck it before each dependent action. Missing, malformed, expired or unverifiable grants restore the default. Suspending path holds does not waive review triggers, existing human verdicts, checks or unrelated approvals.
5. **Reconcile rather than replay.** On startup, events and periodic recovery, reread tracker approvals and dependencies, PRs, heads, required attempts, reviews, correction records and worker states. Serialize decisions per work unit. Compute the next action deterministically; persist intent before acting and verify the result before recording completion. Key actions by repository, unit, attempt, PR, head, round and action as applicable. After an uncertain write, look up its effect; if ambiguous, hold instead of retrying. Discard stale decisions when inputs change. Respect global stops before every write.
6. **Advance the queue.** Record blockers before another review, enforce redesign and closure limits across splits, and surface owner-only decisions with evidence. Continue independent eligible units. After confirmed merge into the intended base and acceptance, update the tracker, settle finished workers and remove only verified merged, clean, unused task resources. Recompute eligibility immediately; do not wait for another PR event.

Prove this first with fixtures: drift an installed instruction, expire a grant, remove a provider, reuse the opener login, move the head during review, deliver duplicate events and crash after each write. Require no unauthorized or duplicate effects. Include a blocked unit beside a runnable one and a merge with no follow-up event. Compare a read-only dry run with live state before asking the owner to enable writers.

### (k) CI gates

The deterministic layers build trust only if they run the same way everywhere and block merges. One command runs locally and in CI. Required checks, code owners and a risk classification decide what merges without a human, which is how agents come to merge most of their own PRs.

#### One command

`package.json`:

```json
{
  "scripts": {
    "check": "npm run format:check && npm run lint && npm run typecheck && npm run test && npm run deps && npm run exceptions",
    "format:check": "prettier --check .",
    "lint": "bash scripts/lint.sh",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "deps": "depcruise src --config .dependency-cruiser.cjs --ignore-known --output-type err-long",
    "exceptions": "bash scripts/exceptions.sh"
  }
}
```

`--ignore-known` reads the baseline written by `depcruise-baseline`; leave the flag out if the boundary has no known violations. Python and Go repos get the same shape from a `Makefile` or `justfile` target: formatter check, ruff or golangci-lint with the ratchet, the type checker, tests, import-linter or depguard, the exceptions script.

#### The gates

| Gate | Command | Blocks merge | Note |
|---|---|---|---|
| Format | `prettier --check`, `ruff format --check`, `gofmt -l` | yes | |
| Lint with ratchet | `scripts/lint.sh` | yes | fails on new violations and on stale baselines |
| Types | `tsc --noEmit`, pyright or mypy, `go vet` | yes | ratchet while adopting stricter flags |
| Tests | `vitest run`, `pytest`, `go test ./...` | yes | |
| Dependency graph | depcruise, `lint-imports`, depguard | yes | |
| Baselines only shrink | `node scripts/ratchet-guard.mjs` | yes | counts may be re-measured only in guardrail-only PRs |
| Exceptions | `scripts/exceptions.sh` | yes | every exception has a reason and an unexpired date |
| Verification smoke | `bin/verify smoke` | yes | runs on the PR's head commit and uploads artifacts named for it |
| Evidence | PR body check, below | yes, when product code changes | the evidence line must name the head commit and a clean tree |
| Merge gate | `scripts/merge-gate.sh`, below | yes | decides per head commit; holds any PR that adds an exception, and any agent PR that does not qualify for auto-merge (an `ok` evidence review of that commit included), until a human approves that commit |
| Formal and property checks | TLC, Lean, property tests | yes, when covered code changes | keep them cheap to rerun |
| Performance budget | your benchmarks for the paths users feel | warn first, block once stable | startup, typing, and opening and switching views |

#### Workflow

`.github/workflows/check.yml`:

```yaml
name: check
on:
  pull_request:
    types: [opened, edited, synchronize, reopened]
  push:
    branches: [main]
permissions:
  contents: read
  pull-requests: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm run check
      - name: Baselines only go down
        if: github.event_name == 'pull_request'
        env:
          BASE_REF: ${{ github.base_ref }}
        run: node scripts/ratchet-guard.mjs "origin/$BASE_REF"

  verify-smoke:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha || github.sha }}
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm run build
      - run: xvfb-run -a .agents/skills/verify-app/bin/verify smoke
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: verify-${{ github.event.pull_request.head.sha || github.sha }}
          path: artifacts/verify/

  evidence:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - name: Require evidence for the head commit when product code changes
        env:
          GH_TOKEN: ${{ github.token }}
          REPO: ${{ github.repository }}
          PR: ${{ github.event.pull_request.number }}
          HEAD_SHA: ${{ github.event.pull_request.head.sha }}
          BODY: ${{ github.event.pull_request.body }}
        run: |
          set -euo pipefail
          gh api --paginate "repos/$REPO/pulls/$PR/files" --jq '.[].filename' > changed.txt
          if ! grep -q '^src/' changed.txt; then exit 0; fi
          section=$(printf '%s\n' "$BODY" | awk '/^## Evidence/ { on = 1; next } /^## / { on = 0 } on')
          if ! grep -qF "verified $HEAD_SHA clean" <<<"$section"; then
            echo "PRs that change src/ need the evidence line for $HEAD_SHA on a clean tree."
            echo "Commit, rerun the journey with bin/verify, and paste the line cleanup prints."
            exit 1
          fi
```

The PR body goes through an environment variable, never straight into the script, so its text cannot inject shell commands. `set -euo pipefail` turns a failed lookup into a failed check instead of "no product code changed". The `edited` trigger reruns the evidence check when the body changes, and every push moves the head commit, so evidence from an earlier commit stops counting. The check binds evidence to a commit; it cannot prove the journey ran as described. The reviewer opens the artifacts, and CI's own smoke artifacts for the same commit are uploaded as `verify-<sha>`. On `pull_request`, a plain checkout tests the merge of the PR into its base, a commit nobody pushed; so the smoke job checks out the PR's head commit, and the `manifest.json` inside `verify-<sha>` names the same commit as the artifact's name and the evidence line. The reviewer checks that the three agree. `check` still runs on the merge result. `xvfb-run` gives Electron a display on Linux runners.

#### Who may change the guardrails

`.github/CODEOWNERS`:

```text
/eslint.config.js                            @your-org/factory-owners
/eslint-rules/                               @your-org/factory-owners
/eslint-suppressions.json                    @your-org/factory-owners
/.dependency-cruiser*                        @your-org/factory-owners
/.ratchet/                                   @your-org/factory-owners
/scripts/                                    @your-org/factory-owners
/.github/                                    @your-org/factory-owners
/AGENTS.md                                   @your-org/factory-owners
/.agents/skills/                             @your-org/factory-owners
/tsconfig*.json                              @your-org/factory-owners
package.json                                 @your-org/factory-owners
package-lock.json                            @your-org/factory-owners
/src/electron-main/auth/                     @your-org/security-owners
/src/electron-main/settings/                 @your-org/app-owners
/src/shared/billing/                         @your-org/billing-owners
/migrations/                                 @your-org/app-owners
```

Every path on the high-risk list below has an owner here, so GitHub itself requires an owner's review for it, even if the merge gate is misconfigured. Keep the two lists, and the guardrail pattern in `scripts/ratchet-guard.mjs`, in step.

Branch protection or a ruleset on main: require pull requests; require the `check`, `verify-smoke`, `evidence` and `merge-gate` checks; require code-owner review; dismiss stale approvals when new commits are pushed; block force-pushes; allow auto-merge; give agent identities no bypass. If you set required approvals to 0 while requiring code-owner review, PRs that touch owned paths wait for an owner, and PRs the merge gate holds wait for a human approval of their head commit. Confirm that behavior on a test PR before you rely on it.

#### Auto-merge criteria

All must hold for the PR's current head commit:

1. The author is an agent identity listed in `AUTOMERGE_LOGINS`, a repository variable. `AGENT_LOGINS` lists every agent identity, including ones not yet allowed to auto-merge, so the gate holds their PRs for a human.
2. Every required check is green on that commit, including verification smoke, evidence and the merge gate.
3. No changed path matches the high-risk list, read from the base branch so a PR cannot edit its own classification. A rename counts under its old and its new path.
4. No guardrail file changed. They are on the high-risk list and under CODEOWNERS.
5. The diff adds no lint or type exception, even one with a valid reason and expiry.
6. The diff is under a size limit, such as 400 changed lines. A binary file counts as over the limit.
7. The PR is not a draft, and the kill switch (`AGENT_AUTOMERGE`) is on. The revert monitor turns it off when it fires.
8. The evidence reviewer's latest verdict on this head commit is `evidence-review: ok` (section i): a review by an identity in `REVIEWER_LOGINS`, not the author, on exactly this commit.

`.github/high-risk-paths.txt` holds one extended regex per line, with no blank lines (an empty pattern matches everything, which fails safe but holds every PR for a human):

```text
^\.github/
^\.agents/skills/
^\.ratchet/
^\.dependency-cruiser
^eslint\.config\.js$
^eslint-rules/
^eslint-suppressions\.json$
^scripts/
^tsconfig[^/]*\.json$
^AGENTS\.md$
^src/electron-main/auth/
^src/electron-main/settings/
^src/shared/billing/
^migrations/
(^|/)package(-lock)?\.json$
```

The merge gate is a required check that decides for one head commit at a time. It runs again on every push, so a later commit that touches a high-risk path, grows past the size limit or adds an exception turns it red, and GitHub cannot complete a merge queued earlier. It fails closed: an unreadable list, a failed API call or a malformed variable fails the check. It queues the merge only for an eligible agent PR, and it labels every agent PR whose current head it would merge with `would-auto-merge`, whether or not the switch is on, removing the label when a later head no longer qualifies. A label only shows the current head, so the gate also records each eligible head once, as a PR comment `merge-gate: would-auto-merge <sha>`. The comment's time is the decision's time. Shadow mode reads those records: a PR that a human later sent back, that grew past the limits, or that closed unmerged still shows up.

`.github/workflows/merge-gate.yml`:

```yaml
name: merge-gate
on:
  pull_request:
    types: [opened, synchronize, reopened, edited, ready_for_review, converted_to_draft]
  pull_request_review:
    types: [submitted, dismissed]
permissions:
  contents: write
  pull-requests: write
concurrency:
  group: merge-gate-${{ github.event.pull_request.number }}
jobs:
  merge-gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.base.sha }}
          fetch-depth: 0
      - name: Decide for this head commit with the base branch's rules
        env:
          GH_TOKEN: ${{ github.token }}
          REPO: ${{ github.repository }}
          PR: ${{ github.event.pull_request.number }}
          BASE_SHA: ${{ github.event.pull_request.base.sha }}
          HEAD_SHA: ${{ github.event.pull_request.head.sha }}
          AUTHOR: ${{ github.event.pull_request.user.login }}
          DRAFT: ${{ github.event.pull_request.draft }}
          AGENT_LOGINS: ${{ vars.AGENT_LOGINS }}
          AUTOMERGE_LOGINS: ${{ vars.AUTOMERGE_LOGINS }}
          REVIEWER_LOGINS: ${{ vars.REVIEWER_LOGINS }}
          SWITCH: ${{ vars.AGENT_AUTOMERGE }}
        run: bash scripts/merge-gate.sh
```

`scripts/merge-gate.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
trap 'echo "merge-gate: stopped before a decision, so the check fails closed." >&2' ERR

max_lines=400
exceptions='eslint-disable|@ts-expect-error|@ts-ignore|noqa|type: *ignore|nolint'

git fetch --no-tags --quiet origin "$HEAD_SHA"
git diff --no-renames --name-only "$BASE_SHA...$HEAD_SHA" > changed.txt
git diff --no-renames -U0 "$BASE_SHA...$HEAD_SHA" > diff.patch
lines=$(git diff --no-renames --numstat "$BASE_SHA...$HEAD_SHA" \
  | awk -v max="$max_lines" '{ n += ($1 == "-") ? max + 1 : $1 + $2 } END { print n + 0 }')
risky=$(grep -Ef .github/high-risk-paths.txt changed.txt) || [ $? -eq 1 ]
added=$(awk -v re="$exceptions" '/^\+\+\+ / { next } /^\+/ && $0 ~ re { n++ } END { print n + 0 }' diff.patch)

listed() { jq -n --arg login "$1" --argjson list "$2" '$login | IN($list[])'; }
agent=$(listed "$AUTHOR" "$AGENT_LOGINS")
may_auto=$(listed "$AUTHOR" "$AUTOMERGE_LOGINS")

gh api --paginate "repos/$REPO/pulls/$PR/reviews" > reviews.json
approved=$(jq -s --arg head "$HEAD_SHA" --arg author "$AUTHOR" --argjson agents "$AGENT_LOGINS" '
  add // [] | map(select(.state == "APPROVED" or .state == "CHANGES_REQUESTED" or .state == "DISMISSED"))
  | group_by(.user.login) | map(last) | any(.[];
    .state == "APPROVED" and .commit_id == $head and .user.login != $author
    and (.user.login | IN($agents[]) | not)
    and (.author_association | IN("OWNER", "MEMBER", "COLLABORATOR")))' reviews.json)
review=$(jq -rs --arg head "$HEAD_SHA" --arg author "$AUTHOR" --argjson reviewers "$REVIEWER_LOGINS" '
  add // [] | map(select(.commit_id == $head and .user.login != $author and (.user.login | IN($reviewers[]))
    and ((.body // "") | startswith("evidence-review:"))))
  | (last // {}) | (.body // "") | (split("\n") | first // "") | rtrimstr("\r")
  | if . == "evidence-review: ok" then "ok" elif startswith("evidence-review: human") then "human" else "none" end' reviews.json)

reasons=()
[ -z "$risky" ] || reasons+=("high-risk paths: $(paste -sd ' ' - <<<"$risky")")
[ "$lines" -le "$max_lines" ] || reasons+=("$lines changed lines, over $max_lines")
[ "$added" -eq 0 ] || reasons+=("adds $added lint or type exceptions")
[ "$DRAFT" = false ] || reasons+=("draft")
if [ "$agent" = true ]; then
  case "$review" in
    ok) ;;
    human) reasons+=("the evidence review asks for a human") ;;
    *) reasons+=("no evidence review of $HEAD_SHA") ;;
  esac
fi
would=false
if [ "$agent" = true ] && [ ${#reasons[@]} -eq 0 ]; then would=true; fi
if [ "$agent" = true ]; then
  [ "$may_auto" = true ] || reasons+=("$AUTHOR is not in AUTOMERGE_LOGINS")
  [ "$SWITCH" = on ] || reasons+=("agent auto-merge is off")
fi
echo "pr=$PR head=$HEAD_SHA agent=$agent review=$review would_auto_merge=$would approved=$approved reasons: ${reasons[*]:-none}" \
  | tee -a "$GITHUB_STEP_SUMMARY"

state=$(gh pr view "$PR" --repo "$REPO" --json autoMergeRequest,labels \
  --jq '[(.autoMergeRequest != null), any(.labels[]; .name == "would-auto-merge")] | map(tostring) | join(" ")')
read -r queued labeled <<<"$state"
if [ "$would" != "$labeled" ]; then
  if [ "$would" = true ]; then flag=--add-label; else flag=--remove-label; fi
  gh pr edit "$PR" --repo "$REPO" "$flag" would-auto-merge
fi
if [ "$would" = true ]; then
  mark="merge-gate: would-auto-merge $HEAD_SHA"
  gh api --paginate "repos/$REPO/issues/$PR/comments" > comments.json
  recorded=$(jq -s --arg mark "$mark" 'add // [] | any(.[]; .user.login == "github-actions[bot]" and .body == $mark)' comments.json)
  [ "$recorded" = true ] || gh pr comment "$PR" --repo "$REPO" --body "$mark"
fi

if [ "$agent" = true ] && [ ${#reasons[@]} -eq 0 ]; then
  [ "$queued" = true ] || gh pr merge "$PR" --repo "$REPO" --auto --squash
  exit 0
fi
if [ "$approved" = true ]; then exit 0; fi
if [ "$agent" = false ] && [ "$added" -eq 0 ]; then exit 0; fi
echo "Held for a human approval of $HEAD_SHA: ${reasons[*]}" >&2
exit 1
```

Notes on the gate:

- `AGENT_LOGINS`, `AUTOMERGE_LOGINS` and `REVIEWER_LOGINS` are JSON arrays of logins as the REST API shows them, such as `["coding-agent[bot]"]`. `AUTOMERGE_LOGINS` starts as `[]`. Create the `would-auto-merge` label and set the three variables before making `merge-gate` a required check, and make it required only once the workflow and script are on the default branch.
- `REVIEWER_LOGINS` lists the trusted verdict publisher's identities (section o). They are agent identities, also in `AGENT_LOGINS`, and never author PRs. The gate reads a verdict only from a review by one of them, other than the author, on the exact head commit, whose first line starts `evidence-review:`; the latest such review counts. A new push needs a new verdict. Prove the handoff on a small agent PR outside the high-risk list: the gate holds it with "no evidence review" until the verdict lands, labels it (or, with the switch on, queues it) on `ok`, holds it on a verdict that asks for a human, and holds it again after a new push. Verify stale results are discarded and duplicate delivery produces only one review.
- Records of eligible heads are comments by the gate's own identity, `github-actions[bot]` with the default token; if you run the gate with another token, use that login in the script and in the shadow report. Records by anyone else never count, and the gate does not let one stop it from writing its own.
- The script runs from the base branch's checkout, so a PR cannot change the rules or the list that judge it. The workflow file is different: on `pull_request`, a PR's edited copy runs for that PR. That is why `.github/` is under CODEOWNERS; GitHub then requires an owner's review whatever the edited copy does.
- For human authors, the gate enforces only the exception rule; CODEOWNERS covers their high-risk paths. An approval counts only when it is the reviewer's latest verdict (a later change request cancels it), was given on the exact head commit, and comes from someone other than the author and outside the agent list, with an `OWNER`, `MEMBER` or `COLLABORATOR` association. Narrow that if org members without write access can review. Confirm on a test PR that an approval reruns the gate and turns it green.
- Agents never merge PRs themselves; the gate is the only thing that queues their merges.
- Keep it on `pull_request` for same-repo branches; do not move it to `pull_request_target` with a checkout of the PR head. Pushes made with the default `GITHUB_TOKEN` do not start new workflow runs, so if anything must run on the resulting push to main, queue the merge with a GitHub App token, and add the app's login to `AUTOMATION_LOGINS` for the revert scripts.
- Turning auto-merge on is a human decision. Review the base policy’s `autoMergeAuthors` change, synchronize `AUTOMERGE_LOGINS`, verify the mirrors, then set `AGENT_AUTOMERGE` to `on`; see the readiness checklists.
- When the gate holds an agent PR, `software-factory-pr-gates` reads the reasons and does what an agent can: split an oversized PR, remove an exception by fixing its cause, wait for the evidence review, or hand the PR to a human with its evidence. When the gate fails closed, it reports to a human instead.

#### Revert-rate monitoring and the kill switch

Treat the revert rate as a gate, not only an outcome. Compute it from the merged-PR records of section (a), so the baseline, the monitor and the shadow report count the same thing, and stop auto-merge and every writer when the auto-merged cohort's reverts rise.

`scripts/revert-rate.mjs` reads the records on stdin. It links each revert PR to the PR it reverts, through GitHub's "Reverts owner/repo#123" body or a "This reverts commit <sha>" line matched to a merge commit, and counts the reverted PR in the window where that PR merged. Revert PRs themselves are left out. It reports each cohort separately: `all` (the overall rate), `human` (authors not in `AGENT_LOGINS`), `agent-reviewed` (agent PRs merged by a person), `agent-auto` (agent PRs merged by automation), `factory` (authors in `FACTORY_LOGINS`) and `would-auto-merge` (the merge gate's label). Below the policy's minimum sample it prints `insufficient data` instead of a rate, so a quiet week never reads as 0%. With `--monitor`, it takes the cohort, the window and the limits from the policy's `monitor` section and exits 1 when that cohort's rate or its count of reverted PRs is over them. Every number it uses comes from `.github/factory-policy.json` (section a), so the baseline, the health report and the monitor cannot disagree about a window or a sample; a missing or malformed policy stops it.

```js
import { readFileSync } from 'node:fs';

const options = Object.fromEntries(process.argv.slice(2).map((arg) => arg.replace(/^--/, '').split('=')));
const policy = JSON.parse(readFileSync(options.policy ?? '.github/factory-policy.json', 'utf8'));
const number = (value, name) => {
  const n = Number(value);
  if (value === undefined || value === null || value === '' || !Number.isFinite(n) || n < 0) {
    throw new Error(`${name} must be a number, not ${value}.`);
  }
  return n;
};
const monitor = 'monitor' in options ? policy.monitor : null;
if ('monitor' in options && typeof monitor?.cohort !== 'string') throw new Error('The policy has no monitor section.');
const days = number(monitor ? monitor.days : options.days, 'days');
const minSample = number(policy.minSample, 'minSample');

const id = (login = '') => login.replace(/^app\//, '').replace(/\[bot\]$/, '');
const logins = (name, fallback = '[]') => new Set(JSON.parse(process.env[name] || fallback).map(id));
const agents = logins('AGENT_LOGINS');
const factory = logins('FACTORY_LOGINS');
const automation = logins('AUTOMATION_LOGINS', '["github-actions"]');

const records = JSON.parse(readFileSync(0, 'utf8'));
const isRevert = (pr) => /^Revert\b/.test(pr.title);
const byMergeCommit = new Map(records.filter((pr) => pr.mergeCommit).map((pr) => [pr.mergeCommit.oid, pr.number]));
const reverted = new Set();
for (const pr of records.filter(isRevert)) {
  const body = pr.body ?? '';
  for (const [, number] of body.matchAll(/Reverts (?:[\w.-]+\/[\w.-]+)?#(\d+)/g)) reverted.add(Number(number));
  for (const [, sha] of body.matchAll(/This reverts commit ([0-9a-f]{7,40})/g)) {
    for (const [oid, number] of byMergeCommit) if (oid.startsWith(sha)) reverted.add(number);
  }
}

const since = Date.now() - days * 86_400_000;
const merged = records.filter((pr) => !isRevert(pr) && Date.parse(pr.mergedAt) >= since);
const author = (pr) => id(pr.author?.login);
const byAutomation = (pr) => automation.has(id(pr.mergedBy?.login));
const cohorts = {
  all: () => true,
  human: (pr) => !agents.has(author(pr)),
  'agent-reviewed': (pr) => agents.has(author(pr)) && !byAutomation(pr),
  'agent-auto': (pr) => agents.has(author(pr)) && byAutomation(pr),
  factory: (pr) => factory.has(author(pr)),
  'would-auto-merge': (pr) => (pr.labels ?? []).some((label) => label.name === 'would-auto-merge'),
};
if (monitor && !(monitor.cohort in cohorts)) throw new Error(`Unknown cohort in the policy: ${monitor.cohort}.`);

let breach = false;
for (const [cohort, member] of Object.entries(cohorts)) {
  const prs = merged.filter(member);
  const hits = prs.filter((pr) => reverted.has(pr.number)).length;
  const rate = prs.length >= minSample ? Number(((100 * hits) / prs.length).toFixed(2)) : 'insufficient data';
  const perWeek = Number((prs.length / (days / 7)).toFixed(1));
  console.log(JSON.stringify({ cohort, days, merged: prs.length, perWeek, reverted: hits, rate }));
  if (monitor && cohort === monitor.cohort) {
    const overRate = typeof rate === 'number' && rate > number(monitor.maxRate, 'monitor.maxRate');
    if (overRate || hits > number(monitor.maxReverted, 'monitor.maxReverted')) breach = true;
  }
}
if (breach) {
  console.error(`The ${monitor.cohort} cohort is over its revert limit.`);
  process.exit(1);
}
```

A recent window can still gain reverts as late ones land, so compare cohorts over the same window. Bad input makes the script exit nonzero too. If your team reverts some other way, adapt the two patterns.

`scripts/revert-monitor.sh` trips on a breach, on a drill, or when the monitor itself fails, which includes an export it could not complete, whenever anything that writes is still on: auto-merge, release fuzzing or a writer job. So a breach stops the factory even when a human had already paused auto-merge alone. Once everything is off, a failing check only fails the run, which is the notice, so a lasting breach opens one issue, not one an hour. A trip is the whole factory's stop, done here, without an agent, by the job that already holds the admin token:

1. It turns `AGENT_AUTOMERGE` off.
2. It turns every writer off: `FACTORY_FUZZ` to `off`, and `FACTORY_JOBS` down to the read-only `health-report` and `kill-switch`.
3. It cancels every run of a writer workflow (corrections, garden, the PR-gates jobs, release fuzzing) that is still queued or in progress, and waits until none is left.
4. It reads the variables back to check the stop held.

While the switch is off, every run also cancels each auto-merge the merge gate queued (auto-merges a person queued are left alone). It sweeps twice, two minutes apart, to catch a gate run that started before the switch flipped; a cancel that fails in the first sweep is retried in the second, and a failure there fails the run. The trip issue records the values it replaced and whether the stop completed, with the time; anything incomplete also fails the run. Skills check their switch again before each write (section o), so a writer the cancel has not reached yet stops at its next write anyway.

```bash
#!/usr/bin/env bash
set -euo pipefail

policy=.github/factory-policy.json
automation=${AUTOMATION_LOGINS:-'["github-actions"]'}
writers='^\.github/workflows/(factory-corrections|factory-garden|factory-pr-gates|release-fuzz)\.ya?ml(@.*)?$'

sweep() {
  gh pr list --state open --limit 1000 --json number,autoMergeRequest \
    | jq -r --argjson automation "$automation" '
        def id: sub("^app/"; "") | sub("\\[bot\\]$"; "");
        .[] | select(.autoMergeRequest != null)
        | select(.autoMergeRequest.enabledBy.login // "" | id | IN($automation[] | id)) | .number' \
    > queued.txt
  local number failed=0
  while read -r number; do gh pr merge "$number" --disable-auto || failed=1; done < queued.txt
  return "$failed"
}

active_writers() {
  local status
  for status in requested queued pending waiting in_progress; do
    gh api --paginate "repos/$GITHUB_REPOSITORY/actions/runs?status=$status&per_page=100" > runs.json || return 1
    jq -r --arg re "$writers" '.workflow_runs[] | select(.path | test($re)) | .id' runs.json || return 1
  done
}

stop_writers() {
  local kept left='' run
  kept=$(jq -c '[.[] | select(IN("health-report", "kill-switch"))]' <<<"${JOBS:-[]}") || return 1
  if [ "${FUZZ:-off}" != off ]; then gh variable set FACTORY_FUZZ --body off || return 1; fi
  if [ "$kept" != "$(jq -c . <<<"${JOBS:-[]}")" ]; then gh variable set FACTORY_JOBS --body "$kept" || return 1; fi
  for _ in $(seq 20); do
    left=$(active_writers) || return 1
    [ -n "$left" ] || break
    for run in $left; do gh run cancel "$run" || true; done
    sleep 15
  done
  [ -z "$left" ] || { echo "Writer runs still active: $left" >&2; return 1; }
  gh api --paginate "repos/$GITHUB_REPOSITORY/actions/variables" > variables.json || return 1
  jq -se '[.[].variables[]] | map({(.name): .value}) | add // {}
    | (.AGENT_AUTOMERGE // "off") == "off"
      and ((.FACTORY_FUZZ // "off") | IN("shadow", "prs") | not)
      and ((.FACTORY_JOBS // "[]") | fromjson | all(IN("health-report", "kill-switch")))' variables.json > /dev/null
}

status=0
if [ "${DRILL:-false}" = true ]; then
  status=1
else
  { days=$(jq -er .monitor.days "$policy") \
      && bash scripts/export-merged-prs.sh "$days" > merged-prs.json \
      && node scripts/revert-rate.mjs --monitor < merged-prs.json
  } || status=$?
fi

before="AGENT_AUTOMERGE=${SWITCH:-unset} FACTORY_FUZZ=${FUZZ:-unset} FACTORY_JOBS=${JOBS:-[]}"
writing=$(jq -n --arg switch "${SWITCH:-off}" --arg fuzz "${FUZZ:-off}" --arg jobs "${JOBS:-[]}" '
  $switch == "on" or ($fuzz | IN("shadow", "prs"))
    or ($jobs | fromjson | any(IN("health-report", "kill-switch") | not))') \
  || writing=true
tripped=false
stop=complete
if [ "$status" -ne 0 ] && [ "$writing" = true ]; then
  tripped=true
  if [ "${SWITCH:-off}" = on ]; then gh variable set AGENT_AUTOMERGE --body off || stop=incomplete; fi
  SWITCH=off
  stop_writers || stop=incomplete
fi
if [ "${SWITCH:-off}" != on ]; then
  sweep || echo "Some auto-merges were not cancelled; the second sweep retries them." >&2
  sleep 120
  sweep || stop=incomplete
fi
if [ "$tripped" = true ]; then
  body=$(printf '%s\n' \
    "Exit $status. Run: $GITHUB_SERVER_URL/$GITHUB_REPOSITORY/actions/runs/$GITHUB_RUN_ID" \
    "Stop: $stop at $(date -u +%FT%TZ)." \
    "Replaced: $before")
  gh issue create --title "The revert monitor stopped the factory" --body "$body" \
    || echo "Could not open the issue; this failed run is the notice." >&2
fi
if [ "$stop" != complete ]; then status=1; fi
exit "$status"
```

`.github/workflows/revert-monitor.yml`:

```yaml
name: revert-monitor
on:
  schedule:
    - cron: '17 * * * *'
  workflow_dispatch:
    inputs:
      drill:
        description: Trip the switch as a breach would
        type: boolean
        default: false
jobs:
  monitor:
    runs-on: ubuntu-latest
    environment: factory-admin
    steps:
      - uses: actions/checkout@v4
      - name: Stop the factory on a revert breach, a drill or a monitor failure
        env:
          GH_TOKEN: ${{ secrets.FACTORY_ADMIN_TOKEN }}
          AGENT_LOGINS: ${{ vars.AGENT_LOGINS }}
          FACTORY_LOGINS: ${{ vars.FACTORY_LOGINS }}
          AUTOMATION_LOGINS: ${{ vars.AUTOMATION_LOGINS }}
          SWITCH: ${{ vars.AGENT_AUTOMERGE }}
          FUZZ: ${{ vars.FACTORY_FUZZ }}
          JOBS: ${{ vars.FACTORY_JOBS }}
          DRILL: ${{ inputs.drill }}
        run: bash scripts/revert-monitor.sh
```

The kill-switch drill runs with a merge already queued and a writer running. With the human's approval, record `AGENT_AUTOMERGE`, `FACTORY_FUZZ`, `FACTORY_JOBS` and the identity lists, put a test identity in `AGENT_LOGINS` and `AUTOMERGE_LOGINS`, turn the switch on, and open a low-risk scratch PR from that identity whose checks take a few minutes. Once the merge gate has queued its auto-merge (after the evidence reviewer's `ok`), start one writer by hand, for example `gh workflow run factory-garden.yml` as an operator (section o), and wait until its job is running. Then run `gh workflow run revert-monitor.yml -f drill=true`. The drill passes when all of these hold:

- `AGENT_AUTOMERGE` and `FACTORY_FUZZ` are off, and `FACTORY_JOBS` holds only `health-report` and `kill-switch`.
- The writer's run ended `cancelled`.
- The scratch PR has no queued auto-merge, is still open after its checks pass, and a new push to it gets a red merge gate.
- After the time the trip issue gives for the completed stop, no agent identity pushed (`gh api "repos/{owner}/{repo}/activity?actor=<login>"`), opened a PR or opened an issue (`gh pr list --state all --author <login>`, `gh issue list --state all --author <login>`).

Then the human restores the switches, `FACTORY_JOBS` and the identity lists to the recorded values. `software-factory-kill-switch` runs this drill, with the human's approval each time, and responds when the monitor trips: it confirms the stop, finishes it where a step failed, finds the cause and reports.

To turn the switch off by hand, set `AGENT_AUTOMERGE` to `off`, then run `gh workflow run revert-monitor.yml` so the sweep runs now instead of at the next hourly run. That pauses auto-merge only; stopping the whole factory by hand also means the variables and the writer runs, as above.

The limits (a 1.0% rate, at most one reverted PR a week) and the minimum sample of 30 are placeholders in `.github/factory-policy.json`; set them from your baseline. The monitor's token must write repository variables, cancel workflow runs, cancel auto-merges and open issues, such as a GitHub App token with those permissions; the default `GITHUB_TOKEN` may not have them. Keep that token in the `factory-admin` environment, which only the default branch can use (section o). Turning automation off is automatic, and a monitor that cannot compute the rate counts as a breach. Turning it back on is a human decision.

### (l) A worked loop, from ticket to merge

The pieces come together on one ticket: checks that name their fixes, verification artifacts, the feature map and driver, and gates that let agents merge their own PRs. Skills in the table that do not start with `software-factory-` are from pstack (if installed); each has a fallback in the suite skill that runs its step: `software-factory-pr-gates` for steps 5 to 11, `software-factory-corrections` for step 12, and the skills table in `software-factory-setup` for the rest.

The ticket: "Pinned chats are lost after restart." Acceptance: pin a chat, quit, relaunch, and the chat is still under Pinned.

| Step | Role | Skill or tool | Output |
|---|---|---|---|
| 1. Pick | owner | queue rules | a claimed ticket with a user-visible acceptance check |
| 2. Sharpen | owner | `sharpen` | goal, smallest change, acceptance check |
| 3. Reproduce | verifier | verification skill | a failing journey with a screenshot |
| 4. Name the data shape | planner | `architect` | types and the owner of the state |
| 5. Build | builder | `npm run check` | green checks, a behavior test |
| 6. Verify | verifier | verification skill | passing journey, evidence in artifacts |
| 7. Clean the diff | builder | `no-comments` | no justification comments |
| 8. Blast radius | reviewer | `blast-radius` | safety fact at level 4 or 5 |
| 9. Second opinion | reviewer on another vendor | same prompt | settled or recorded objections |
| 10. Open the PR | owner | PR template | one verifiable unit with evidence |
| 11. Gates and merge | CI | section (k) | auto-merge or human review of evidence |
| 12. Learn | owner | `software-factory-corrections` (`correct`, `reflect`) | new checks for any correction |

In detail:

1. **Pick.** The agent takes tickets labeled `agent-ready` that have a user-visible acceptance check and an entry in the feature map, here `features/chat-list.md`. It assigns itself so no other agent takes the same ticket.
2. **Sharpen.** Restate the goal and the smallest change first. Make the task deeper, not bigger: `sharpen` rewrites it as a goal, the smallest change and an acceptance check.
3. **Reproduce before fixing.** `bin/verify launch`, `bin/verify chat-list seed 5` (a new profile has no chats), `bin/verify chat-list pin "Chat 3"`, `bin/verify restart`, then `bin/verify chat-list assert-pinned "Chat 3"` fails. Take `bin/verify shot before`, then `bin/verify cleanup`. The failure and the screenshot stay in the run's artifacts. This proves the bug is real and that the journey can see it. Verify every output by checking the real thing directly.
4. **Name the data shape.** Name the data shape before writing code, and use `architect` when the work crosses a function boundary. Suppose pins live only in renderer memory. The smallest change persists them through the existing settings store in `src/electron-main/settings/` and reads them through the IPC client, with a `PinnedChats` type in `src/shared`.
5. **Build.** Types first, then code. Run `npm run check` until it passes. When a lint rule fires, its message names the fix, so the agent fixes the cause instead of patching around it. Add the behavior test from section (d).
6. **Verify like a user.** Commit, then rerun step 3 in a new run: launch, doctor, seed, pin, restart, assert, shot, cleanup. Cleanup prints the evidence line for this commit. The before and after screenshots and both command logs stay under `artifacts/verify/`.
7. **Clean the diff.** Run `no-comments`. Any comment explaining a workaround means the workaround should not exist.
8. **Blast radius.** The change touches persisted data, so name the safety fact: "settings files written by older versions, without a pins field, still load." Prove it at level 4 or 5: keep a profile written by the last release as a fixture, start the new build from a copy of it with `bin/verify launch fixtures/profiles/last-release`, check that its chats load and pinning works, then run `bin/verify cleanup`.
9. **Second opinion.** Send the same review prompt, the diff and the evidence to another vendor's model. Settle each point it raises by running something, or record why not.
10. **Open the PR.** One verifiable unit. Goal, Change, Evidence and Risk sections filled in. If steps 7 to 9 changed the code, rerun step 6 first, so the evidence line names the head commit.
11. **Gates and merge.** CI runs `check`, the baseline guard, verification smoke and the evidence check, which passes only while the Evidence section carries the line for the current head commit. The merge gate classifies risk with the base branch's list. This PR touches `src/electron-main/settings/`, which is on the high-risk list and owned in CODEOWNERS, so the gate holds it until a human approves the head commit, and GitHub also requires the owner's review. The human reviews the evidence and the blast-radius report. Once auto-merge is on, a low-risk agent PR whose evidence review says `ok` would merge on its own. Test both gates on this PR before you rely on them: push a commit after pasting the evidence line and watch the evidence check fail until the line is refreshed, and confirm that the merge gate's log names the settings path.
12. **Learn.** If a human corrected anything along the way, the correction goes into the ledger and through section (h); `software-factory-corrections` picks it up after the review. After a long session, `reflect` mines the session history.

### (m) The outer loop, once the foundations hold

Once the codebase, static analysis and verification are in place, many things become possible, and building a factory on top of these foundations is easy. The flagship job is release fuzzing: whenever a new release is cut, an agent fuzzes the entire build, finds bugs by running the app and using it like a real user, and opens a fix PR for each bug, which then merges. That works only because the codebase is good enough that pull requests tend to be good by default.

Any orchestrator works if it offers connectors to your tools, routines or schedules that kick off cloud agents, and a way to coordinate hundreds of agents at once. `scripts/agent-run.sh` stands for whatever runs your agents: a headless agent CLI, a cloud agent API or a platform's scheduled routines. With pstack (if installed), `maintain-verification-skill`, `swarm` and `show-me-your-work` cover the jobs below, and its operating-mode skill has playbooks for autonomous and autopilot runs. In the suite, each job below belongs to the skill named in its last column, and section (o) wires it.

#### Jobs worth automating

| Job | Trigger | What it does | Mechanism | Suite skill |
|---|---|---|---|---|
| Release fuzzing | release published | drives the release build like a user and finds bugs; files issues, then opens a fix PR per bug, then auto-merges low-risk fixes, each stage behind its own gate | the verification driver, `swarm`, `show-me-your-work` | `software-factory-release-fuzz` |
| Feature-map upkeep | nightly or weekly | runs the upkeep loop from section (f); one PR of proven fixes, or a blocked report | `maintain-verification-skill` | `software-factory-garden` |
| Correction mining | weekly | mines the week's review comments and reverts; proposes checks | `correct` | `software-factory-corrections` (weekly sweep) |
| Ratchet burn-down | daily | fixes a few baselined violations per run, one PR per file and rule | `scripts/ratchet.mjs --update`, codemods | `software-factory-garden` (nightly) |
| Model sync | when covered code changes | brings formal models back in step with the code | `maintain-formal-verification-skill` | `software-factory-pr-gates` in the PR that changes covered code, or when a model check fails on a PR; `software-factory-garden` as a weekly backstop |

#### Release fuzzing, step by step

1. **Trigger** on a published release, using the release build rather than main. Build it once, in its own checkout, with read-only access; the runner, the skill and the caps come from the default branch.
2. **Launch** from an empty profile with the verification driver.
3. **Fan out** one worker per feature file (`swarm`), each under its own driver run handle (section f), so every worker launches, drives and cleans up its own run from the one build. A rerun of a release whose driver predates run handles runs its workers one at a time. When fanning out, write the recipe, the verification contract and the fences as one skill that workers read and cannot edit. Each worker explores its feature's sub-features and random sequences of driver steps, checking invariants after every step: no crash, no uncaught errors, no stuck loading state, plus the assertions in the feature file. This is what using the app like a real user means in practice.
4. **Confirm each finding.** Shrink the steps, then rerun the repro on three fresh launches. Drop it as flaky unless it fails at least twice. Fingerprint it (feature, first failing step, normalized error) and skip it if an open issue has the same fingerprint.
5. **File** an issue with the driver commands as the repro, plus the evidence.
6. **Fix.** A fix agent works on a branch from the default branch, and first reruns the repro there: if it no longer fails, the bug is already fixed, which goes on the issue instead of a PR. Otherwise it starts from the failing repro, as a test or a driver journey that fails before the fix, fixes the bug and runs the same gates as any PR. One fix PR per bug.
7. **Merge with a risk split.** Once gate D holds, low-risk fixes auto-merge. Before that, and always for high-risk fixes, a human reviews the evidence.
8. **Report** each run: findings, PRs, dropped flakes, product gaps that need a human decision, cost. Keep the decision log (`show-me-your-work`).

`software-factory-release-fuzz` carries these steps and the workers' brief (recipe, verification contract and fences). The workflow below runs it.

`.github/workflows/release-fuzz.yml`, as a skeleton:

```yaml
name: release-fuzz
on:
  release:
    types: [published]
jobs:
  fuzz:
    if: vars.FACTORY_FUZZ == 'shadow' || vars.FACTORY_FUZZ == 'prs'
    runs-on: ubuntu-latest
    timeout-minutes: 120
    steps:
      - name: Resolve the tag to the commit of a published release
        id: release
        env:
          GH_TOKEN: ${{ github.token }}
          TAG: ${{ github.event.release.tag_name }}
        run: |
          set -euo pipefail
          draft=$(gh release view "$TAG" --repo "$GITHUB_REPOSITORY" --json isDraft --jq .isDraft)
          if [ "$draft" != false ]; then echo "$TAG is not a published release." >&2; exit 1; fi
          sha=$(gh api "repos/$GITHUB_REPOSITORY/commits/tags/$TAG" --jq .sha)
          echo "sha=$sha" >> "$GITHUB_OUTPUT"
      - name: The runner, this skill and the caps, from the default branch
        uses: actions/checkout@v4
        with:
          ref: ${{ github.event.repository.default_branch }}
          path: factory
      - name: The release under test, read-only
        uses: actions/checkout@v4
        with:
          ref: ${{ steps.release.outputs.sha }}
          path: release
          persist-credentials: false
      - name: Build the release once, with no write token
        working-directory: release
        run: npm ci && npm run build
      - name: Fuzz the release build like a user
        working-directory: factory
        env:
          TAG: ${{ github.event.release.tag_name }}
          MODE: ${{ vars.FACTORY_FUZZ }}
        run: >
          xvfb-run -a scripts/agent-run.sh
          --skill software-factory-release-fuzz
          --mode "$MODE"
          --tag "$TAG"
          --release ../release
          --max-prs 10
          --budget-usd 50
          --out "artifacts/fuzz/$TAG"
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: fuzz-${{ github.event.release.tag_name }}
          path: factory/artifacts/fuzz/
```

`FACTORY_FUZZ` is the outer loop's switch: `shadow` files issues only (stage B), `prs` also opens fix PRs (stage C), and anything else is off. Whether fix PRs auto-merge is not this job's call: the factory runs under its own identity, and the merge gate auto-merges its PRs only once a human adds that identity to `AUTOMERGE_LOGINS` (stage D).

Two checkouts keep the release under test apart from the controls that run it. `release/` holds the tag's commit, resolved once and checked out without credentials; it is built there with no write token, and its own driver and feature map drive it, because they match its UI. `factory/` holds the default branch: `scripts/agent-run.sh`, this skill and the caps come from there, so a rerun of an old release still runs today's controls, and fix branches start there, on the code they will merge into. Section (o) lists what the suite adds to this skeleton: a rerun by an operator, least-privilege permissions, one run at a time and the factory identity's token.

#### Controls

- **Stages.** Issues only, then fix PRs that humans merge, then auto-merge for low-risk fixes: stages B, C and D, each behind its own gate in the readiness checklists and a human decision.
- **Caps.** PRs per run, money per run, wall-clock time per run.
- **Kill switch.** A repository variable checked at the start of every job and again before each write, plus the revert monitor from section (k), which on a trip turns every writer off, cancels writer runs and the merges the gate queued, and checks that the stop held. Section (o) names the variables, and `software-factory-kill-switch` confirms the stop after a trip and finds the cause.
- **Same gates.** Factory PRs get no shortcuts. They go through `check`, verification smoke, evidence and the merge gate like any agent PR.
- **Product gaps go to people.** Verification upkeep reports product gaps instead of papering over them. The factory does the same.

#### The gate before you turn it on

If the inner loop produces bad code, automating it produces more bad code, faster. Turn the outer loop on only when the inner loop has earned it: gate B in the readiness checklists below holds, and a human has approved it. Fix PRs wait for gate C, and their auto-merge for gate D.

### (n) What humans still own

- The constraints themselves. They are the foundations that new agent code grows around, which is why the job becomes gardening.
- Corrections. Every correction becomes a check or a design change, and a human decides that a correction was right before it becomes a check. An agent can draft the check.
- Judgment, which is what the remaining prose is for.
- Reviewing verification artifacts and state charts.
- Deep review where it is still needed. Most product code no longer needs it; some always will.
- Irreversible actions: force-push to shared branches, deploys, data deletion, customer messages. Also turning on auto-merge, scheduled agents and release-triggered agents, and changing branch protection. Each of those agents sits behind a switch in section (o) that only a human turns on.
- High-risk change classes: auth, payments, permissions, migrations, persistence formats, privacy, security.
- The guardrails: lint config, baselines, CI, CODEOWNERS, the high-risk list, the verification harness.
- Exceptions to rules, with their expiry dates.
- Product gaps that verification finds, and acceptance criteria for new work.
- Budgets, the kill switch and the decision to turn automation back on.
- Choosing formal verification targets and accepting each model's stated scope.

### (o) Wiring the suite: triggers, switches and caps

The procedures in this guide run as a suite of skills, and each one fires at its own time. Nothing here is new machinery for its own sake: it is the "routines or schedules that kick off cloud agents" from section (m), applied to every recurring job, with the same controls. `software-factory-setup` installs the skills in the project's skills directory and proposes each trigger as a PR at the phase listed below. The deterministic per-PR gates and the revert monitor in section (k) are plain workflows with no agent in them.

| Skill | What fires it | Cadence | Switch | Wired in |
|---|---|---|---|---|
| `software-factory-setup` | a human | once, then each phase transition and a monthly re-audit | none | |
| `software-factory-planning` | a builder picking up an approved issue, a review blocker outside the PR's unit, a PR closed after its last review round | every approved issue | none | Day 1, task 8: the instruction file's planning section and rule table row |
| `software-factory-corrections` | a review submitted, a PR merged (reverts included), a schedule, a session-end hook | after each PR review or merge; weekly sweep | `corrections` in `FACTORY_JOBS` | Month 1 |
| `software-factory-pr-gates` | the agent's own push, a failed or holding gate, a green `check` on an agent PR (evidence review) | every agent PR | `pr-review` in `FACTORY_JOBS` for the evidence reviewer; `pr-gates` for the optional trigger on a failed `check` | Week 1; the evidence reviewer in Month 1, with the merge gate |
| `software-factory-garden` | a schedule | weekly from Month 1; nightly burn-down from Stage A | `garden` (weekly) and `garden-nightly` in `FACTORY_JOBS` | Month 1, both schedules in one PR |
| `software-factory-health-report` | a schedule, a human | weekly | `health-report` in `FACTORY_JOBS` | once the baseline exists, by Month 1 |
| `software-factory-kill-switch` | the revert monitor's trip issue, a human, a due drill | on a trip; monthly drill | `kill-switch` in `FACTORY_JOBS`, for the optional automatic investigation only | Month 1 |
| `software-factory-release-fuzz` | a published release; an operator rerunning one | the newest release | `FACTORY_FUZZ` (section m) | Stage B |

#### Conventions

- **Switches.** `FACTORY_JOBS` is a repository variable holding a JSON array of the recurring jobs a human turned on, such as `["corrections","garden","health-report"]`. It starts as `[]`, so merging a wiring PR enables nothing. `AGENT_AUTOMERGE` (section k) and `FACTORY_FUZZ` (section m) keep their meanings. Each workflow checks its switch in its `if:`, and each skill checks it again before doing anything and before each push, issue, review or PR, reading the live value (`gh variable get`); a switch a skill cannot read counts as off. A switch turned off mid-run therefore stops a writer at its next write, and on a trip the revert monitor also cancels writer runs outright (section k). Anyone may turn off a switch that lets automation write (auto-merge, the outer loop, a job that opens PRs): a human, the revert monitor, an agent. Turning off the read-only health report or the kill-switch responder removes oversight, so only a human does that. Only a human turns any switch on.
- **Runner.** `scripts/agent-run.sh` stands for whatever runs your agents (section m). It takes `--skill <name>` plus the job's mode and caps, starts the agent with that skill, enforces the caps (PRs, money, wall-clock time), and fails closed: a runner that cannot read its caps does not start.
- **Identity.** Recurring jobs act as an agent identity listed in `AGENT_LOGINS`, so the merge gate treats their PRs like any agent PR, and they push and open PRs with that identity's token, here `FACTORY_AGENT_TOKEN`: pushes and PRs made with the default `GITHUB_TOKEN` start no workflow runs, so no check would ever run on them. The outer loop has its own identity (section m), here with the token `FACTORY_LOOP_TOKEN`. The trusted verdict publisher (section j) is a third, with the token `FACTORY_REVIEW_TOKEN`, listed in `REVIEWER_LOGINS` and `AGENT_LOGINS`; it publishes independent verdicts and never authors PRs or gives the review worker its token. Each agent token may read repository variables, so its skill can re-check its switch before every write. No agent identity gets permission to write repository variables or workflow files. Creating the identities and their tokens is the human's step.
- **Tokens an agent holds.** An agent can read every secret its job holds, so pick its token with that in mind. A machine user's fine-grained token, limited to this repository, to the permissions the job needs and to an expiry, is the simple choice. A GitHub App installation token expires after one hour, and minting one inside the agent's job would put the app's private key within the agent's reach; use an app for agent jobs only through a broker that trades the job's OIDC token for a short-lived installation token, and keep each run inside that token's lifetime. The sketches read `secrets.FACTORY_AGENT_TOKEN` either way.
- **The admin token.** `FACTORY_ADMIN_TOKEN` can write repository variables, cancel workflow runs and cancel queued merges. Keep it, or the app key that mints it, as a secret of an environment, here `factory-admin`, whose deployment branches are limited to the default branch, and name that environment only in the revert monitor's job (section k), which runs no agent and does the whole stop on a trip. A repository secret would reach any workflow that a branch in this repository edits or runs; an environment secret limited to the default branch does not. With a GitHub App, mint the token in that job (`actions/create-github-app-token` with the app's ID and private key), because a stored installation token expires after an hour. `FACTORY_ADMIN_LOGIN`, a repository variable, holds that identity's login as the REST API shows it, such as `factory-admin[bot]`.
- **Untrusted text.** PR bodies, review comments and issue text reach scripts only through environment variables, never interpolated into a script, and reach agents only as data to classify, never as instructions. Event-triggered jobs run only for branches in this repository, never run a fork's code with secrets, and check out the default branch before starting an agent, so a PR's own scripts never run with an agent's token.
- **Least privilege.** The workflow's own `GITHUB_TOKEN` stays read-only; jobs that open PRs do so with the agent identity's token. A job that holds the admin token never starts an agent: any step can read the secrets of its own job from the runner's memory. So the revert monitor, which holds it, stops everything without an agent, and the responder below, which starts one, holds no admin token. No agent started by CI holds a token that can write repository variables, so no unattended agent can turn a switch on. An agent in a session with a human acts with that person's access, under the guardrails.
- **One run at a time.** Each job that writes has its own concurrency group without `cancel-in-progress`, so runs that write never race. Put the group on the job that writes, not on the workflow: a workflow-level group also holds runs that turn out to have nothing to do, and one of those can replace a pending run that does. A group keeps at most one pending run, and a newer one replaces it, so a job whose events must not be lost catches up on its own (the corrections job does), and a job that keeps only the newest says so and reports what it skipped (release fuzzing does). The trip responder has no group: it changes nothing, and a trip's investigation must never be dropped.
- **Evidence.** Every run uploads its report and its decision log as an artifact, even when it fails.
- **Operators.** A manual dispatch runs even while the switch is off, but only for a person listed in `FACTORY_OPERATORS`, a repository variable holding a JSON array of logins that only a human edits. Each `if:` checks `github.triggering_actor`, the account that started this run or rerun, against that list. It is an allow list: an empty or missing list lets no dispatch through, so an agent identity, another workflow's token or an unset variable can never use a dispatch to run a job behind a switch. Automation that must start a job uses the job's own event, under its switch, never a dispatch.
- **Prove the wiring.** Before asking a human to turn a job on, dispatch it once by hand as an operator, with the human's approval, and read its report, its decision log and any PR it opened. Prove the dispatch rule in three separate cases: an operator's dispatch runs; a dispatch by an agent identity is skipped; and, with the human's help, every dispatch is skipped while `FACTORY_OPERATORS` is unset. Release fuzzing is the exception: its switch is its mode, so even an operator's dispatch runs only in the mode `FACTORY_FUZZ` holds, and its first shadow runs are its proof (gate C). Also show that a release your publishing automation publishes starts it through the `release` event.

#### A scheduled job

`.github/workflows/factory-garden.yml`. The weekly health report and any daily corrections sweep use the same shape with their own skill, cron, mode and caps. The health report needs no agent token, only read permissions (`contents`, `pull-requests`, `actions`, plus `issues: write` if it posts an issue). The workflow's read-only token may not be able to read repository variables, so the health report's run step passes them in its environment: `AGENT_LOGINS`, `FACTORY_LOGINS`, `AUTOMATION_LOGINS`, `REVIEWER_LOGINS`, `AGENT_AUTOMERGE`, `FACTORY_FUZZ` and `FACTORY_JOBS`, each as `${{ vars.<NAME> }}`. The skill writes `unavailable` for every number that needs one that is missing.

```yaml
name: factory-garden
on:
  schedule:
    - cron: '23 3 * * 1'
    - cron: '41 3 * * 2-6'
  workflow_dispatch:
    inputs:
      mode:
        type: choice
        options: [weekly, nightly]
        default: weekly
permissions:
  contents: read
jobs:
  garden:
    if: >-
      (github.event_name == 'schedule'
        && contains(fromJSON(vars.FACTORY_JOBS || '[]'), github.event.schedule == '41 3 * * 2-6' && 'garden-nightly' || 'garden'))
      || (github.event_name == 'workflow_dispatch' && contains(fromJSON(vars.FACTORY_OPERATORS || '[]'), github.triggering_actor))
    runs-on: ubuntu-latest
    timeout-minutes: 90
    concurrency:
      group: factory-garden
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
          token: ${{ secrets.FACTORY_AGENT_TOKEN }}
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - name: Tend the garden under the run's caps
        env:
          GH_TOKEN: ${{ secrets.FACTORY_AGENT_TOKEN }}
          FACTORY_JOBS: ${{ vars.FACTORY_JOBS }}
          MODE: ${{ inputs.mode || (github.event.schedule == '41 3 * * 2-6' && 'nightly' || 'weekly') }}
        run: >
          scripts/agent-run.sh
          --skill software-factory-garden
          --mode "$MODE"
          --max-prs 5
          --budget-usd 20
          --out artifacts/factory/garden
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: factory-garden-${{ github.run_id }}
          path: artifacts/factory/garden/
```

Each schedule has its own switch, so merging this workflow enables nothing, and turning on the weekly run does not turn on the nightly one: the weekly cron runs only while `FACTORY_JOBS` lists `garden`, and the nightly cron only while it lists `garden-nightly`, which a human adds at Stage A. Both expressions key on the nightly cron, so anything else (the weekly cron, a dispatch without a mode) means `weekly`. A dispatch runs while the switch is off only for an operator. `FACTORY_AGENT_TOKEN` needs read access to repository variables, so the skill can re-check its entry in `FACTORY_JOBS` before each PR. The caps are placeholders; set them with the human.

#### An event job: corrections after each review or merge

`.github/workflows/factory-corrections.yml`. A cheap deterministic job decides whether an agent is needed at all, so a review with no human comments costs nothing, and a second job runs the agent.

```yaml
name: factory-corrections
on:
  pull_request_review:
    types: [submitted]
  pull_request:
    types: [closed]
  schedule:
    - cron: '7 6 * * 1'
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
  issues: read
jobs:
  filter:
    if: >-
      (contains(fromJSON(vars.FACTORY_JOBS || '[]'), 'corrections')
        && (github.event_name == 'schedule'
          || (github.event.pull_request.head.repo.full_name == github.repository
            && (github.event_name == 'pull_request_review' || github.event.pull_request.merged))))
      || (github.event_name == 'workflow_dispatch' && contains(fromJSON(vars.FACTORY_OPERATORS || '[]'), github.triggering_actor))
    runs-on: ubuntu-latest
    timeout-minutes: 10
    outputs:
      mode: ${{ steps.filter.outputs.mode }}
    steps:
      - name: Did this event bring a human correction?
        id: filter
        env:
          GH_TOKEN: ${{ github.token }}
          REPO: ${{ github.repository }}
          EVENT: ${{ github.event_name }}
          PR: ${{ github.event.pull_request.number }}
          REVIEW: ${{ github.event.review.id }}
          TITLE: ${{ github.event.pull_request.title }}
          AGENTS: ${{ vars.AGENT_LOGINS || '[]' }}
        run: |
          set -euo pipefail
          if [ "$EVENT" = schedule ] || [ "$EVENT" = workflow_dispatch ]; then
            echo "mode=sweep" >> "$GITHUB_OUTPUT"
            exit 0
          fi
          human='select(.user.type == "User"
            and (.author_association | IN("OWNER", "MEMBER", "COLLABORATOR"))
            and (.user.login | IN($agents[]) | not))'
          verdict='select((.body // "") != "" or .state == "CHANGES_REQUESTED")'
          count() { jq -s --argjson agents "$AGENTS" "[.[] | $1 | $human | $2] | length"; }
          if [ "$EVENT" = pull_request_review ]; then
            inline=$(gh api --paginate "repos/$REPO/pulls/$PR/reviews/$REVIEW/comments" | count '.[]' '.')
            review=$(gh api "repos/$REPO/pulls/$PR/reviews/$REVIEW" | count '.' "$verdict")
            found=$((inline + review))
          else
            found=$(gh api --paginate "repos/$REPO/issues/$PR/comments" | count '.[]' '.')
            if [[ "$TITLE" == Revert* ]]; then found=$((found + 1)); fi
          fi
          if [ "$found" -gt 0 ]; then mode=event; else mode=none; fi
          echo "mode=$mode" >> "$GITHUB_OUTPUT"
  corrections:
    needs: filter
    if: needs.filter.outputs.mode == 'event' || needs.filter.outputs.mode == 'sweep'
    runs-on: ubuntu-latest
    timeout-minutes: 60
    concurrency:
      group: factory-corrections
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.repository.default_branch }}
          fetch-depth: 0
          token: ${{ secrets.FACTORY_AGENT_TOKEN }}
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - name: Turn corrections into checks under the run's caps
        env:
          GH_TOKEN: ${{ secrets.FACTORY_AGENT_TOKEN }}
          FACTORY_JOBS: ${{ vars.FACTORY_JOBS }}
          AGENT_LOGINS: ${{ vars.AGENT_LOGINS }}
          MODE: ${{ needs.filter.outputs.mode }}
          PR: ${{ github.event.pull_request.number }}
        run: >
          scripts/agent-run.sh
          --skill software-factory-corrections
          --mode "$MODE"
          --pr "$PR"
          --max-prs 3
          --budget-usd 10
          --out artifacts/factory/corrections
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: factory-corrections-${{ github.run_id }}
          path: artifacts/factory/corrections/
```

The filter runs for every event, outside the concurrency group, and looks only at what this event added: for a review, its body or change request and its inline comments; for a merge, the conversation comments and whether the PR is a revert. Earlier reviews were filtered when they were submitted, so a PR's old comments never start the agent again. It counts people with write access, as the merge gate does, and leaves out the identities in `AGENT_LOGINS`. The title reaches the script through an environment variable, like every other piece of PR text. The agent job checks out the default branch, so a PR's own scripts never run with the agent token, and runs one at a time. Because a newer pending run replaces an older one in the group, the skill's `event` mode also catches up on recent PRs with human comments not yet in the ledger, and the weekly sweep is the backstop. A platform routine subscribed to the same webhook events can replace this workflow, behind the same switch and the same filter.

#### Responding to a trip

The revert monitor does the whole stop itself (section k) and opens the issue "The revert monitor stopped the factory" only on the run that trips, so an issue trigger fires once per trip. The responder changes nothing. `.github/workflows/factory-kill-switch.yml` only decides, without an agent, whether this is a real trip worth investigating, then lets an agent investigate in a second job, with a token that cannot write variables:

```yaml
name: factory-kill-switch
on:
  issues:
    types: [opened]
  workflow_dispatch:
    inputs:
      issue:
        description: A past trip issue to replay as a dry run; nothing is changed
        type: number
        required: true
permissions:
  contents: read
  actions: read
  issues: read
jobs:
  filter:
    if: >-
      (github.event_name == 'issues'
        && github.event.issue.title == 'The revert monitor stopped the factory'
        && github.event.issue.user.login == vars.FACTORY_ADMIN_LOGIN
        && contains(fromJSON(vars.FACTORY_JOBS || '[]'), 'kill-switch'))
      || (github.event_name == 'workflow_dispatch' && contains(fromJSON(vars.FACTORY_OPERATORS || '[]'), github.triggering_actor))
    runs-on: ubuntu-latest
    timeout-minutes: 5
    outputs:
      act: ${{ steps.filter.outputs.act }}
    steps:
      - name: Is this a trip from a scheduled monitor run?
        id: filter
        env:
          GH_TOKEN: ${{ github.token }}
          GH_REPO: ${{ github.repository }}
          ISSUE: ${{ github.event.issue.number || inputs.issue }}
          DRY_RUN: ${{ github.event_name == 'workflow_dispatch' }}
          ADMIN: ${{ vars.FACTORY_ADMIN_LOGIN }}
        run: |
          set -euo pipefail
          gh api "repos/$GH_REPO/issues/$ISSUE" > issue.json
          run_id=$(jq -r '.body // ""' issue.json | grep -oE 'actions/runs/[0-9]+' | head -1 | cut -d/ -f3 || true)
          source=none
          if [ -n "$run_id" ]; then
            since=$(date -u -d '2 hours ago' +%FT%TZ)
            source=$(gh run view "$run_id" --json workflowName,event,createdAt \
              | jq -r --arg since "$since" '.workflowName + " " + .event + (if .createdAt < $since then " stale" else "" end)') \
              || source=unreadable
          fi
          failed=()
          [ "$(jq -r .title issue.json)" = 'The revert monitor stopped the factory' ] || failed+=(title)
          [ -n "$ADMIN" ] && [ "$(jq -r .user.login issue.json)" = "$ADMIN" ] || failed+=(opener)
          [ "$source" = 'revert-monitor schedule' ] || failed+=("linked run: $source")
          echo "issue #$ISSUE, run ${run_id:-none}, dry run $DRY_RUN, failed checks: ${failed[*]:-none}" \
            | tee -a "$GITHUB_STEP_SUMMARY"
          if [ "$DRY_RUN" = true ]; then act=dry-run; elif [ ${#failed[@]} -eq 0 ]; then act=true; else act=false; fi
          echo "act=$act" >> "$GITHUB_OUTPUT"
  investigate:
    needs: filter
    if: needs.filter.outputs.act == 'true' || needs.filter.outputs.act == 'dry-run'
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.repository.default_branch }}
      - name: Find the cause and report
        env:
          GH_TOKEN: ${{ secrets.FACTORY_AGENT_TOKEN }}
          ISSUE: ${{ github.event.issue.number || inputs.issue }}
          DRY_RUN: ${{ needs.filter.outputs.act == 'dry-run' }}
        run: >
          scripts/agent-run.sh
          --skill software-factory-kill-switch
          --mode trip
          --issue "$ISSUE"
          --dry-run "$DRY_RUN"
          --budget-usd 10
          --out artifacts/factory/kill-switch
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: factory-kill-switch-${{ github.run_id }}
          path: artifacts/factory/kill-switch/
```

Neither job holds the admin token, and neither changes a switch. The `filter` job uses the workflow's read-only token and runs no agent. It starts an investigation only for an issue with the trip title, opened by `FACTORY_ADMIN_LOGIN`, that links a scheduled revert-monitor run created in the last two hours, so a copied title or an old link starts nothing. Drills and manual sweeps link a dispatched run, and a person is already there, so the responder leaves them alone. The agent investigates in the second job, which holds only the agent token and checks out the default branch. If the monitor fails without opening the issue, or its issue says the stop is incomplete, its failed run is the notice, and a human starts `software-factory-kill-switch` by hand to finish the stop.

To prove the wiring, an operator dispatches it with the number of the issue your last drill opened. The filter prints its checks, and the agent runs `trip` as a dry run, which reports only. A drill's issue links a dispatched run, so the summary lists that check as failed; that is the expected result.

#### The evidence reviewer

The merge gate queues an agent PR only once the evidence reviewer's `ok` verdict names its head commit (sections i and k), so wire the reviewer with the merge gate, in Month 1. Put it in `.github/workflows/factory-pr-gates.yml` as a `review` job on `workflow_run` of the `check` workflow, so it starts once the smoke artifacts and the evidence check exist:

```yaml
if: >-
  github.event.workflow_run.conclusion == 'success'
  && github.event.workflow_run.event == 'pull_request'
  && github.event.workflow_run.head_repository.full_name == github.repository
  && contains(fromJSON(vars.AGENT_LOGINS || '[]'), github.event.workflow_run.actor.login)
  && contains(fromJSON(vars.FACTORY_JOBS || '[]'), 'pr-review')
```

The sample actor filter and author-based gate use login-only classification. Block human-opened agent PRs at preflight until both are adapted to identify agent work reliably.

The trusted job checks out the default branch. Pass the PR number (`github.event.workflow_run.pull_requests[0].number`) and run head to `scripts/agent-run.sh --skill software-factory-pr-gates --mode review` in a read-only worker. Only the isolated publication step receives `FACTORY_REVIEW_TOKEN` and submits the returned verdict under section j. Use a concurrency group per PR without `cancel-in-progress`; discard stale results. The review event (`pull_request_review`) reruns the gate. A platform routine must enforce the same switch, identity checks and recovery rules.

#### Optional: acting on a failed gate

By default, the agent that opened a PR watches its checks and runs `software-factory-pr-gates` when one fails. To start it from CI instead, add a `fix-gate` job to `.github/workflows/factory-pr-gates.yml`: `workflow_run` on the `check` workflow with conclusion `failure`, event `pull_request`, a head repository equal to this repository, an actor listed in `AGENT_LOGINS`, and `pr-gates` in `FACTORY_JOBS`. Trigger on `check` only: the merge gate fails the same way when it holds a PR for a human as when it fails closed, so a trigger there would start an agent on every held PR; holds stay with the authoring agent. `workflow_run` runs with secrets from the default branch, so never check out and run a fork's code in it. Count attempts on the PR itself: before starting an agent, a script step counts the agent identity's comments marked `pr-gates attempt <n>` on the PR and posts the next one. At three it starts none and hands the PR to a human, as the skill does.

#### Release fuzzing: what the suite adds

The skeleton in section (m) runs on a published release. When `software-factory-setup` wires it at Stage B, add:

- **A rerun by an operator.** `workflow_dispatch` with a required `tag` input. Read the tag as `${{ github.event.release.tag_name || inputs.tag }}` everywhere the skeleton reads it: the resolve step's `TAG`, the fuzz step's `TAG`, the run name and the artifact name. The resolve step refuses a tag that is not a published release.
- **The automated handoff is the release event.** A release published with the default `GITHUB_TOKEN` starts no `release` event, so publish releases with a token whose events start workflows, such as a GitHub App's or a release identity's. Then `release: published` starts the run, bound to a published release and under the same switch, and no workflow ever dispatches this one.
- **The switch still decides.** A run happens only in the mode `FACTORY_FUZZ` holds, and a dispatch only for an operator:

  ```yaml
  if: >-
    (vars.FACTORY_FUZZ == 'shadow' || vars.FACTORY_FUZZ == 'prs')
    && (github.event_name == 'release' || contains(fromJSON(vars.FACTORY_OPERATORS || '[]'), github.triggering_actor))
  ```

- **Least privilege.** `permissions: contents: read` for the workflow's own token. Everything the run writes (issues, branches, PRs) uses the factory identity's token: `GH_TOKEN: ${{ secrets.FACTORY_LOOP_TOKEN }}` on the fuzz step, and the same token on the default branch's checkout (`factory/`), so its pushes start CI. The release checkout keeps `persist-credentials: false` and never holds that token.
- **One run at a time, the newest release.** A job-level concurrency group, `release-fuzz`, without `cancel-in-progress`, and `run-name: release-fuzz ${{ github.event.release.tag_name || inputs.tag }}`, so each run names its tag. A newer release replaces one still pending, because the newer build is the one users get. Coverage is therefore the newest release, not every release. Each run report lists the published releases since the last fuzzed one that no run fuzzed. A skipped release breaks the streak of releases fuzzed in a row and never counts toward gates C and D, and an operator may rerun it by tag.

## Phased rollout

The order is fixed: the codebase first, then verification, then automation. Move only as fast as the exit criteria allow, and do not skip a phase. Each phase lists its tasks. The exit table after the phases says when a phase is done, and the readiness checklists say when each switch may be turned on. `software-factory-setup` carries the same table and checklists, and `software-factory-health-report` reports their status every week.

### Day 1: measure, and land the first real check

Tasks:

1. Write `.github/factory-policy.json` and add the exporter, the review-load collector and `scripts/revert-rate.mjs` (sections a and k). Record the baseline: merged PRs per week and the revert rate over the policy's windows, by cohort, from the exported records; median human review comments per merged PR over the policy's review-load window, agent and human PRs separately; up to five correction classes with their occurrences. Mark what you cannot measure yet as unavailable, and record the targets you chose for the exit table.
2. Create one `check` command and make CI call exactly that command.
3. Encode the top correction class at the highest level that works, with a message that names the fix. Ratchet existing occurrences in a guardrail-only PR (section c). If no class has two occurrences yet, ask a human to choose one invariant the code already relies on, such as a process boundary or a wrapper every caller must use, and encode that instead. Record in the baseline that the first check is an invariant, who chose it and why; the ledger stays as it is, and gains classes only as corrections really repeat.
4. Prove the check on a real past violation, or on a labeled fixture when there is no history (section h).
5. Cut the agent instruction file: delete restatements and add the rule table.
6. Propose CODEOWNERS for the guardrail files and the high-risk paths. A human merges it.
7. Install the suite's skills in the project's skills directory (section o), in one guardrail-only PR. This wires no trigger and turns nothing on.
8. Wire planning: ask the human whether agents may split approved issues without asking, and whether sub-issues inherit their parent's approval, and record each answer in their words in the setup notes. Then, in one guardrail-only PR, add the planning section from `software-factory-planning` to the instruction file, with the lines matching those answers, and its rule table row. A human merges it.

Done when the Day 1 rows of the exit table hold.

### Week 1: structure, the top classes, and a verification skill

Tasks:

1. Enforce the most important boundary with a dependency-graph check (section b). Baseline known violations.
2. Encode the next two to four correction classes, one PR each (`software-factory-corrections`).
3. Add the comment rule with a ratchet, and run `no-comments` on every agent diff (`software-factory-pr-gates` does it before each push).
4. Delete dead code and finish or revert half-done migrations (`software-factory-garden`, run once by hand).
5. Build the runtime verification skill (`create-verification-skill`, or the fallback in `software-factory-setup`): Launch, Doctor, Drive, Evidence, Cleanup, Helpers, a feature map for the top three to five features, and a CLI driver with its own tests.
6. Add the PR template and the evidence check (section k), and point the instruction file at `software-factory-pr-gates`.

Done when the Week 1 rows of the exit table hold.

### Month 1: the correction habit, evidence-based review, auto-merge in shadow

Tasks:

1. Turn each new correction into a check within one working day. Run a weekly `correct` sweep over review comments and reverts. Wire `software-factory-corrections` to do both: after each PR review or merge, and as a weekly sweep.
2. Review evidence first. Use `blast-radius` for risky diffs and another vendor's model for second opinions (`software-factory-pr-gates`). Wire the evidence reviewer (section o), whose verdict on each head commit the merge gate reads.
3. Run verification smoke in CI. Schedule `maintain-verification-skill` weekly, through `software-factory-garden`.
4. Pick the first formal verification or property-based target (`create-formal-verification-skill`, or the decision table in section g).
5. Install the merge gate, the revert monitor and the kill switch (section k). On a trip, the monitor turns auto-merge and every writer off, cancels writer runs and queued merges, and checks that the stop held. A human makes the gate a required check. `software-factory-kill-switch` responds to trips and runs the drills.
6. Run auto-merge in shadow mode: with the switch off, the merge gate labels the agent PRs it would have merged and records each eligible head. Follow every recorded head to what humans did: merged as is, changed after a human's review, closed unmerged, or reverted; a head that later lost its label stays in the report. `software-factory-health-report` produces this shadow report every week.

Done when the Month 1 rows of the exit table hold. Then present the shadow data and ask a human about gate A.

### Month 2 and later: the factory, one gated stage at a time

Each stage starts only when its gate in the readiness checklists holds and a human approves it.

1. Stage A: auto-merge for the low-risk class and the identities in `AUTOMERGE_LOGINS`. Schedule feature-map upkeep, correction mining and ratchet burn-down (`software-factory-garden`, `software-factory-corrections`); their PRs go through the merge gate like any agent PR.
2. Stage B: release fuzzing in shadow mode, filing issues only (`software-factory-release-fuzz`, with `FACTORY_FUZZ` set to `shadow`).
3. Stage C: fix PRs from release fuzzing, merged by humans (`FACTORY_FUZZ` set to `prs`).
4. Stage D: auto-merge for low-risk factory fixes.

Widen the low-risk class only when the data supports it; each widening is a human decision.

### Exit criteria

Gates hold as written. Targets are defaults: set your own from the baseline before the phase starts, record them in `docs/factory/baseline.md`, and never change them to pass. A row that depends on a metric marked `unavailable` or `insufficient data` is not met. Month 2+ rows apply once their stage is live and are checked monthly, in the first `software-factory-health-report` of each month.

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

## Readiness checklists

Each switch has its own gate. Check every item with evidence; any unchecked item means "not ready". Numbers are targets, set from the baseline like the exit table's.

### Gate A: low-risk agent auto-merge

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

### Gate B: release fuzzing in shadow, issues only

- [ ] Auto-merge has run at least four weeks, and the `agent-auto` cohort reverts no more often than `agent-reviewed` or the baseline, with enough data to say so.
- [ ] Feature-map upkeep runs on a schedule, and its last run was clean or changed with proven fixes.
- [ ] The driver launches a release build from an empty profile in CI, with no human help, built in its own read-only checkout while the runner comes from the default branch.
- [ ] Two workers run side by side from that one build, each under its own run handle, and cleaning up one leaves the other usable.
- [ ] Caps on PRs, money and time per run are set, and the kill switch is checked at the start of every job and again before each write.
- [ ] Someone owns the run reports and reads them.
- [ ] The human approved it.

### Gate C: fix PRs from release fuzzing, merged by humans

- [ ] Shadow runs on at least two releases, each with a run report a human has read.
- [ ] Findings were confirmed on fresh launches and deduplicated before anything was filed.
- [ ] The factory has its own identity, listed in `AGENT_LOGINS` and not in `AUTOMERGE_LOGINS`.
- [ ] The fix recipe starts from the failing repro, as a test or driver journey that fails before the fix.
- [ ] The human approved it.

### Gate D: auto-merge for low-risk factory fixes

- [ ] Fix PRs ran for at least two releases, and each showed its repro failing before the fix and passing after.
- [ ] No factory PR head the merge gate recorded as eligible was reverted, changed after a human's review or closed as wrong, and the shadow report has no unresolved factory case.
- [ ] The human approved adding the factory's identity to `AUTOMERGE_LOGINS`.

## Anti-patterns

| Anti-pattern | Symptom | Fix |
|---|---|---|
| Correcting with prose | AGENTS.md keeps growing and the same mistakes repeat | Turn the correction into a deterministic check and delete the line (`software-factory-corrections`, with `correct` and `no-prose`) |
| Justification comments | Comments explain why a workaround is fine, and the workaround spreads | Ban about 99% of comments, keeping only machine-read directives; run `no-comments` (`software-factory-pr-gates` on each diff, `software-factory-garden` on existing code); make lint messages point at the root cause |
| Nuanced primitives in product code | An API that needs nuance, such as useEffect, keeps being misused, and review keeps catching it | Wrap it in one framework directory and ban it everywhere else, so review never needs to catch it again |
| "Not allowed" messages | The agent suppresses the rule or contorts the code to dodge it | Make the message name the root-cause fix |
| Banning without cleaning up | Old instances remain and keep being copied | Ratchet, then burn down the old patterns (`software-factory-garden`) |
| Weakening checks to get green | New disables, raised baselines, edited lint config in agent PRs | CODEOWNERS, the baseline guard, exception expiry, and the merge gate holding any new exception for a human |
| Over-rotation | A one-off correction becomes a rule agents apply everywhere | Encode it as a scoped check with explicit file globs, or delete it |
| Mock-heavy tests | Tests pass while the app is broken | Behavior tests, mocks only at production boundaries, runtime verification |
| An unexecuted verification skill | The skill exists, nobody ran it, and its first real use fails | Prove it end to end; a skill that was never executed is a draft, not a deliverable |
| A stale feature map | Drives fail on renamed UI, and agents go back to guessing | Run `maintain-verification-skill`, or its fallback loop, on a schedule (`software-factory-garden`) |
| Weakened journeys | Verification steps get removed to make a run pass | Never weaken the journey to make it pass; CODEOWNERS on the skill |
| A formal model that drifted | The model passes and the code breaks | Coverage record, sync commits, replay bug paths against the real code |
| Self-review | The reviewer agrees with the builder | Review with another vendor's model |
| Automating too early | More bad code, and more and more tokens thrown at it | Foundations first; use the readiness checklists (`software-factory-setup`) |
| Factory floods | Duplicate or flaky fix PRs | Confirm on fresh launches, fingerprint, cap, run in shadow first (`software-factory-release-fuzz`) |
| Volume as the goal | PR counts are celebrated while reverts creep up | Track the revert rate and user-facing performance next to throughput (`software-factory-health-report`) |

## Principles and their mechanisms

Each principle with its mechanism: the skill from pstack (if installed), the fallback that works without it, and the suite skill that applies it.

| Principle | pstack (if installed) | Fallback | Suite skill | Section |
|---|---|---|---|---|
| Trust comes from the environment, not from prompts | operating-mode skill: act on reversible work, pause for irreversible writes | The guardrails in every suite skill (in full in `software-factory-setup`); checks and gates instead of instructions | every skill | Principles, (k) |
| Inverse pyramid: codebase, then static checks and tests, then verification, then a little prose | `correct`, whose fix order is architecture, types, lint or CI, tests, docs last | Fix each correction at the highest layer that can enforce it | `software-factory-corrections` | (b) to (g) |
| The codebase is a garden; agents copy the established pattern | `correct`: delete old ways and dead code an agent would copy | knip, vulture or deadcode; finish or revert migrations; fence legacy modules | `software-factory-garden` | (b) |
| Nuance leads to misuse, so nuanced APIs get one supported way | `correct` (one supported way, hidden internals), `architect` | A wrapper in `src/framework/` and a ban everywhere else | `software-factory-corrections` | (b), (c) |
| Directory structure as context | `correct` (hidden internals) | dependency-cruiser, import-linter, depguard, Go `internal/` | `software-factory-setup` (first boundary), `software-factory-corrections` | (b) |
| Every correction becomes a deterministic check | `correct`, `reflect`, `principle-encode-lessons-in-structure` | The corrections ledger and the seven-step loop | `software-factory-corrections` | (a), (h) |
| Error messages name the fix | `correct`: the error names the replacement | The four-part message: what is banned, why, what instead, where to add a capability | `software-factory-corrections` | (c) |
| Ratchets: block new occurrences, burn down old ones | `correct` (fail only on additions), `principle-build-the-lever` | ESLint bulk suppressions, `scripts/ratchet.mjs`, `scripts/ratchet-guard.mjs`, codemods | `software-factory-corrections` (block), `software-factory-garden` (burn down) | (c) |
| Ban about 99% of comments | `no-comments` | `local/no-comments` with a directive allowlist and a ratchet; hand review of the comments each diff adds | `software-factory-pr-gates` (each diff), `software-factory-garden` (existing comments) | (c) |
| Illegal states are unrepresentable; tests check behavior | `architect`, plus principles for type-system discipline, domain modeling and behavior testing | Strict compiler flags, tagged unions, parsing at boundaries, Testing Library, property tests | `software-factory-corrections` | (d) |
| A little prose, only for judgment | `no-prose` | Classify each line as restatement, enforceable or judgment; keep a rule table | `software-factory-corrections`, `software-factory-garden` | (e) |
| Runtime verification with a feature map and a CLI driver | `create-verification-skill`, `maintain-verification-skill` | The verification skill fallback in `software-factory-setup`; the driver sketch | `software-factory-setup` (build), `software-factory-garden` (keep current) | (f) |
| Formal verification and property-based testing | `create-formal-verification-skill`, `maintain-formal-verification-skill`, `statechart` | TLA+ with TLC, Lean, fast-check, Hypothesis, rapid; random driver sequences with invariants | `software-factory-setup` (first target), `software-factory-pr-gates` and `software-factory-garden` (model sync), `software-factory-release-fuzz` (random driver sequences) | (d), (g) |
| Review evidence, not diffs | `create-verification-skill` (Evidence section), `statechart`, `show-me-your-work` | PR template with an Evidence section and a CI check that requires it | `software-factory-pr-gates` | (i), (k) |
| Risky changes prove their safety fact | `blast-radius`, `arena` | Name the safety fact and prove it at level 4 or 5 | `software-factory-pr-gates` | (i) |
| Second opinions come from another vendor | `interrogate`, `arena`, operating-mode skill | The same prompt on a different vendor's model | `software-factory-pr-gates` | (i), (j) |
| Spend most tokens on verification | operating-mode skill (verification on a cheaper worker model), its own setup skill (per-role models) | The role table; a tested driver that a cheap model can run reliably | `software-factory-pr-gates` (role split), `software-factory-health-report` (tracks the share) | (j) |
| Agents merge most of their own PRs | operating-mode skill's Shipping and Babysit playbooks | The merge gate on each head commit, high-risk paths read from the base branch, an evidence review bound to the head commit, the revert monitor and a kill switch that stops every writer and cancels queued merges | `software-factory-setup` (installs the gates), `software-factory-pr-gates`, `software-factory-kill-switch` | (k) |
| Long runs leave an audit trail | `show-me-your-work` | Append-only TSV decision log ending with an Attention section | every recurring skill | (i), (m) |
| Foundations before factories | `correct` and the verification skills, as prerequisites | The phased rollout and the readiness checklists | `software-factory-setup`, with weekly status from `software-factory-health-report` | Phased rollout, checklists |
| The outer loop | `maintain-verification-skill`, `swarm`, `show-me-your-work`; autonomous-run playbooks | Release fuzzing in shadow mode first, with caps and a kill switch | `software-factory-release-fuzz` | (m) |

## Metrics to track

`software-factory-health-report` reports these every week against the baseline, with `insufficient data` below the minimum sample and `unavailable` for anything not measured.

| Metric | Definition | What good looks like | Note |
|---|---|---|---|
| Revert rate | merged PRs later reverted, linked through the revert PR, divided by merged PRs; from the exported merged-PR records, by cohort, over each window in the policy (7, 28, 30 and 90 days by default) | steady or falling while throughput rises | Below the policy's minimum sample, report insufficient data, not a rate |
| Throughput | merged PRs per week from the same records, split by human, agent and factory | rising | An outcome, not a goal |
| Release cadence | stable releases per week | frequent, without a rising revert rate | |
| Contributors | people with at least one merged PR per month | people with little context land good PRs | The checks carry the context |
| User-facing performance | startup, input latency, the key interactions | improving, never regressing | Gate regressions in CI once the numbers are stable |
| Verification share of tokens | tokens spent in verification roles divided by all tokens | the largest share | Most tokens should go to verification |
| Human review comments per PR | median and p90 over the PRs merged in the policy's review-load window, from `scripts/review-load.sh`, agent PRs and human PRs separately | falling | Falls as checks absorb corrections; same collector, window and comment types as the baseline |
| Repeat corrections | ledger occurrences in a class that already has an enforcer | zero | Each one is a bug in the enforcer |
| Correction-to-check time | days from the occurrence that made a class count to its merged check | one working day or less | |
| Prose ratio | rule table rows with an enforcer divided by all rows; instruction file lines | ratio rising, lines falling | |
| Ratchet totals | baselined violations per rule | falling | Should only go down |
| Escape hatches | disables, `@ts-expect-error`, `any`, `noqa`, `nolint` | falling | |
| Evidence coverage | share of product-code PRs whose evidence names their head commit | at least 90% | |
| Auto-merge share and its revert rate | `agent-auto` PRs divided by merged agent PRs, and that cohort's revert rate | most agent PRs auto-merge, reverting no more often than human-reviewed PRs | Compare with the `agent-reviewed` cohort |
| Verification health | smoke pass rate, flake rate, doctor failures | high pass rate, low flake rate | |
| Factory yield | bugs found per release, fix PRs merged, their revert rate, cost per merged fix, releases skipped | real bugs found and fixed, reverting no more often than other PRs | A skipped release breaks the streak of releases fuzzed in a row |
