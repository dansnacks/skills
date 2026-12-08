# Building a software factory: an implementation guide

A software factory is a codebase where coding agents do most of the work and most of their pull requests merge without deep human review. This guide sets one up on a real repository. It treats the factory as a trust problem: invest in the agents' environment until you can trust them to do the right thing by default, and only then automate.

How to read it:

- Each step opens with its principle, then gives the practice, then the configs and scripts.
- Skill names in backticks, such as `correct` or `blast-radius`, are skills from pstack (if installed). Every skill has a fallback you can run by hand, and the table "Principles and their mechanisms" near the end pairs each principle with both.
- `SKILL.md` is the procedure an agent follows. This guide is the reasoning and the reference it draws on.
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
- Make it operational with ratchets, a rule table, CI gates, a merge gate that decides for each head commit, a revert-rate kill switch that also cancels queued merges, and a phased rollout in which every switch has its own entry gate.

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

Six guardrails apply to every step in this guide. `SKILL.md` spells them out.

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

You cannot show that the investment worked without a before number. The health signals are throughput, release cadence, revert rate and user-facing performance, plus the review load that remains. Mistake classes come from the record of past corrections: commits, reverts, review comments, instruction files and workaround comments. A class counts once it has happened twice. With pstack (if installed), `correct` does the mining; without it, use the commands below.

Record these on day 1 in a dated file such as `docs/factory/baseline.md`.

| Metric | How to get it | Why it matters |
|---|---|---|
| Merged PRs per week, by cohort | merged-PR records, below | throughput |
| Revert rate, 30 and 90 days, by cohort | `scripts/revert-rate.mjs` from section (k), over the same records | the quality signal that matters under high volume |
| Human review comments per merged PR (median, p90), agent PRs and human PRs separately | GitHub API, below | what review still catches by hand |
| Recurring correction classes, with counts | review comments, reverts, instruction files, workaround comments | the backlog for section (h) |
| Agent instruction size | lines in AGENTS.md, CLAUDE.md, rules directories | prose you will convert or delete |
| Escape hatches | counts of `eslint-disable`, `@ts-ignore`, `as any`, `# type: ignore`, `noqa`, `//nolint` | where checks are already bypassed |
| Ways to do each common job | for example the number of HTTP clients or data-fetching patterns | each extra way is a pattern agents will copy |
| Time to a verified run | can an agent launch the app from an empty data dir and see one feature work, and how long does it take? | readiness for section (f) |
| User-facing performance | the paths users feel, such as startup and input latency | more code must not mean a slower app |

If you cannot measure a metric yet (a new repository, no merged PRs, no agent PRs, no API access), write `unavailable: <reason>` in its place. Never write zero for a number you could not measure. Exit rows and readiness items that depend on it stay unmet until there is enough history.

Merged-PR records are the one source for throughput, the revert rate, the revert monitor and the shadow report, so every revert number in this guide is computed the same way. Export them once (`date -d` is GNU; use `date -v-90d` on macOS):

```bash
since=$(date -u -d '90 days ago' +%F)
gh pr list --state merged --search "merged:>=$since" --limit 1000 \
  --json number,title,body,author,mergedAt,mergedBy,mergeCommit,labels > merged-prs.json
export AGENT_LOGINS='["coding-agent[bot]"]' FACTORY_LOGINS='[]'
node scripts/revert-rate.mjs --days=30 < merged-prs.json
node scripts/revert-rate.mjs --days=90 < merged-prs.json
```

`AGENT_LOGINS` lists every agent identity, and `FACTORY_LOGINS` the outer loop's identity once it exists (section m). The script prints one JSON line per cohort: merged PRs, merged PRs per week, reverted PRs, and the revert rate, or `insufficient data` below its minimum sample. GitHub search returns at most 1,000 results; if the export holds exactly 1,000 records, export shorter windows and join them with `jq -s add`. On another host, export the same fields from its API.

Human review comments on GitHub. Inline review comments live under `pulls/comments`; general PR conversation comments live under `issues/comments`, so pull both if your team uses both:

```bash
since=$(date -u -d '30 days ago' +%Y-%m-%dT%H:%M:%SZ)
gh api --paginate "repos/{owner}/{repo}/pulls/comments?since=$since&per_page=100" \
  --jq '.[] | select(.user.type == "User") | [(.pull_request_url | split("/") | last), .user.login, (.body | gsub("\\s+"; " ") | .[0:200])] | @tsv' \
  > review-comments.tsv
cut -f1 review-comments.tsv | sort | uniq -c | sort -rn | head
```

PRs with zero comments do not appear in that file. Compute the median over every PR in `merged-prs.json`, counting zero for a PR with no comments, and report agent PRs (authors in `AGENT_LOGINS`) and human PRs separately. Month 1 compares agent PRs with the agent-PR number. If there were no agent PRs yet, record that number as unavailable and take it from the first 30 merged agent PRs, dated.

Raw material for correction classes. The rules-directory pattern matches any tool's `.<tool>/rules/` folder:

```bash
git log --since="90 days ago" --format='%h %s' | grep -iE 'revert|address review|follow-?up|fix (lint|types|tests)'
git grep -nIiE 'workaround|hack|for now|temporar|TODO|FIXME|XXX' -- src
git grep -cIE 'eslint-disable|@ts-ignore|@ts-expect-error|as any' -- src
git ls-files | grep -iE '(^|/)(agents|claude)\.md$|^\.[^/]+/rules/|copilot-instructions\.md$' | xargs wc -l
```

Give `review-comments.tsv`, the revert PRs in `merged-prs.json` and the grep output to an agent and ask for mistake classes, each with a count and two example links. Keep the result as a ledger, for example `docs/factory/corrections.tsv` with the columns `date, class, examples, status, enforcer`. Every line in an existing AGENTS.md or rules file is a past correction in disguise, so add those too. A young repository may have fewer than five classes, or none yet; record what exists and add classes as corrections happen. The ledger drives sections (c), (e) and (h).

Dead code and duplicate patterns: `npx knip` for TypeScript, `vulture` for Python, `deadcode ./...` (from `golang.org/x/tools/cmd/deadcode`) or staticcheck's unused check for Go.

#### Score the repo

Collect the evidence above before scoring. `SKILL.md` uses the same rubric. Score each dimension:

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
4. If you cannot delete a legacy module yet, fence it: a dependency rule that forbids new importers, with the current importers baselined.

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

The 1% that survives is what machines read. Ban comments in product code except machine-read directives, with a custom rule and a ratchet for existing comments. Before review, clean every agent diff: delete comments that justify workarounds and fix the cause instead, and for constraint comments such as "do not remove", offer an encoding (type, runtime check, test or lint) before deleting them. `no-comments` from pstack (if installed) does this pass; without it, list the comments the diff adds and handle each one by hand.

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

Start with a lint rule that prevents new occurrences of an anti-pattern, then clean up the old occurrences. When a pattern is already common, the rule fails only on additions. That is a ratchet: counts can go down, never up.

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

Approval is enforced by the merge gate in section (k), a required check. Any PR whose diff adds an exception (`eslint-disable`, `@ts-expect-error`, `@ts-ignore`, `noqa`, `type: ignore` or `nolint`) fails it until a human other than the author approves the current head commit. A valid reason and expiry do not change that; they only keep `scripts/exceptions.sh` green. An agent PR that adds an exception never auto-merges.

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

With pstack (if installed), `no-prose` classifies and prunes agent-facing prose, `correct` keeps the rule table, and `principle-encode-lessons-in-structure` states the rule above. Without it, prune by hand as described below.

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

With pstack (if installed), `create-verification-skill` generates the skill and `maintain-verification-skill` keeps it current. Without it, follow this section and the verification skill fallback in `SKILL.md`.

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
.verify/current              gitignored; names the active run's directory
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
`bin/verify launch` creates a new run: a new temp directory it never reuses, an empty profile inside it, a free CDP port, and `artifacts/verify/<run-id>/`. It returns only when the main window accepts input. It refuses to start while another run is active in this checkout. `bin/verify launch <fixture-dir>` starts from a copy of a saved profile instead of an empty one. Teardown is `bin/verify cleanup`.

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
const CURRENT = join('.verify', 'current');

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
    if (existsSync(CURRENT)) throw new Error('A run is active. Run `bin/verify cleanup` first.');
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
    if (existsSync(CURRENT)) throw new Error('A run is active. Run `bin/verify cleanup` first.');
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

`launch` never deletes anything: `mkdtemp` gives each run a new directory, and launch refuses while another run is active. `restart` keeps the profile, which is what persistence checks need. `cleanup` and `restart` signal only processes they can tie to this run, and wait for them to exit before touching its files, so a recycled PID or another run's app is never hit. `smoke` refuses while another run is active and cleans up its own run in a `finally`, so a failed launch or journey still leaves nothing running. The evidence line says `clean` only if the tree was clean at launch and is still clean, at the same commit, at cleanup. The doctor's build check assumes the app stamps its commit on the root element (`<html data-build-sha="...">`), which is worth adding: driving a stale build is a common way to "verify" code that never ran. The driver lives outside `src/`, so product-code rules such as the timer ban do not apply to it.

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

The driver's own tests (`cli.test.ts`) run in CI. Point each command at a small fixture app and assert that it prints one line of JSON; that unknown commands exit 2 with the command list; that launch refuses while a run is active; that chats seeded before `restart` are still there after it; that `cleanup` spares a decoy process started with another profile, deletes the profile only after its own processes have exited, and keeps artifacts; and that `smoke` cleans up when a step fails. That is what a testable driver buys: a broken driver fails its own tests instead of failing an agent's verification run in a confusing way.

Other stacks:

- Web apps: let Playwright launch the browser against a dev or preview server started by `launch`.
- CLIs: the driver runs the built binary in a temp HOME with fixture inputs. Evidence is the captured stdout, stderr and resulting files.
- HTTP services: `launch` starts the real binary with a temp database (Docker Compose or testcontainers). Evidence is request and response logs plus the stored rows.
- Python and Go: Playwright has a Python API; chromedp drives CDP from Go. For services, build the real binary and drive it over HTTP rather than calling handlers in-process.

#### Prove it, then keep it current

A skill that was never executed is a draft, not a deliverable. Before you call the skill done, have a fresh agent session run it end to end from a clean checkout. Then check three things: the evidence exists after cleanup, no process the run started is still alive (`pgrep -f` with the run's profile path finds nothing), and doctor fails when you point it at a stale build.

Keep it current on a schedule, with `maintain-verification-skill` from pstack (if installed) or by hand with the same loop. Edit only the verification skill's directory, never product code. Send one read-only subagent per feature file to explain the feature from source and flag drift, and sweep recent changes for surfaces the map does not cover. Do a live pass even when the source looks clean: doctor before the first drive and after any failure, evidence that survives cleanup, and nothing a drive started left running. Sort findings into doc drift, harness gaps and product gaps. Product gaps are reported, not papered over. The outcome is clean, changed (one PR of proven fixes) or blocked.

### (g) Formal verification and property-based testing

Runtime verification is the basic case. Formal verification and property-based testing are further layers. They reach cases that example tests and scripted drives rarely hit, such as rare orderings of events and properties that must hold for every input size. They also help you reason about how the product should work, and whether your agents really understand your intent and goals. They are not a silver bullet: treat each one as another layer, and expect it to find bugs.

With pstack (if installed), `create-formal-verification-skill` picks targets and tools, `maintain-formal-verification-skill` keeps models in step with the code, and `statechart` draws state machines for review. Without it, use the decision table and the musts below.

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

With pstack (if installed), `correct` runs this loop, `reflect` mines sessions for corrections, and `no-prose` and `no-comments` remove the prose the checks replace. Without it, run the loop by hand:

1. **Capture.** Every human correction goes in the ledger from section (a): review comments, chat corrections, reverts, follow-up fixes. After a long session, mine its history for corrections, discovered quirks, skipped checks and skills that should have fired. Route enforceable items to a backlog for lints and scripts, not to prose, and get approval before editing any skill.
2. **Classify.** A mistake class counts once it has happened twice.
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

Run `no-comments` on every agent diff before review, and `no-prose` on the instruction files once the table has absorbed enough rules.

A PR that adds a check contains:

- [ ] The mistake class, with at least two real examples linked.
- [ ] The check, at the highest level that works, with a message that names the fix.
- [ ] Proof: the command and output showing it fails on a real past violation (or a labeled fixture when there is none), and passes on main.
- [ ] If old occurrences remain, the rule lands with its baseline in a guardrail-only PR, and the cleanup follows in its own PRs.
- [ ] The new rule table row, and the deleted prose it replaces.
- [ ] The same command wired into `check`, so local runs and CI agree.

### (i) The review loop: review evidence, not diffs

Code review shrinks to looking at verification artifacts instead of diffs: videos, screenshots, diagrams, formal verification results. A state chart in user words is much easier to review alongside the videos and screenshots than the code that implements it. Once the foundations hold, most product code no longer needs deep human review, and review effort goes to the evidence, the risky paths and the first instance of each new pattern.

With pstack (if installed), `blast-radius` proves the safety of risky diffs, `show-me-your-work` keeps decision logs, and `interrogate` and `arena` bring in other models. Without it, use the template, the ladder and the rules below.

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

### (j) Model and role split

Spend most of your tokens on verification, and give each role the model it needs. Run subagents in the background with an explicit model per role. Code, prose and judgment go to the strongest model at high reasoning. Diverse review panels use one reviewer each on three different vendors' models. Verification runs on a cheaper worker model. Fix rounds use fresh subagents by default, and every subagent kickoff starts by pointing at a shared brief, such as "Read <path>/worker.md before anything else." pstack (if installed) encodes this split in its operating-mode skill and sets per-role models and reasoning levels in its setup skill.

| Role | Job | Model |
|---|---|---|
| Owner | Restates the goal and the smallest change, splits the work, owns every subagent's output, writes the summary | strongest, high reasoning |
| Planner and architect | Names the data shape, types, signatures and module layout before code (`architect`) | strongest, high reasoning |
| Builder | Writes code and tests | strongest, high reasoning |
| Verifier | Runs `check`, drives the app through the verification skill, collects evidence | cheaper worker model |
| Reviewer | Second opinion on the diff and the evidence | another vendor's model; three vendors for a diverse panel |

Two notes:

- Most token usage should go to verification. That is where a cheaper verifier model saves the most, and where deterministic tools matter most. A cheap model running a tested CLI driver is reliable; a cheap model improvising browser scripts is not.
- The builder should never be its own reviewer. A different vendor's model has different blind spots.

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
| Verification smoke | `bin/verify smoke` | yes | uploads artifacts named for the head commit |
| Evidence | PR body check, below | yes, when product code changes | the evidence line must name the head commit and a clean tree |
| Merge gate | `scripts/merge-gate.sh`, below | yes | decides per head commit; holds any PR that adds an exception, and any agent PR that does not qualify for auto-merge, until a human approves that commit |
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

The PR body goes through an environment variable, never straight into the script, so its text cannot inject shell commands. `set -euo pipefail` turns a failed lookup into a failed check instead of "no product code changed". The `edited` trigger reruns the evidence check when the body changes, and every push moves the head commit, so evidence from an earlier commit stops counting. The check binds evidence to a commit; it cannot prove the journey ran as described. The reviewer opens the artifacts, and CI's own smoke artifacts for the same commit are uploaded as `verify-<sha>`. `xvfb-run` gives Electron a display on Linux runners.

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

The merge gate is a required check that decides for one head commit at a time. It runs again on every push, so a later commit that touches a high-risk path, grows past the size limit or adds an exception turns it red, and GitHub cannot complete a merge queued earlier. It fails closed: an unreadable list, a failed API call or a malformed variable fails the check. It queues the merge only for an eligible agent PR, and it labels every agent PR it would merge with `would-auto-merge`, whether or not the switch is on. That label is how shadow mode records its decisions.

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

reasons=()
[ -z "$risky" ] || reasons+=("high-risk paths: $(paste -sd ' ' - <<<"$risky")")
[ "$lines" -le "$max_lines" ] || reasons+=("$lines changed lines, over $max_lines")
[ "$added" -eq 0 ] || reasons+=("adds $added lint or type exceptions")
[ "$DRAFT" = false ] || reasons+=("draft")
would=false
if [ "$agent" = true ] && [ ${#reasons[@]} -eq 0 ]; then would=true; fi
if [ "$agent" = true ]; then
  [ "$may_auto" = true ] || reasons+=("$AUTHOR is not in AUTOMERGE_LOGINS")
  [ "$SWITCH" = on ] || reasons+=("agent auto-merge is off")
fi
echo "pr=$PR head=$HEAD_SHA agent=$agent would_auto_merge=$would approved=$approved reasons: ${reasons[*]:-none}" \
  | tee -a "$GITHUB_STEP_SUMMARY"

state=$(gh pr view "$PR" --repo "$REPO" --json autoMergeRequest,labels \
  --jq '[(.autoMergeRequest != null), any(.labels[]; .name == "would-auto-merge")] | map(tostring) | join(" ")')
read -r queued labeled <<<"$state"
if [ "$would" != "$labeled" ]; then
  if [ "$would" = true ]; then flag=--add-label; else flag=--remove-label; fi
  gh pr edit "$PR" --repo "$REPO" "$flag" would-auto-merge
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

- `AGENT_LOGINS` and `AUTOMERGE_LOGINS` are JSON arrays of logins as the REST API shows them, such as `["coding-agent[bot]"]`. `AUTOMERGE_LOGINS` starts as `[]`. Create the `would-auto-merge` label and set both variables before making `merge-gate` a required check, and make it required only once the workflow and script are on the default branch.
- The script runs from the base branch's checkout, so a PR cannot change the rules or the list that judge it. The workflow file is different: on `pull_request`, a PR's edited copy runs for that PR. That is why `.github/` is under CODEOWNERS; GitHub then requires an owner's review whatever the edited copy does.
- For human authors, the gate enforces only the exception rule; CODEOWNERS covers their high-risk paths. An approval counts only when it is the reviewer's latest verdict (a later change request cancels it), was given on the exact head commit, and comes from someone other than the author and outside the agent list, with an `OWNER`, `MEMBER` or `COLLABORATOR` association. Narrow that if org members without write access can review. Confirm on a test PR that an approval reruns the gate and turns it green.
- Agents never merge PRs themselves; the gate is the only thing that queues their merges.
- Keep it on `pull_request` for same-repo branches; do not move it to `pull_request_target` with a checkout of the PR head. Pushes made with the default `GITHUB_TOKEN` do not start new workflow runs, so if anything must run on the resulting push to main, queue the merge with a GitHub App token, and add the app's login to `AUTOMATION_LOGINS` for the revert scripts.
- Turning auto-merge on, by filling `AUTOMERGE_LOGINS` and setting `AGENT_AUTOMERGE` to `on`, is a human decision; see the readiness checklists.

#### Revert-rate monitoring and the kill switch

Treat the revert rate as a gate, not only an outcome. Compute it from the merged-PR records of section (a), so the baseline, the monitor and the shadow report count the same thing, and stop auto-merge when the auto-merged cohort's reverts rise.

`scripts/revert-rate.mjs` reads the records on stdin. It links each revert PR to the PR it reverts, through GitHub's "Reverts owner/repo#123" body or a "This reverts commit <sha>" line matched to a merge commit, and counts the reverted PR in the window where that PR merged. Revert PRs themselves are left out. It reports each cohort separately: `all` (the overall rate), `human` (authors not in `AGENT_LOGINS`), `agent-reviewed` (agent PRs merged by a person), `agent-auto` (agent PRs merged by automation), `factory` (authors in `FACTORY_LOGINS`) and `would-auto-merge` (the merge gate's label). Below the minimum sample it prints `insufficient data` instead of a rate, so a quiet week never reads as 0%. With `--watch`, it exits 1 when that cohort's rate or its count of reverted PRs is over the limit.

```js
import { readFileSync } from 'node:fs';

const options = Object.fromEntries(process.argv.slice(2).map((arg) => arg.replace(/^--/, '').split('=')));
const days = Number(options.days ?? 30);
const minSample = Number(options['min-sample'] ?? 30);
const maxRate = Number(options['max-rate'] ?? Infinity);
const maxReverted = Number(options['max-reverted'] ?? Infinity);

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

let breach = false;
for (const [cohort, member] of Object.entries(cohorts)) {
  const prs = merged.filter(member);
  const hits = prs.filter((pr) => reverted.has(pr.number)).length;
  const rate = prs.length >= minSample ? Number(((100 * hits) / prs.length).toFixed(2)) : 'insufficient data';
  const perWeek = Number((prs.length / (days / 7)).toFixed(1));
  console.log(JSON.stringify({ cohort, days, merged: prs.length, perWeek, reverted: hits, rate }));
  if (cohort === options.watch && ((typeof rate === 'number' && rate > maxRate) || hits > maxReverted)) breach = true;
}
if (breach) {
  console.error(`The ${options.watch} cohort is over its revert limit.`);
  process.exit(1);
}
```

A recent window can still gain reverts as late ones land, so compare cohorts over the same window. Bad input makes the script exit nonzero too. If your team reverts some other way, adapt the two patterns.

`scripts/revert-monitor.sh` trips the switch on a breach, on a drill, or when the monitor itself fails. While the switch is off, it cancels every auto-merge the merge gate queued (auto-merges a person queued are left alone). It sweeps twice, two minutes apart, to catch a gate run that started before the switch flipped. A cancel that fails in the first sweep is retried in the second, and a failure there fails the run:

```bash
#!/usr/bin/env bash
set -euo pipefail

automation=${AUTOMATION_LOGINS:-'["github-actions"]'}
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

status=0
if [ "${DRILL:-false}" = true ]; then
  status=1
else
  since=$(date -u -d '7 days ago' +%F)
  { gh pr list --state merged --search "merged:>=$since" --limit 1000 \
      --json number,title,body,author,mergedAt,mergedBy,mergeCommit,labels > merged-prs.json \
    && node scripts/revert-rate.mjs --days=7 --watch=agent-auto --max-rate=1.0 --max-reverted=1 < merged-prs.json
  } || status=$?
fi

if [ "$status" -ne 0 ] && [ "$SWITCH" = on ]; then
  gh variable set AGENT_AUTOMERGE --body off
  SWITCH=off
  gh issue create --title "Agent auto-merge paused by the revert monitor" \
    --body "Exit $status. Run: $GITHUB_SERVER_URL/$GITHUB_REPOSITORY/actions/runs/$GITHUB_RUN_ID" \
    || echo "Could not open the issue; this failed run is the notice." >&2
fi
if [ "$SWITCH" != on ]; then
  sweep || echo "Some auto-merges were not cancelled; the second sweep retries them." >&2
  sleep 120
  sweep
fi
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
    steps:
      - uses: actions/checkout@v4
      - name: Pause agent auto-merge on a revert breach, a drill or a monitor failure
        env:
          GH_TOKEN: ${{ secrets.FACTORY_ADMIN_TOKEN }}
          AGENT_LOGINS: ${{ vars.AGENT_LOGINS }}
          AUTOMATION_LOGINS: ${{ vars.AUTOMATION_LOGINS }}
          SWITCH: ${{ vars.AGENT_AUTOMERGE }}
          DRILL: ${{ inputs.drill }}
        run: bash scripts/revert-monitor.sh
```

The kill-switch drill runs with a merge already queued. With the human's approval, put a test identity in `AGENT_LOGINS` and `AUTOMERGE_LOGINS`, turn the switch on, and open a low-risk scratch PR from that identity whose checks take a few minutes. Once the merge gate has queued its auto-merge, run `gh workflow run revert-monitor.yml -f drill=true`. The drill passes when the switch is off, the scratch PR has no queued auto-merge, the PR is still open after its checks pass, and a new push to it gets a red merge gate. Then the human restores the switch and the identity lists.

To turn the switch off by hand, set `AGENT_AUTOMERGE` to `off`, then run `gh workflow run revert-monitor.yml` so the sweep runs now instead of at the next hourly run.

The limits (a 1.0% rate, at most one reverted PR a week) and the minimum sample of 30 are placeholders; set them from your baseline. Writing repository variables needs a token with that permission, such as a GitHub App token; the default `GITHUB_TOKEN` may not have it. Turning automation off is automatic, and a monitor that cannot compute the rate counts as a breach. Turning it back on is a human decision.

### (l) A worked loop, from ticket to merge

The pieces come together on one ticket: checks that name their fixes, verification artifacts, the feature map and driver, and gates that let agents merge their own PRs. Skills in the table are from pstack (if installed); each has a fallback in `SKILL.md`.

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
| 12. Learn | owner | `correct`, `reflect` | new checks for any correction |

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
11. **Gates and merge.** CI runs `check`, the baseline guard, verification smoke and the evidence check, which passes only while the Evidence section carries the line for the current head commit. The merge gate classifies risk with the base branch's list. This PR touches `src/electron-main/settings/`, which is on the high-risk list and owned in CODEOWNERS, so the gate holds it until a human approves the head commit, and GitHub also requires the owner's review. The human reviews the evidence and the blast-radius report. Once auto-merge is on, a low-risk agent PR would merge on its own. Test both gates on this PR before you rely on them: push a commit after pasting the evidence line and watch the evidence check fail until the line is refreshed, and confirm that the merge gate's log names the settings path.
12. **Learn.** If a human corrected anything along the way, the correction goes into the ledger and through section (h). After a long session, `reflect` mines the session history.

### (m) The outer loop, once the foundations hold

Once the codebase, static analysis and verification are in place, many things become possible, and building a factory on top of these foundations is easy. The flagship job is release fuzzing: whenever a new release is cut, an agent fuzzes the entire build, finds bugs by running the app and using it like a real user, and opens a fix PR for each bug, which then merges. That works only because the codebase is good enough that pull requests tend to be good by default.

Any orchestrator works if it offers connectors to your tools, routines or schedules that kick off cloud agents, and a way to coordinate hundreds of agents at once. `scripts/agent-run.sh` stands for whatever runs your agents: a headless agent CLI, a cloud agent API or a platform's scheduled routines. With pstack (if installed), `maintain-verification-skill`, `swarm` and `show-me-your-work` cover the jobs below, and its operating-mode skill has playbooks for autonomous and autopilot runs.

#### Jobs worth automating

| Job | Trigger | What it does | Mechanism |
|---|---|---|---|
| Release fuzzing | release published | drives the release build like a user and finds bugs; files issues, then opens a fix PR per bug, then auto-merges low-risk fixes, each stage behind its own gate | the verification driver, `swarm`, `show-me-your-work` |
| Feature-map upkeep | nightly or weekly | runs the upkeep loop from section (f); one PR of proven fixes, or a blocked report | `maintain-verification-skill` |
| Correction mining | weekly | mines the week's review comments and reverts; proposes checks | `correct` |
| Ratchet burn-down | daily | fixes a few baselined violations per run, one PR per file and rule | `scripts/ratchet.mjs --update`, codemods |
| Model sync | when covered code changes | brings formal models back in step with the code | `maintain-formal-verification-skill` |

#### Release fuzzing, step by step

1. **Trigger** on a published release, using the release build rather than main.
2. **Launch** from an empty profile with the verification driver.
3. **Fan out** one worker per feature file (`swarm`). When fanning out, write the recipe, the verification contract and the fences as one skill that workers read and cannot edit. Each worker explores its feature's sub-features and random sequences of driver steps, checking invariants after every step: no crash, no uncaught errors, no stuck loading state, plus the assertions in the feature file. This is what using the app like a real user means in practice.
4. **Confirm each finding.** Shrink the steps, then rerun the repro on three fresh launches. Drop it as flaky unless it fails at least twice. Fingerprint it (feature, first failing step, normalized error) and skip it if an open issue has the same fingerprint.
5. **File** an issue with the driver commands as the repro, plus the evidence.
6. **Fix.** A fix agent starts from the failing repro, as a test or a driver journey that fails before the fix. It fixes the bug and runs the same gates as any PR. One fix PR per bug.
7. **Merge with a risk split.** Once gate D holds, low-risk fixes auto-merge. Before that, and always for high-risk fixes, a human reviews the evidence.
8. **Report** each run: findings, PRs, dropped flakes, product gaps that need a human decision, cost. Keep the decision log (`show-me-your-work`).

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
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.release.tag_name }}
      - run: npm ci
      - run: npm run build
      - name: Fuzz the release build like a user
        env:
          TAG: ${{ github.event.release.tag_name }}
          MODE: ${{ vars.FACTORY_FUZZ }}
        run: >
          xvfb-run -a scripts/agent-run.sh
          --skill fuzz-release
          --mode "$MODE"
          --features .agents/skills/verify-app/features
          --max-prs 10
          --budget-usd 50
          --out "artifacts/fuzz/$TAG"
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: fuzz-${{ github.event.release.tag_name }}
          path: artifacts/fuzz/
```

`FACTORY_FUZZ` is the outer loop's switch: `shadow` files issues only (stage B), `prs` also opens fix PRs (stage C), and anything else is off. Whether fix PRs auto-merge is not this job's call: the factory runs under its own identity, and the merge gate auto-merges its PRs only once a human adds that identity to `AUTOMERGE_LOGINS` (stage D).

#### Controls

- **Stages.** Issues only, then fix PRs that humans merge, then auto-merge for low-risk fixes: stages B, C and D, each behind its own gate in the readiness checklists and a human decision.
- **Caps.** PRs per run, money per run, wall-clock time per run.
- **Kill switch.** A repository variable checked at the start of every job, plus the revert monitor from section (k), which also cancels the merges the gate queued.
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
- Irreversible actions: force-push to shared branches, deploys, data deletion, customer messages. Also turning on auto-merge, scheduled agents and release-triggered agents, and changing branch protection.
- High-risk change classes: auth, payments, permissions, migrations, persistence formats, privacy, security.
- The guardrails: lint config, baselines, CI, CODEOWNERS, the high-risk list, the verification harness.
- Exceptions to rules, with their expiry dates.
- Product gaps that verification finds, and acceptance criteria for new work.
- Budgets, the kill switch and the decision to turn automation back on.
- Choosing formal verification targets and accepting each model's stated scope.

## Phased rollout

The order is fixed: the codebase first, then verification, then automation. Move only as fast as the exit criteria allow, and do not skip a phase. Each phase lists its tasks. The exit table after the phases says when a phase is done, and the readiness checklists say when each switch may be turned on. `SKILL.md` carries the same table and checklists.

### Day 1: measure, and land the first real check

Tasks:

1. Record the baseline from section (a): merged PRs per week and the revert rate over 30 and 90 days, by cohort, from the merged-PR records; median human review comments per merged PR, agent and human PRs separately; up to five correction classes with counts. Mark what you cannot measure yet as unavailable, and record the targets you chose for the exit table.
2. Create one `check` command and make CI call exactly that command.
3. Encode the top correction class at the highest level that works, with a message that names the fix. Ratchet existing occurrences in a guardrail-only PR (section c).
4. Prove the check on a real past violation, or on a labeled fixture when there is no history (section h).
5. Cut the agent instruction file: delete restatements and add the rule table.
6. Propose CODEOWNERS for the guardrail files and the high-risk paths. A human merges it.

Done when the Day 1 rows of the exit table hold.

### Week 1: structure, the top classes, and a verification skill

Tasks:

1. Enforce the most important boundary with a dependency-graph check (section b). Baseline known violations.
2. Encode the next two to four correction classes, one PR each.
3. Add the comment rule with a ratchet, and run `no-comments` on every agent diff.
4. Delete dead code and finish or revert half-done migrations.
5. Build the runtime verification skill (`create-verification-skill`, or the fallback in `SKILL.md`): Launch, Doctor, Drive, Evidence, Cleanup, Helpers, a feature map for the top three to five features, and a CLI driver with its own tests.
6. Add the PR template and the evidence check (section k).

Done when the Week 1 rows of the exit table hold.

### Month 1: the correction habit, evidence-based review, auto-merge in shadow

Tasks:

1. Turn each new correction into a check within one working day. Run a weekly `correct` sweep over review comments and reverts.
2. Review evidence first. Use `blast-radius` for risky diffs and another vendor's model for second opinions.
3. Run verification smoke in CI. Schedule `maintain-verification-skill` weekly.
4. Pick the first formal verification or property-based target (`create-formal-verification-skill`, or the decision table in section g).
5. Install the merge gate, the revert monitor and the kill switch (section k). A human makes the gate a required check.
6. Run auto-merge in shadow mode: with the switch off, the merge gate labels the agent PRs it would have merged. Compare each with what humans did: merged as is, changed after review, or reverted.

Done when the Month 1 rows of the exit table hold. Then present the shadow data and ask a human about gate A.

### Month 2 and later: the factory, one gated stage at a time

Each stage starts only when its gate in the readiness checklists holds and a human approves it.

1. Stage A: auto-merge for the low-risk class and the identities in `AUTOMERGE_LOGINS`. Schedule feature-map upkeep, correction mining and ratchet burn-down; their PRs go through the merge gate like any agent PR.
2. Stage B: release fuzzing in shadow mode, filing issues only.
3. Stage C: fix PRs from release fuzzing, merged by humans.
4. Stage D: auto-merge for low-risk factory fixes.

Widen the low-risk class only when the data supports it; each widening is a human decision.

### Exit criteria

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
- [ ] Exceptions need a reason and an expiry, and expired ones fail CI; a PR that adds one waits for a human approval of its head commit, shown on a scratch PR.
- [ ] The revert monitor runs, and the kill-switch drill passed with a merge already queued; re-enabling needs a human.
- [ ] The human approved turning it on, and its scope: the identities in `AUTOMERGE_LOGINS` and the risk class.

### Gate B: release fuzzing in shadow, issues only

- [ ] Auto-merge has run at least four weeks, and the `agent-auto` cohort reverts no more often than `agent-reviewed` or the baseline, with enough data to say so.
- [ ] Feature-map upkeep runs on a schedule, and its last run was clean or changed with proven fixes.
- [ ] The driver launches a release build from an empty profile in CI, with no human help.
- [ ] Caps on PRs, money and time per run are set, and the kill switch is checked at the start of every job.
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
- [ ] No factory PR labeled `would-auto-merge` was reverted or needed a human code change.
- [ ] The human approved adding the factory's identity to `AUTOMERGE_LOGINS`.

## Anti-patterns

| Anti-pattern | Symptom | Fix |
|---|---|---|
| Correcting with prose | AGENTS.md keeps growing and the same mistakes repeat | Turn the correction into a deterministic check and delete the line (`correct`, `no-prose`) |
| Justification comments | Comments explain why a workaround is fine, and the workaround spreads | Ban about 99% of comments, keeping only machine-read directives; run `no-comments`; make lint messages point at the root cause |
| Nuanced primitives in product code | An API that needs nuance, such as useEffect, keeps being misused, and review keeps catching it | Wrap it in one framework directory and ban it everywhere else, so review never needs to catch it again |
| "Not allowed" messages | The agent suppresses the rule or contorts the code to dodge it | Make the message name the root-cause fix |
| Banning without cleaning up | Old instances remain and keep being copied | Ratchet, then burn down the old patterns |
| Weakening checks to get green | New disables, raised baselines, edited lint config in agent PRs | CODEOWNERS, the baseline guard, exception expiry, and the merge gate holding any new exception for a human |
| Over-rotation | A one-off correction becomes a rule agents apply everywhere | Encode it as a scoped check with explicit file globs, or delete it |
| Mock-heavy tests | Tests pass while the app is broken | Behavior tests, mocks only at production boundaries, runtime verification |
| An unexecuted verification skill | The skill exists, nobody ran it, and its first real use fails | Prove it end to end; a skill that was never executed is a draft, not a deliverable |
| A stale feature map | Drives fail on renamed UI, and agents go back to guessing | Run `maintain-verification-skill`, or its fallback loop, on a schedule |
| Weakened journeys | Verification steps get removed to make a run pass | Never weaken the journey to make it pass; CODEOWNERS on the skill |
| A formal model that drifted | The model passes and the code breaks | Coverage record, sync commits, replay bug paths against the real code |
| Self-review | The reviewer agrees with the builder | Review with another vendor's model |
| Automating too early | More bad code, and more and more tokens thrown at it | Foundations first; use the readiness checklists |
| Factory floods | Duplicate or flaky fix PRs | Confirm on fresh launches, fingerprint, cap, run in shadow first |
| Volume as the goal | PR counts are celebrated while reverts creep up | Track the revert rate and user-facing performance next to throughput |

## Principles and their mechanisms

Each principle with its mechanism: the skill from pstack (if installed), and the fallback that works without it.

| Principle | pstack (if installed) | Fallback | Section |
|---|---|---|---|
| Trust comes from the environment, not from prompts | operating-mode skill: act on reversible work, pause for irreversible writes | The guardrails in `SKILL.md`; checks and gates instead of instructions | Principles, (k) |
| Inverse pyramid: codebase, then static checks and tests, then verification, then a little prose | `correct`, whose fix order is architecture, types, lint or CI, tests, docs last | Fix each correction at the highest layer that can enforce it | (b) to (g) |
| The codebase is a garden; agents copy the established pattern | `correct`: delete old ways and dead code an agent would copy | knip, vulture or deadcode; finish or revert migrations; fence legacy modules | (b) |
| Nuance leads to misuse, so nuanced APIs get one supported way | `correct` (one supported way, hidden internals), `architect` | A wrapper in `src/framework/` and a ban everywhere else | (b), (c) |
| Directory structure as context | `correct` (hidden internals) | dependency-cruiser, import-linter, depguard, Go `internal/` | (b) |
| Every correction becomes a deterministic check | `correct`, `reflect`, `principle-encode-lessons-in-structure` | The corrections ledger and the seven-step loop | (a), (h) |
| Error messages name the fix | `correct`: the error names the replacement | The four-part message: what is banned, why, what instead, where to add a capability | (c) |
| Ratchets: block new occurrences, burn down old ones | `correct` (fail only on additions), `principle-build-the-lever` | ESLint bulk suppressions, `scripts/ratchet.mjs`, `scripts/ratchet-guard.mjs`, codemods | (c) |
| Ban about 99% of comments | `no-comments` | `local/no-comments` with a directive allowlist and a ratchet; hand review of the comments each diff adds | (c) |
| Illegal states are unrepresentable; tests check behavior | `architect`, plus principles for type-system discipline, domain modeling and behavior testing | Strict compiler flags, tagged unions, parsing at boundaries, Testing Library, property tests | (d) |
| A little prose, only for judgment | `no-prose` | Classify each line as restatement, enforceable or judgment; keep a rule table | (e) |
| Runtime verification with a feature map and a CLI driver | `create-verification-skill`, `maintain-verification-skill` | The verification skill fallback in `SKILL.md`; the driver sketch | (f) |
| Formal verification and property-based testing | `create-formal-verification-skill`, `maintain-formal-verification-skill`, `statechart` | TLA+ with TLC, Lean, fast-check, Hypothesis, rapid; random driver sequences with invariants | (d), (g) |
| Review evidence, not diffs | `create-verification-skill` (Evidence section), `statechart`, `show-me-your-work` | PR template with an Evidence section and a CI check that requires it | (i), (k) |
| Risky changes prove their safety fact | `blast-radius`, `arena` | Name the safety fact and prove it at level 4 or 5 | (i) |
| Second opinions come from another vendor | `interrogate`, `arena`, operating-mode skill | The same prompt on a different vendor's model | (i), (j) |
| Spend most tokens on verification | operating-mode skill (verification on a cheaper worker model), setup skill (per-role models) | The role table; a tested driver that a cheap model can run reliably | (j) |
| Agents merge most of their own PRs | operating-mode skill's Shipping and Babysit playbooks | The merge gate on each head commit, high-risk paths read from the base branch, the revert monitor and a kill switch that cancels queued merges | (k) |
| Long runs leave an audit trail | `show-me-your-work` | Append-only TSV decision log ending with an Attention section | (i), (m) |
| Foundations before factories | `correct` and the verification skills, as prerequisites | The phased rollout and the readiness checklists | Phased rollout, checklists |
| The outer loop | `maintain-verification-skill`, `swarm`, `show-me-your-work`; autonomous-run playbooks | Release fuzzing in shadow mode first, with caps and a kill switch | (m) |

## Metrics to track

| Metric | Definition | What good looks like | Note |
|---|---|---|---|
| Revert rate | merged PRs later reverted, linked through the revert PR, divided by merged PRs; from the merged-PR records, by cohort, over 7, 30 and 90 days | steady or falling while throughput rises | Below the minimum sample, report insufficient data, not a rate |
| Throughput | merged PRs per week from the same records, split by human, agent and factory | rising | An outcome, not a goal |
| Release cadence | stable releases per week | frequent, without a rising revert rate | |
| Contributors | people with at least one merged PR per month | people with little context land good PRs | The checks carry the context |
| User-facing performance | startup, input latency, the key interactions | improving, never regressing | Gate regressions in CI once the numbers are stable |
| Verification share of tokens | tokens spent in verification roles divided by all tokens | the largest share | Most tokens should go to verification |
| Human review comments per PR | median and p90 over the merged-PR records, agent PRs and human PRs separately | falling | Falls as checks absorb corrections |
| Repeat corrections | corrections in a class that already has an enforcer | zero | Each one is a bug in the enforcer |
| Correction-to-check time | days from a correction to a merged check | one working day or less | |
| Prose ratio | rule table rows with an enforcer divided by all rows; instruction file lines | ratio rising, lines falling | |
| Ratchet totals | baselined violations per rule | falling | Should only go down |
| Escape hatches | disables, `@ts-expect-error`, `any`, `noqa`, `nolint` | falling | |
| Evidence coverage | share of product-code PRs whose evidence names their head commit | at least 90% | |
| Auto-merge share and its revert rate | `agent-auto` PRs divided by merged agent PRs, and that cohort's revert rate | most agent PRs auto-merge, reverting no more often than human-reviewed PRs | Compare with the `agent-reviewed` cohort |
| Verification health | smoke pass rate, flake rate, doctor failures | high pass rate, low flake rate | |
| Factory yield | bugs found per release, fix PRs merged, their revert rate, cost per merged fix | real bugs found and fixed, reverting no more often than other PRs | |
