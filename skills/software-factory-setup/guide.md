# Building an autonomous software factory: an implementation guide (after poteto)

This guide turns the ideas in Lauren Tan's (poteto) talk "All Code Is Slop (Except Mine)" (AI Engineer, published 2026-11-14) into steps you can apply to a real repository. It also draws on pstack, poteto's plugin of agent skills that implements many of the same ideas.

How to read it:

- Claims about the talk carry a timestamp such as [8:52]. The timestamp is the start of the caption segment that contains the words, so the words can come up to about 35 seconds later. A range such as [14:10-14:27] means the cited words or passage run from the first listed segment through the last; most ranges cover two segments, and a few summary citations cover three. Quotes come from auto-captions with filler words (uh, um) and stutters removed. Square brackets mark corrected names. `sources.md` has the full claims ledger.
- Material from pstack names the skill it comes from, for example "pstack `correct`". It comes from a digest of the skill files, not from the talk.
- Everything else is marked **Beyond the talk**. That covers most tool choices, configs, CI design, thresholds and the rollout plan.
- The configs and scripts were written for this guide and were not executed where it was written. Prove each one on your repo before you rely on it: it must fail on a real past violation and pass on main. Section (h) shows how.

Examples are TypeScript and React first, with notes for Python and Go. Paths such as `src/framework/` and `src/electron-main/` are example names.

## TL;DR

- Treat the "software factory" as a trust problem. Invest in the agent's environment until you can trust agents to do the right thing by default [1:20] [2:22].
- Spend effort in inverse-pyramid order: the codebase itself (API design, architecture), then lint rules, types, compilers and tests, then runtime and formal verification, and only a little prose [1:49] [2:22] [2:46].
- The codebase is one of the agents' largest inputs. Agents copy whatever looks like the established pattern, including workarounds and deprecated code, so keep it pristine [2:46] [4:21] [4:47].
- "Anything that requires nuance to use well often leads to slop" [5:14]. poteto's team banned useEffect in product code and allows it only inside its own framework [5:42]; this guide applies the same move to other nuanced APIs. Encode boundaries in directory names and enforce them with a dependency-graph check [6:00] [6:25].
- Ban almost all comments. Agents use them to justify workarounds, they go stale, and they are not enforceable [8:09] [8:31].
- Turn every correction into a deterministic check whose error message points at the root cause. Do it enough and nothing is left to review, so agents merge most of their own PRs [8:52] [9:21].
- Review verification artifacts instead of diffs: videos, screenshots, diagrams, formal verification [9:49]. Build a runtime verification skill with a feature map and a reusable, testable CLI driver [10:13] [10:34].
- Add formal verification (TLA+, Lean) and property-based UI tests as further layers. Most of poteto's token usage goes to verification [10:34] [11:01] [11:21] [11:44].
- Foundations before factories. If the inner loop produces slop, automating it produces more slop [15:18]. Once the foundations hold, add an outer loop, such as a release-triggered agent that fuzzes the build and opens and auto-merges fix PRs [16:19].
- Beyond the talk, this guide adds ratchets, a rule table, CI gates, auto-merge criteria, a revert-rate kill switch and a phased rollout with measurable exit criteria.

## The philosophy in brief

### Trust

poteto's thesis is that the job of a software engineer is now "figuring out how to maintain or even improve the quality of your code while massively increasing your productivity" [1:00-1:20]. Some people call the result a software factory. poteto frames it differently:

> "I like to keep it simple and I think of it as all about trust. Not blind trust but investing in your agents environment so you can trust that your agents are going to do the right thing." [1:20]

Getting there took poteto six months, "to a point where I could ship thousands of pull requests, a lot of them in my sleep" [1:20-1:49], and poteto expects it to "take you much less time" [1:49].

### The inverse pyramid

> "this inverse pyramid is how I think about where to spend time on your agent's environment." [1:49]

The slide is not available, so the table follows the spoken order. The first layer is where the talk starts and the last is the "little bit of prose".

| Layer | What the talk puts in it | Role | Talk |
|---|---|---|---|
| 1. The codebase | good API design, architecture, refactoring | deterministic: "using your code itself" | [1:49] |
| 2. Static checks and tests | lint rules, type systems, compilers, "different kinds of testing" | deterministic | [1:49] [2:22] |
| 3. Verification | runtime and formal | find bugs, check properties and invariants, check that the agent understood your intent | [2:22] [2:46] |
| 4. Prose | rules, skills, AGENTS.md | "things that require judgment" | [2:46] |

Layers 1 and 2 work together "to constrain what agents can do and force them to do the right thing by default" [2:22]. The working rule that follows:

> "whenever you're correcting your agent, think about how you can make that a deterministic check instead of adding another line to your rules or your agents.md because it's far more reproducible when it's in code and it lets you trust it more." [3:10]

### The codebase is a garden

> "Agents generate their outputs based on their inputs. And so the quality of the input really matters, and it just so happens that your codebase is one of the largest inputs." [2:46-3:10]

Code now arrives almost as a continuous stream. In 2024 poteto would go into work and review three pull requests from colleagues; today "that number is more like 300", and "every engineer is now a team of hundreds or even thousands of agents" [3:31]. The constraints you impose "are the concrete foundations that the new code that your agents write grow around" [4:01]. The flip side:

> "any workarounds, anti-patterns, deprecated code, tech debt, it's now likely to be just copied by the next agent since it looks like the established pattern in your codebase." [4:21]

So "you want to make your codebase as pristine as possible so that agents are always copying the good stuff" [4:47]. A related lesson from poteto's framework work: "anything that requires nuance to use well often leads to slop" [5:14]. The talk calls code that grows around good constraints "organic architecture" [4:47] [16:53].

### Foundations before factories

The talk's closing advice:

> "whenever you correct your agent, try and do it by improving your codebase first. You know, start with a lint rule to prevent new occurrences of anti-patterns and then clean up those old patterns as well. And then make sure that your verification story is really strong. A lot of this work is a prerequisite to automation anyway." [14:55-15:18]

> "if your inner coding loop produces slop, then automating that loop just produces more slop and you need to throw more and more and more tokens at the problem" [15:18]

Once the codebase, static analysis and verification are in place, "you can really easily build your own factory on top of these foundations" [15:46].

### What the talk reports

| Result | Talk |
|---|---|
| poteto shipped 3,000 PRs to production in one month ("last month" at the time of the talk) | [0:36] |
| The team shipped 11,000 PRs to production in one month | [13:16] |
| A new stable client version about once a day | [13:44] |
| About 227 people contributed at least one PR in October, including drive-by contributors without much context | [13:44] |
| The share of PRs reverted fell on a relative basis and is steady at about half a percent | [14:10-14:27] |
| Performance improved since launch: startup, typing, opening new chats, switching chats | [14:27] |
| Formal verification has found "quite a few bugs"; UI property-based testing has "caught a few UI bugs" | [11:01-11:21] [11:44] |
| On each release, an agent fuzzes the build and its fix PRs auto-merge | [16:19] |

These are the speaker's own numbers. The talk does not say how reverts are counted or over what window. Use them as a reference point, not a target for your repo.

## Step-by-step setup

Each step opens with a sources line: what comes from the talk, what comes from pstack, and what this guide adds.

### (a) Audit the repo and baseline metrics

*Sources. Talk: the health signals poteto reports are PR volume [13:16], release cadence [13:44], revert rate [14:10] and performance [14:27]. pstack `correct`: find mistake classes in commits, reverts, review comments, instruction files and workaround comments; a class counts after two occurrences. Beyond the talk: the commands, the review-comment metric and the scoring.*

You cannot show that the investment worked without a before number. Record these on day 1 in a dated file such as `docs/factory/baseline.md`.

| Metric | How to get it | Why it matters |
|---|---|---|
| Merged PRs per week | first-parent commits on main | throughput |
| Revert rate, 30 and 90 days | `scripts/revert-rate.sh` from section (k) | the talk's quality signal under high volume [14:10] |
| Human review comments per merged PR (median, p90) | GitHub API, below | what review still catches by hand |
| Recurring correction classes, with counts | review comments, reverts, instruction files, workaround comments | the backlog for section (h) |
| Agent instruction size | lines in AGENTS.md, CLAUDE.md, rules directories | prose you will convert or delete |
| Escape hatches | counts of `eslint-disable`, `@ts-ignore`, `as any`, `# type: ignore`, `noqa`, `//nolint` | where checks are already bypassed |
| Ways to do each common job | for example the number of HTTP clients or data-fetching patterns | each extra way is a pattern agents will copy [4:21] |
| Time to a verified run | can an agent launch the app from an empty data dir and see one feature work, and how long does it take? | readiness for section (f) |
| User-facing performance | the paths users feel, such as startup and input latency | the talk tracks these [14:27] |

Merged PRs and reverts, on any git host:

```bash
git fetch origin main
git log origin/main --first-parent --since="30 days ago" --format='%h %s' > merged.txt
wc -l < merged.txt
grep -cE '^[0-9a-f]+ Revert ' merged.txt
```

Human review comments on GitHub (`date -d` is GNU; use `date -v-30d` on macOS). Inline review comments live under `pulls/comments`; general PR conversation comments live under `issues/comments`, so pull both if your team uses both:

```bash
since=$(date -u -d '30 days ago' +%Y-%m-%dT%H:%M:%SZ)
gh api --paginate "repos/{owner}/{repo}/pulls/comments?since=$since&per_page=100" \
  --jq '.[] | select(.user.type == "User") | [(.pull_request_url | split("/") | last), .user.login, (.body | gsub("\\s+"; " ") | .[0:200])] | @tsv' \
  > review-comments.tsv
cut -f1 review-comments.tsv | sort | uniq -c | sort -rn | head
```

PRs with zero comments do not appear in that file. Join it against `gh pr list --state merged --limit 500 --json number,mergedAt` before you compute a median.

Raw material for correction classes:

```bash
git log --since="90 days ago" --format='%h %s' | grep -iE 'revert|address review|follow-?up|fix (lint|types|tests)'
git grep -nIiE 'workaround|hack|for now|temporar|TODO|FIXME|XXX' -- src
git grep -cIE 'eslint-disable|@ts-ignore|@ts-expect-error|as any' -- src
git ls-files | grep -iE '(^|/)(agents|claude)\.md$|^\.cursor/rules/|copilot-instructions\.md$' | xargs wc -l
```

Give `review-comments.tsv`, the revert list and the grep output to an agent and ask for mistake classes, each with a count and two example links. Keep the result as a ledger, for example `docs/factory/corrections.tsv` with the columns `date, class, examples, status, enforcer`. Every line in an existing AGENTS.md or rules file is a past correction in disguise, so add those too. The ledger drives sections (c), (e) and (h).

Dead code and duplicate patterns: `npx knip` for TypeScript, `vulture` for Python, `deadcode ./...` (from `golang.org/x/tools/cmd/deadcode`) or staticcheck's unused check for Go.

Score the repo with the audit table in `SKILL.md`: 0 to 3 per dimension, with evidence for each score.

### (b) Architecture that constrains

*Sources. Talk: architecture is the first layer [1:49]; useEffect is allowed only inside framework APIs [5:42-6:00]; directory structure carries context and imports across it are banned by a dependency graph analyzer [6:00] [6:25]; timers were patches over an architecture clash [7:19]. pstack `correct`: eliminate mistakes with architecture first (one owner per state, one supported way, hide internals, single source of truth, delete old ways and dead code an agent would copy). Beyond the talk: the tools and configs.*

#### One supported way per concern

List the concerns agents touch most: data fetching, state, subscriptions, scheduling, IPC or RPC, persistence, errors, logging, feature flags, styling. Name one supported way for each. Put anything that needs nuance behind a small API in one place, and ban the raw primitive everywhere else. That general rule is this guide's; the talk's case is a single API.

poteto's team did this for useEffect in Dune, a client framework "kind of like Next.js for Electron apps" [4:47-5:14]. Its interesting part is "a lot of constraints and lint rules" that encode lessons from building desktop apps [5:14]. useEffect "really requires a lot of nuance to use well. And agents are not good at using it" [5:42]. So it is banned in product code and "only allowed in some places inside of Dune APIs" [5:42-6:00], and "this problem has now been categorically eliminated, and we never need to catch that during code review again" [6:00].

**Beyond the talk:** a sketch of the pattern. The nuanced primitive lives in `src/framework/`, and product code imports the wrapper.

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

> "we have these two top-level directories literally called Electron renderer and Electron main, and imports between them are forbidden or banned by our dependency graph analyzer and some lint rules." [6:25]

The problem it addresses was seen in Cursor, another Electron app: agents "would often import main thread code into the renderer thread, which would cause long tasks and jank" [6:00-6:25]. In Grok Bot and Dune apps the split is now "very very conventional" [6:25]. The directory name tells the agent where code runs. The dependency check makes the wrong import impossible to merge. These "are simple lint rules to set up, but it means one less thing that we need to review" [6:25].

**Beyond the talk:** apply the same idea to whatever split matters in your stack: `server/` and `client/` in a web app, `domain/` and `infra/` in a backend, `internal/` in Go.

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

Agents copy what looks established [4:21], so dead code is not harmless. pstack `correct` says to delete old ways and dead code an agent would copy, and pstack lists a principle named "Migrate Callers Then Delete Legacy APIs".

**Beyond the talk:**

1. Run a dead-code finder (knip, vulture, deadcode) and delete what it finds, in small PRs.
2. Finish or revert half-done migrations. Two live ways to do one job is the worst case, because agents will pick either.
3. Delete commented-out code and stale examples in docs.
4. If you cannot delete a legacy module yet, fence it: a dependency rule that forbids new importers, with the current importers baselined.

#### Fix the clash, not the symptom

In Cursor, agents "really loved using imperative timers", such as setTimeout, requestAnimationFrame and requestIdleCallback, as quick fixes, because "they were really patching over an architecture clash between VS Code's imperative style and React's declarative style" [7:19]. That choice of architecture "made both the client and the agent performance much worse" [7:19-7:49]. Timers created and destroyed in bulk cause "a lot of major garbage collection, which causes a lot of lag and jank" [7:49], and the timers spread until "the performance of the app really suffered" [8:09].

The talk does not say how that clash was resolved. **Beyond the talk:** when agents keep reaching for the same workaround, look for the mismatch they are patching. Ban the workaround so it stops spreading (section c). Then add a boundary that makes the right thing easy, such as the `createSource` adapter above, which turns imperative events into state React can read declaratively.

### (c) Lint rules that name the fix

*Sources. Talk: things that need nuance often lead to slop [5:14], and useEffect is banned in product code [5:42]; ban 99% of comments [8:09]; lint errors that point the agent at the root cause [8:52]; prevent new occurrences, then clean up old ones [15:18]. pstack `correct`: the error names the replacement; if a pattern is already common, fail only on additions (a ratchet); prove each check fails on a real past mistake; same command locally and in CI; exceptions inline with reason, expiry and human approval. pstack `no-comments`: delete comments that justify workarounds and fix the cause. Beyond the talk: the configs and scripts.*

> "we now have lint rules that give good and very helpful error messages telling the agent to fix the root cause, the real problem rather than just patch around it." [8:52]

**Beyond the talk:** a message that works for an agent has four parts. It says what is banned, why in one clause, what to use instead (with the import path), and where to add a capability if the replacement does not fit, for example "add it to src/framework with a test". It never suggests disabling the rule.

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

`src/framework/` is the one place the raw primitives are allowed, which mirrors useEffect being allowed only "inside of Dune APIs" [5:42-6:00]. The talk presents timers as an anti-pattern it saw in Cursor [7:19]; it does not say Grok Bot bans them with a lint rule. Ban them if your own corrections ledger says agents misuse them.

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

The talk gives four reasons to ban comments: they "go stale easily" [8:09]; humans "really don't bother reading" them [8:09-8:31]; they give an agent "an escape hatch to justify not doing the right thing because it's hard" [8:31]; and "they're not enforceable" [8:31]. In Cursor, agents wrote comments "explaining why this quick fix was justified", and the quick fix spread [7:49-8:09]. In Grok Bot the team "decided to just ban 99% of comments" [8:09].

The talk does not say which 1% survives or how the ban is enforced. **Beyond the talk:** ban comments in product code except machine-read directives, with a custom rule and a ratchet for existing comments. Run pstack `no-comments` on every agent diff before review: it deletes justification comments and fixes the cause, and it offers an encoding (type, runtime check, test or lint) for constraint comments such as "do not remove" before deleting them.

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

> "start with a lint rule to prevent new occurrences of anti-patterns and then clean up those old patterns as well." [15:18]

pstack `correct` says the same thing in mechanism form: if a pattern is already common, fail only on additions. That is a ratchet.

Option 1, ESLint only: ESLint 9.24 and later has bulk suppressions built in. Check `npx eslint --help` for the exact flags in your version.

```bash
npx eslint . --suppress-rule local/no-comments
npx eslint .
npx eslint . --prune-suppressions
```

The first command records current violations of one rule in `eslint-suppressions.json`. The second fails only on violations beyond the recorded counts. The third lowers the counts after a cleanup.

Option 2, any linter: a ratchet that counts violations per file and rule and never lets a count grow. It reads `file<TAB>rule` lines on stdin, so any tool with JSON output can feed it. `--init` writes the first baseline (a human reviews that PR). The default mode fails on any increase, and also fails when counts have dropped so the lower baseline gets committed. `--update` only ever lowers counts.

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

Guard the baselines. Only `--update` should change them, and it only lowers counts. Put `.ratchet/` under CODEOWNERS (section k) and run a guard in CI that fails if any count is higher than on the base branch. `scripts/ratchet-guard.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

base="${1:-origin/main}"
status=0
for file in .ratchet/*.tsv; do
  [ -e "$file" ] || continue
  git show "$base:$file" > /tmp/ratchet-base.tsv 2>/dev/null || : > /tmp/ratchet-base.tsv
  awk -F'\t' -v name="$file" '
    FILENAME == ARGV[1] { base[$2 FS $3] = $1; next }
    !(($2 FS $3) in base) || $1 > base[$2 FS $3] { print name ": baseline raised: " $0; bad = 1 }
    END { exit bad }
  ' /tmp/ratchet-base.tsv "$file" || status=1
done
exit "$status"
```

A renamed file shows up as new entries. That is deliberate: a human approves the move, or the agent fixes the violations.

#### Exceptions

pstack `correct` allows exceptions only inline, with a reason, an expiry and human approval. **Beyond the talk:** one way to make that mechanical.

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

For approval, have CI look for added `eslint-disable` or `@ts-expect-error` lines in the PR diff and require an approving review from a human code owner when it finds one.

#### What to ban first

Ban what your corrections ledger says agents get wrong, not a generic list. The talk's examples are useEffect [5:42], imperative timers [7:19] and imports across the main and renderer split [6:25]. **Beyond the talk:** common candidates across stacks.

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

*Sources. Talk: type systems, compilers and "different kinds of testing" belong to the deterministic layers that constrain agents [1:49-2:22]. pstack `correct`: enforce with types before lint, then test behavior. pstack also lists principles named "Type System Discipline", "Model the Domain" and "Test Behavior Not Implementation" (names only in the digest). Beyond the talk: everything specific below.*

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

Mock only at production boundaries: payment providers, third-party APIs, the clock. pstack `create-verification-skill` states this rule for verification evidence; it applies just as well to tests.

For pure logic, add property-based tests. They are cheap, and they often find the case nobody thought to write. This one checks a virtualized list's visible range. The talk's team proved properties of its own virtualization library in Lean [11:01]; a property test is a cheaper first step for the same class of bug.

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

*Sources. Talk: prose is the last and smallest layer, for "things that require judgment" [2:46]; corrections should become checks instead of "another line to your rules or your agents.md" [3:10]; agents use Markdown, including rules and skills, to "write down their justifications for not doing the right thing" [6:53]; they "over rotate on some small correction that you made, and they treat it like a hard rule that can never be broken ever again" [6:53-7:19]. pstack `correct`: keep a rule table in the agent instruction file pairing each rule with its enforcer; a repeat correction on an unenforced rule must be fixed structurally; drop rules whose mistake can no longer happen. pstack `no-prose`: classify each claim as restating code, mechanically enforceable, or irreducible judgment; delete restatements; convert enforceable claims to checks and delete the prose; keep operational and security guardrails until real enforcement exists; shrink always-on root files. pstack `principle-encode-lessons-in-structure`: "If the fix is structural, only use the structural fix. The instruction is the symptom." Beyond the talk: the skeleton.*

What belongs in prose and what does not:

| Keep in prose | Keep out of prose |
|---|---|
| Judgment that cannot be checked yet: design trade-offs, product taste | Anything a type, lint rule, test or CI check enforces (point to the enforcer instead) |
| The one command to run, and where the skills live | Restatements of what the code already shows, such as the framework name or a folder list an agent can read itself |
| Operational and security guardrails until they are enforced, such as "never deploy" | One-off corrections, which agents over-rotate on [6:53] |
| The rule table, as an index of enforcers | Justifications for workarounds |
| Pointers to on-demand skills and path-scoped rules | Style a formatter owns |

pstack `principle-encode-lessons-in-structure` covers the case where a lesson cannot be encoded: "make the instruction more prominent and add an example of the failure mode."

To prune an existing file, go line by line with pstack `no-prose` (or by hand). Restatement: delete it. Enforceable: write the check, prove it fails on a real violation, delete the line and add a table row. Judgment: keep it, or move it to a skill or a path-scoped rule so it only loads where it applies. `no-prose` also describes a blinded ablation eval (full file, domain-only, minimal; three replicates; a pre-registered prune rule; grading by another vendor's model) for when you want proof that the surviving prose helps.

**Beyond the talk:** keep one file. Write AGENTS.md and point tool-specific files at it, for example a CLAUDE.md that only imports AGENTS.md.

A sample skeleton, under 60 lines on purpose:

```markdown
# AGENTS.md

Rules that can be checked are checked. The table says where. If a check fails, its message names the fix.

## Before you push
- Run `npm run check`. CI runs the same command.
- Do not edit lint config, baselines (`.ratchet/`), CI files or this file to get a green build. Those changes need a human.

## Verify like a user
- Use the `verify-app` skill for any user-visible change. Attach its evidence to the PR (see the PR template).
- Feature names and user vocabulary are in `.cursor/skills/verify-app/features/README.md`.

## Rules and their enforcers
| Rule | Enforced by | Fix named in the message |
|---|---|---|
| No useEffect in product code | `local/no-use-effect` (ESLint) | yes |
| No timers in product code | `no-restricted-syntax` (ESLint) | yes |
| Renderer never imports main-process code | dependency-cruiser `renderer-imports-main` | yes |
| No comments except directives | `local/no-comments` + ratchet | yes |
| Chat state is a tagged union | TypeScript (`ChatState`) | compile error |
| Lint exceptions need a reason and an expiry | `scripts/exceptions.sh` | yes |
| Prefer deleting a code path over adding a flag to it | judgment | |

## Judgment (not enforceable yet)
- Prefer deleting a code path over adding a flag to it.
- Irreversible actions (deploys, force-push, data deletion, messages to users) need a human.

## Where things live
- `src/electron-main`, `src/electron-renderer`, `src/shared`: what runs where. Imports across them are checked.
- `src/framework`: the only place raw React effects and timers are allowed. Add capabilities here, with tests.
```

When the same correction happens twice for a rule marked "judgment", pstack `correct` says to fix it structurally. Change the row to name an enforcer, or delete the row once the mistake can no longer happen.

### (f) A runtime verification skill that drives the app like a user

*Sources. Talk: code review "has now really shrunk into looking at verification artifacts" [9:49]; runtime verification means "giving your agent a way to run the code for itself and use debugging tools that, you know, human developers use as well, like the Chrome DevTools protocol" [9:49-10:13]; the skills include a feature map, "kind of like a site map of all of the features that are available in your application from the user's point of view" [10:13], which gives "shared vocabulary" [10:34]; custom CLIs inside the skills let agents "reuse the CLI and the driver every time, which cuts down on token usage and is also testable" [10:34]. pstack `create-verification-skill`: the interview, the section layout, the feature-file template, the evidence rules and the end-to-end proof. pstack `maintain-verification-skill`: the upkeep loop. Beyond the talk: the sample code and file contents.*

The feature map solves a specific problem: with it, "agents don't need to guess when you say, you know, the thingy in the left sidebar" [10:13]. The CLI cuts token usage and can itself be tested [10:34]. **Beyond the talk**, the reason it helps: an agent that writes a fresh browser script for every check spends tokens on it and can make new mistakes each time, while a driver with named commands is reviewed and tested once.

#### Interview the repo first

pstack `create-verification-skill` starts by interviewing the repo on five points. **Beyond the talk:** the questions under each.

| Point | Questions |
|---|---|
| Surface | What does the user touch: a desktop window, web pages, a CLI, an HTTP API? |
| Run | What exact command starts it from a clean checkout? How do you know it is usable, not just started? |
| Drive | How does a program act on it: CDP, Playwright, a pty, HTTP calls? Which handles are stable (roles, accessible names, test IDs)? |
| Observe | Where do results land: the DOM, logs, files, a database, network calls? |
| Isolate | How do runs avoid colliding: temp data dir, free port, throwaway account, separate database? |

#### Layout

pstack generates the skill at `.cursor/skills/verify-<app>/`. Use your agent's project skills directory if it differs.

```text
.cursor/skills/verify-app/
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
```

#### SKILL.md for the verification skill

The six sections come from pstack `create-verification-skill`. The text inside them is a sample for an Electron app.

```markdown
---
name: verify-app
description: Launch the desktop app from an empty data dir, drive it like a user, and capture evidence. Use before opening any PR that changes user-visible behavior.
---

# Verify the app

## Launch
`bin/verify launch` starts the current build with a fresh data dir and a CDP port, then returns only when the main window accepts input. It prints the run dir. Every run starts from empty data. Teardown is `bin/verify cleanup`.

## Doctor
`bin/verify doctor` is read-only and answers one question: is this instance worth driving? It checks that CDP answers, that the build SHA in the window matches `git rev-parse HEAD`, and that the data dir is the one launch created. Each failure prints the fix. Run it before the first drive and after any failure.

## Drive
Find the feature in `features/README.md` using the user's words, then use the commands in its "Driving it" section. Selectors are roles and accessible names, never CSS classes. If a step you need is missing, add it to the driver with a test. Do not script around the driver inline.

## Evidence
Follow the real user path. For each claim in the PR, capture the action and the resulting state with `bin/verify shot <name>`, and record a video for multi-step flows if the driver supports it. Check side effects where they land: the file on disk, the stored record, the network call. Mock only at production boundaries. If a command has a dry-run mode, record what the dry run skipped. Never weaken the journey to make it pass.

## Cleanup
`bin/verify cleanup` stops only the processes launch started and deletes the run's data dir. Evidence in `artifacts/verify/` stays.

## Helpers
- `bin/verify launch`, `bin/verify doctor`, `bin/verify restart`, `bin/verify cleanup`
- `bin/verify shot <name>`
- `bin/verify smoke`: launch, doctor, one journey per top feature, cleanup (used by CI)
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

A feature file uses the four headings from pstack `create-verification-skill`. `features/chat-list.md`:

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
- `bin/verify chat-list seed 5` creates five chats through the UI, not by writing files
- `bin/verify chat-list pin "Chat 3"`
- `bin/verify chat-list rename "Chat 3" "Trip plan"`
- `bin/verify chat-list assert-pinned "Trip plan"`
- `bin/verify restart`, then `assert-pinned` again, to prove persistence

## Gotchas
- Pins are written to disk after the next idle tick. Assert persistence only after `bin/verify restart`; reading the store file proves nothing about what the user sees.
- The list truncates titles at 40 characters. Assert on the accessible name, which is not truncated.
- Search is debounced. The driver's `search` step waits until the result count settles.
```

Start with the top three to five features, as pstack suggests, and grow the map as features change.

#### The custom CLI driver

A sketch in TypeScript with Playwright attached over CDP. It shows the shape that matters: one command per user-level step, one line of JSON out, errors that name the next command to run, and cleanup that only touches what launch started. Process-group signals are POSIX only.

`driver/cli.ts`:

```ts
import { execFileSync, spawn } from 'node:child_process';
import { existsSync, mkdirSync, readFileSync, rmSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';
import { chromium, type Page } from 'playwright';
import { chatList } from './features/chat-list';

const RUN_DIR = process.env.VERIFY_RUN_DIR ?? '.verify-run';
const ARTIFACTS = process.env.VERIFY_ARTIFACTS ?? join('artifacts', 'verify', 'local');
const PORT = Number(process.env.VERIFY_CDP_PORT ?? 9333);

async function withPage<T>(fn: (page: Page) => Promise<T>): Promise<T> {
  const browser = await chromium.connectOverCDP(`http://127.0.0.1:${PORT}`);
  try {
    const page = browser.contexts()[0]?.pages()[0];
    if (!page) throw new Error('No app window. Run `bin/verify launch`, then `bin/verify doctor`.');
    return await fn(page);
  } finally {
    await browser.close();
  }
}

async function waitUntilUsable(timeoutMs = 30_000) {
  const deadline = Date.now() + timeoutMs;
  while (Date.now() < deadline) {
    try {
      return await withPage(async (page) => {
        await page.getByRole('main').waitFor({ timeout: 1_000 });
        return { ready: true, runDir: RUN_DIR };
      });
    } catch {
      await new Promise((resolve) => setTimeout(resolve, 250));
    }
  }
  throw new Error(`App not usable after ${timeoutMs} ms. Check that the build succeeded, then rerun \`bin/verify launch\`.`);
}

function stopGroup(pid: number): boolean {
  try {
    process.kill(-pid, 'SIGTERM');
    return true;
  } catch {
    return false;
  }
}

const commands: Record<string, (...args: string[]) => Promise<unknown>> = {
  async launch() {
    rmSync(RUN_DIR, { recursive: true, force: true });
    mkdirSync(join(RUN_DIR, 'data'), { recursive: true });
    const child = spawn(
      'npx',
      ['electron', '.', `--remote-debugging-port=${PORT}`, `--user-data-dir=${join(RUN_DIR, 'data')}`],
      { detached: true, stdio: 'ignore' },
    );
    child.unref();
    writeFileSync(join(RUN_DIR, 'pid'), String(child.pid));
    return waitUntilUsable();
  },
  async doctor() {
    const head = execFileSync('git', ['rev-parse', 'HEAD'], { encoding: 'utf8' }).trim();
    const sha = await withPage((page) => page.evaluate(() => document.documentElement.dataset.buildSha));
    if (sha !== head) throw new Error(`Stale build: app is ${sha}, HEAD is ${head}. Rebuild, then run \`bin/verify launch\`.`);
    return { ok: true, sha, dataDir: join(RUN_DIR, 'data') };
  },
  async shot(name = 'step') {
    mkdirSync(ARTIFACTS, { recursive: true });
    const path = join(ARTIFACTS, `${Date.now()}-${name}.png`);
    await withPage((page) => page.screenshot({ path }));
    return { path };
  },
  'chat-list': (step = '', ...args) => withPage((page) => chatList(page, step, args)),
  async cleanup() {
    const pidFile = join(RUN_DIR, 'pid');
    const stopped = existsSync(pidFile) && stopGroup(Number(readFileSync(pidFile, 'utf8')));
    rmSync(join(RUN_DIR, 'data'), { recursive: true, force: true });
    return { stopped, kept: ARTIFACTS };
  },
};

const [name = 'help', ...args] = process.argv.slice(2);
const command = commands[name];
if (!command) {
  console.error(`Unknown command "${name}". Commands: ${Object.keys(commands).join(', ')}`);
  process.exit(2);
}
command(...args).then(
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

`restart` and `smoke` are left out to keep the sketch short; they compose the commands above. The doctor's build check assumes the app stamps its commit on the root element (`<html data-build-sha="...">`), which is worth adding: driving a stale build is a common way to "verify" code that never ran. The driver lives outside `src/`, so product-code rules such as the timer ban do not apply to it.

`driver/features/chat-list.ts` keeps feature steps next to the feature file they serve:

```ts
import type { Page } from 'playwright';

export async function chatList(page: Page, step: string, [title = '', newTitle = '']: string[]) {
  const sidebar = page.getByRole('navigation', { name: 'Chats' });
  switch (step) {
    case 'pin':
      await sidebar.getByRole('button', { name: `Pin ${title}` }).click();
      return { pinned: title };
    case 'rename':
      await sidebar.getByRole('button', { name: `Rename ${title}` }).click();
      await page.getByRole('textbox', { name: 'Chat title' }).fill(newTitle);
      await page.keyboard.press('Enter');
      return { renamed: title, to: newTitle };
    case 'assert-pinned':
      await sidebar.getByRole('list', { name: 'Pinned' }).getByText(title).waitFor({ state: 'visible', timeout: 5_000 });
      return { pinned: true, title };
    default:
      throw new Error(`Unknown chat-list step "${step}". Steps: pin, rename, assert-pinned.`);
  }
}
```

The driver's own tests (`cli.test.ts`, beyond the talk) run in CI. Point each command at a small fixture page and assert that it prints one line of JSON, that unknown commands exit 2 with the command list, and that `cleanup` keeps artifacts and stops only its own process group. That is what "also testable" [10:34] buys: a broken driver fails its own tests instead of failing an agent's verification run in a confusing way.

Other stacks, beyond the talk:

- Web apps: let Playwright launch the browser against a dev or preview server started by `launch`.
- CLIs: the driver runs the built binary in a temp HOME with fixture inputs. Evidence is the captured stdout, stderr and resulting files.
- HTTP services: `launch` starts the real binary with a temp database (Docker Compose or testcontainers). Evidence is request and response logs plus the stored rows.
- Python and Go: Playwright has a Python API; chromedp drives CDP from Go. For services, build the real binary and drive it over HTTP rather than calling handlers in-process.

#### Prove it, then keep it current

pstack `create-verification-skill` is blunt: "A generated skill that was never executed is a draft, not a deliverable." Before you call the skill done, have a fresh agent session run it end to end from a clean checkout. Then check three things: the evidence exists after cleanup, no process the run started is still alive, and doctor fails when you point it at a stale build.

Run pstack `maintain-verification-skill` on a schedule. It edits only the verification skill's directory, never product code. It sends one read-only subagent per feature file to explain the feature from source and flag drift, sweeps recent changes for unmapped surfaces, and requires a live pass even when the source looks clean. It sorts findings into doc drift, harness gaps and product gaps. Product gaps are reported, not papered over. The outcome is clean, changed (one PR of proven fixes) or blocked.

### (g) Formal verification and property-based testing

*Sources. Talk: runtime verification is "the most basic example" of verification [9:49]; the team "recently" started using TLA+ "to do some model checking of major user flows such as notifications across multiple devices and platforms" [10:34-11:01] and Lean "for proving certain algorithms", including a check that its custom virtualization library has no "flickering or jittering problems" [11:01]; formal verification has "already found quite a few bugs" but is "certainly not a silver bullet", just "another layer" [11:01-11:21]; the team "just started looking at" property-based testing for UIs with a library called Bombadil, which "caught a few UI bugs" [11:21-11:44]; formal verification also helps you "reason about how your product should work and whether your agents really understand your intent and goals" [12:52]; poteto's `statechart` skill visualizes state machines from the user's point of view, reviewed "alongside the videos and screenshots" [12:52-13:16]. pstack `create-formal-verification-skill`, `maintain-formal-verification-skill` and `statechart`: target selection, tool choice and the musts below. Beyond the talk: the decision table and the example.*

#### When

After runtime verification works. The talk orders it that way: runtime verification is the basic case [9:49] and formal verification came "recently" [10:34]. poteto is "still experimenting with this approach overall" [11:01], so treat the first target as an experiment with a clear success test: did it find a real bug, or prove a property you could not test cheaply?

#### Pick the first target

pstack `create-formal-verification-skill` picks "a promise the code makes, where a break harms users and tests rarely reach the case that breaks it." **Beyond the talk:** good places to look are sync across devices, retries and offline queues, notifications, session and auth state machines, upload pipelines, ordering in event streams, and algorithms whose properties must hold for all sizes (virtualization, diffing and merging, pagination cursors, scheduling).

Let the question pick the tool. The first four rows follow pstack. The last row and the examples column come from the talk.

| Question | Tool | Talk example |
|---|---|---|
| Can some order of events break a promise? | Model checker; pstack's default is TLA+ with TLC | notifications across devices and platforms [10:34-11:01] |
| Does a property hold for every size of input? | Proof assistant, such as Lean | virtualization without flicker or jitter [11:01] |
| Is there a verifier for the language the code is written in? | Code verifier | |
| No verifier fits | Property-based tests on the real code | |
| Does the real UI keep its promises under random interaction? | UI property-based testing | Bombadil [11:21-11:44] |

#### The musts

From pstack `create-formal-verification-skill`. The spec or proof must be:

- True to the code, not to an idealized design.
- Able to fail: "Show each property failing on a broken variant."
- Honest: findings stay findings. Never weaken a property to make it pass.
- Honest about scope: say what the model leaves out.
- Readable without the tool.
- Cheap to rerun, so it can run in CI.
- Kept in step with the code, with a coverage record and a sync commit. pstack `maintain-formal-verification-skill` handles upkeep.

pstack `statechart` adds two practices. It runs TLC or Lean and draws Mermaid charts in the operator's words, with TLA+ rules as INVARIANTs and bug paths shown as plain steps. And "When a TLA+ model describes code, replay each bug path against the real code as a test or live repro."

#### A small example

**Beyond the talk**, and not run through TLC where this guide was written: a model of "read" state syncing across devices, in the spirit of the talk's notifications example. `ReadSync.tla`:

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

TLC should report a trace: the phone marks the item read, both messages drop, nothing is pending, and the laptop still shows it unread. If your real sync code can lose messages, that trace is a bug report. Replay it against the real code as a test, per pstack `statechart`.

The chart a reviewer reads, in user words:

```mermaid
stateDiagram-v2
    [*] --> Unread
    Unread --> ReadHere: user opens it on this device
    ReadHere --> ReadEverywhere: sync reaches every other device
    Unread --> ReadEverywhere: read on another device, sync arrives here
```

#### Property-based UI testing

The talk names Bombadil and gives no further detail [11:21-11:44]; see its documentation for usage. **Beyond the talk:** you can get part of the benefit with the pieces from section (f). Generate random sequences of feature-map steps (open, pin, rename, delete, search), run them through the driver, and check invariants after every step: no uncaught errors in the console, no duplicate rows in the Pinned group, the header count equals the number of rows, no spinner visible for more than a few seconds. Shrink any failing sequence to the shortest one that still fails, and file it with the driver commands as the repro.

### (h) The correction loop: every correction becomes a check

*Sources. Talk: "every time we correct our agents, it turns into one of these deterministic checks or we think about how to categorically eliminate that problem in the code through better API design, through better architecture" [8:52-9:21]; "if you do this enough times, you'll find that you have just less things to look out for in code review. And at some point you'll realize there's nothing left to review" [9:21]. pstack `correct`, `no-prose`, `no-comments`, `reflect` and `principle-encode-lessons-in-structure`. Beyond the talk: the ledger, the proof commands and the PR checklist.*

pstack `correct` states the goal: "The operator keeps correcting agents in this repo for the same mistakes. Change the repo so the next agent can't make them." It assumes every contributor is an agent that sees only the files it opened, copies the nearest example, and takes the shortest path that compiles.

The loop:

1. **Capture.** Every human correction goes in the ledger from section (a): review comments, chat corrections, reverts, follow-up fixes. pstack `reflect` mines session transcripts for corrections, discovered quirks, skipped checks and skills that should have fired. It routes enforceable items to a backlog for lints and scripts, not to prose, and waits for approval before it edits any skill.
2. **Classify.** pstack `correct` counts a mistake class once it has happened twice.
3. **Fix at the highest level that works**, in pstack `correct`'s order:
   1. Eliminate it with architecture: one owner per state, one supported way, hidden internals, a single source of truth, and deletion of old ways and dead code an agent would copy.
   2. Enforce it with types. Failing that, a lint rule or CI check whose error names the replacement. If the pattern is already common, fail only on additions.
   3. Test the behavior.
   4. Write docs or rules last, and only for judgment.
4. **Prove it.** pstack `correct` requires each new check to fail on a real past mistake, not only on a made-up example, and to run as the same command locally and in CI. Ways to do it are below.
5. **Ratchet and clean up.** Baseline the existing occurrences and burn them down, as the talk says: "start with a lint rule to prevent new occurrences of anti-patterns and then clean up those old patterns as well" [15:18]. Use pstack `principle-build-the-lever` for the cleanup: "When the work isn't trivial, build the tool that does it (a codemod, script, generator, or rerunnable check) instead of doing it by hand." Fix the first instance by hand, then build the tool and rerun it on that instance.
6. **Update the table, delete the prose.** Add the rule table row with its enforcer (section e). Delete any instruction the check now covers. pstack `principle-encode-lessons-in-structure`: "If the fix is structural, only use the structural fix. The instruction is the symptom."
7. **Watch for repeats.** pstack `correct` says a repeat correction on an unenforced rule must be fixed structurally. Beyond the talk: a repeat correction on an enforced rule is a bug in the enforcer, so fix the check.

Proving a check against a real past violation, beyond the talk. Find the commit that introduced the mistake, then lint the old version of the file with the new rule, without checking it out:

```bash
git show 3f2c1ab:src/electron-renderer/chat/ChatList.tsx \
  | npx eslint --stdin --stdin-filename src/electron-renderer/chat/ChatList.tsx
```

It must exit 1 and print the new message. Python works the same way:

```bash
git show 3f2c1ab:myapp/api/chats.py | ruff check --stdin-filename myapp/api/chats.py -
```

For graph rules (dependency-cruiser, import-linter, depguard), check out the violating commit in a separate worktree, copy in the new config, and run the check there. It must fail with the new rule's name. Paste the command and its output into the PR.

pstack `no-comments` runs before review on every agent diff. pstack `no-prose` prunes the instruction files when the table has absorbed enough rules.

A PR that adds a check, beyond the talk, contains:

- [ ] The mistake class, with at least two real examples linked.
- [ ] The check, at the highest level that works, with a message that names the fix.
- [ ] Proof: the command and output showing it fails on a real past violation, and passes on main.
- [ ] A ratchet baseline if old occurrences remain, plus a cleanup plan or the cleanup itself.
- [ ] The new rule table row, and the deleted prose it replaces.
- [ ] The same command wired into `check`, so local runs and CI agree.

### (i) The review loop: review evidence, not diffs

*Sources. Talk: code review "has now really shrunk into looking at verification artifacts instead. So things like videos, screenshots, diagrams, formal verification" [9:49]; state machine charts are "much easier to review alongside the videos and screenshots" [12:52-13:16]; "most product code that we land no longer really requires deep human review" [16:19-16:53]. pstack `blast-radius`, `show-me-your-work`, `interrogate`, `arena` and `poteto-mode`. Beyond the talk: the PR template and the triggers for deep review.*

**Beyond the talk:** a PR template that makes the evidence the first thing a reviewer sees. `.github/pull_request_template.md`:

```markdown
## Goal
One sentence, in user-visible terms.

## Change
The smallest change that meets the goal. Link the rule table row if a rule changed.

## Evidence
- Verification run: `bin/verify ...` and a link to the artifacts
- Before and after screenshots, or a video for multi-step flows
- State chart or model-check result, if a state machine or protocol changed
- Blast radius, if risky: the safety fact, its proof level (1 to 5), the cheapest pre-merge test

## Risk
Computed by CI from the changed paths. See `.github/high-risk-paths.txt`.
```

For risky diffs, pstack `blast-radius` finds the one fact the change's safety depends on and proves it by running code. Its evidence ladder:

1. Said so.
2. Pointed at file:line.
3. Showed the bad case cannot happen.
4. Ran it: a script or test against the real code.
5. Reproduced it in the running app.

It looks where grep stops: library source, timing, wire formats, flags. It hands back what the change does, the safety fact with its proof level, risks with file:line, cleared items and the cheapest pre-merge test. For big changes it runs an `arena` across models. **Beyond the talk:** a reasonable policy is that a risky change merges only with its safety fact at level 4 or 5.

Second opinions come from a different vendor. pstack `poteto-mode`: "A second opinion is the same prompt on another vendor's model." Diverse review panels run one reviewer each on three vendors' models. Use pstack `interrogate` for an adversarial multi-model review of a contested design. pstack `poteto-mode` also says to judge bot review comments on their merits, and: "You own every subagent's work. Review the diff and write your own summary."

For long or unattended runs, pstack `show-me-your-work` keeps one append-only TSV decision log (timestamp, phase, decision, why, evidence pointer, result). It audits the log against the transcript, has another vendor's model review the trail, and ends its reply with an "Attention" section. Reviewers read that section first.

When a human still reads the diff, beyond the talk:

- The path is on the high-risk list: auth, payments, permissions, migrations, persistence formats, the guardrail files themselves.
- The evidence for the safety fact is below level 4.
- The PR introduces a new pattern. Agents will copy it [4:21], so the first instance deserves the most care.
- A reviewer model raised a point that nobody settled by running something.

### (j) Model and role split

*Sources. This section comes from pstack `poteto-mode` (and the `setup-pstack` catalog entry). The talk does not discuss model choice. Beyond the talk: the table layout and the notes after it.*

pstack `poteto-mode` runs subagents in the background with an explicit model per role. Code, prose and judgment go to the strongest model at high reasoning. Diverse review panels use one reviewer each on three different vendors' models. Verification runs on a cheaper "swarm workers" model. Fix rounds use fresh subagents by default, and every subagent kickoff starts with "Read <path>/worker.md before anything else." pstack `setup-pstack` configures per-role models and reasoning levels.

| Role | Job | Model, per pstack `poteto-mode` |
|---|---|---|
| Owner | Restates the goal and the smallest change, splits the work, owns every subagent's output, writes the summary | strongest, high reasoning |
| Planner and architect | Names the data shape, types, signatures and module layout before code (pstack `architect`) | strongest, high reasoning |
| Builder | Writes code and tests | strongest, high reasoning |
| Verifier | Runs `check`, drives the app through the verification skill, collects evidence | cheaper "swarm workers" model |
| Reviewer | Second opinion on the diff and the evidence | another vendor's model; three vendors for a diverse panel |

Two notes, beyond the talk:

- poteto says most of their token usage goes to verification [11:44-12:20]. That is where a cheaper verifier model saves the most, and where deterministic tools matter most. A cheap model running a tested CLI driver is reliable; a cheap model improvising browser scripts is not.
- The builder should never be its own reviewer. A different vendor's model has different blind spots.

### (k) CI gates

*Sources. Talk: the checks themselves (lint rules, type systems, compilers, tests [1:49-2:22], a dependency graph analyzer [6:25]) and the outcome, agents merging most of their own PRs [9:21]. pstack `correct`: the same command locally and in CI. Beyond the talk: the whole CI design, auto-merge criteria and revert monitoring.*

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
| Baselines only shrink | `scripts/ratchet-guard.sh` | yes | |
| Exceptions | `scripts/exceptions.sh` | yes | new exceptions also need a human approval |
| Verification smoke | `bin/verify smoke` | yes | uploads artifacts |
| Evidence | PR body check, below | yes, when product code changes | |
| Formal and property checks | TLC, Lean, property tests | yes, when covered code changes | keep them cheap to rerun |
| Performance budget | your benchmarks for the paths users feel | warn first, block once stable | the talk tracks startup, typing, opening and switching chats [14:27] |

#### Workflow

`.github/workflows/check.yml`:

```yaml
name: check
on:
  pull_request:
    types: [opened, edited, synchronize, reopened]
  push:
    branches: [main]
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
        run: bash scripts/ratchet-guard.sh "origin/$BASE_REF"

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
      - run: xvfb-run -a .cursor/skills/verify-app/bin/verify smoke
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: verify-${{ github.sha }}
          path: artifacts/verify/

  evidence:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - name: Require evidence when product code changes
        env:
          GH_TOKEN: ${{ github.token }}
          PR_URL: ${{ github.event.pull_request.html_url }}
          BODY: ${{ github.event.pull_request.body }}
        run: |
          if ! gh pr diff "$PR_URL" --name-only | grep -q '^src/'; then exit 0; fi
          section=$(printf '%s\n' "$BODY" | awk '/^## Evidence/ { on = 1; next } /^## / { on = 0 } on')
          if ! printf '%s\n' "$section" | grep -qE 'https?://|artifacts/'; then
            echo "PRs that change src/ need an Evidence section that links verification artifacts."
            exit 1
          fi
```

The PR body goes through an environment variable, never straight into the script, so its text cannot inject shell commands. The `edited` trigger reruns the evidence check when the body changes. `xvfb-run` gives Electron a display on Linux runners.

#### Who may change the guardrails

`.github/CODEOWNERS`:

```text
/eslint.config.js           @your-org/factory-owners
/eslint-rules/              @your-org/factory-owners
/.dependency-cruiser.cjs    @your-org/factory-owners
/.ratchet/                  @your-org/factory-owners
/scripts/                   @your-org/factory-owners
/.github/                   @your-org/factory-owners
/AGENTS.md                  @your-org/factory-owners
/.cursor/skills/            @your-org/factory-owners
```

Branch protection or a ruleset on main: require pull requests; require the `check`, `verify-smoke` and `evidence` checks; require code-owner review; block force-pushes; allow auto-merge. If you set required approvals to 0 while requiring code-owner review, only PRs that touch owned paths wait for a human. Confirm that behavior on a test PR before you rely on it.

#### Auto-merge criteria

All must hold, beyond the talk:

1. The author is an agent identity (a bot account or app), listed in a repository variable.
2. Every required check is green, including verification smoke and evidence.
3. No changed path matches the high-risk list, read from the base branch so a PR cannot edit its own classification.
4. No guardrail file changed. They are on the high-risk list and under CODEOWNERS.
5. No new lint exceptions.
6. The diff is under a size limit, such as 400 changed lines.
7. The kill switch is on and the revert monitor is green.

`.github/high-risk-paths.txt` holds one extended regex per line, with no blank lines (an empty pattern matches everything):

```text
^\.github/
^\.cursor/skills/
^\.ratchet/
^\.dependency-cruiser\.cjs$
^eslint\.config\.js$
^eslint-rules/
^scripts/
^AGENTS\.md$
^src/electron-main/auth/
^src/shared/billing/
^migrations/
(^|/)(package\.json|package-lock\.json|pnpm-lock\.yaml|yarn\.lock)$
```

`.github/workflows/agent-automerge.yml`:

```yaml
name: agent-automerge
on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]
permissions:
  contents: write
  pull-requests: write
jobs:
  automerge:
    if: >-
      vars.AGENT_AUTOMERGE == 'on' &&
      !github.event.pull_request.draft &&
      contains(fromJSON(vars.AGENT_LOGINS), github.event.pull_request.user.login)
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.base.sha }}
      - name: Classify risk from changed paths, using the list on the base branch
        id: risk
        env:
          GH_TOKEN: ${{ github.token }}
          PR_URL: ${{ github.event.pull_request.html_url }}
        run: |
          gh pr diff "$PR_URL" --name-only > changed.txt
          lines=$(gh pr view "$PR_URL" --json additions,deletions --jq '.additions + .deletions')
          if grep -qEf .github/high-risk-paths.txt changed.txt || [ "$lines" -gt 400 ]; then
            echo "level=high" >> "$GITHUB_OUTPUT"
          else
            echo "level=low" >> "$GITHUB_OUTPUT"
          fi
      - name: Queue the merge; GitHub completes it only when every required check passes
        if: steps.risk.outputs.level == 'low'
        env:
          GH_TOKEN: ${{ github.token }}
          PR_URL: ${{ github.event.pull_request.html_url }}
        run: gh pr merge --auto --squash "$PR_URL"
```

`AGENT_LOGINS` is a JSON array such as `["factory-bot"]`. The job never checks out or runs PR code. Two cautions. Keep it on `pull_request` for same-repo branches; do not move it to `pull_request_target` with a checkout of the PR head. And pushes made with the default `GITHUB_TOKEN` do not start new workflow runs, so if anything must run on the resulting push to main, use a GitHub App token for the merge. Turning this workflow on is a human decision (see the readiness checklist).

The "no new exceptions" criterion lives in the `check` job: `scripts/exceptions.sh` plus the diff scan from section (c).

#### Revert-rate monitoring and the kill switch

The talk reports the revert rate "steady at about half a percent" [14:10-14:27]. It is a result there, not a gate. **Beyond the talk:** make it a gate. Measure it continuously and stop auto-merge when it rises above your own baseline from section (a).

`scripts/revert-rate.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

since="${1:-7 days ago}"
ref="${2:-origin/main}"
max_rate="${3:-}"

merged=$(git log "$ref" --first-parent --since="$since" --format=%H | wc -l)
reverted=$(git log "$ref" --first-parent --since="$since" --format=%s | grep -c '^Revert ' || true)
rate=$(awk -v m="$merged" -v r="$reverted" 'BEGIN { printf "%.2f", (m ? 100 * r / m : 0) }')
echo "since='$since' merged=$merged reverted=$reverted rate=${rate}%"

if [[ -n "$max_rate" ]] && awk -v a="$rate" -v b="$max_rate" 'BEGIN { exit !(a > b) }'; then
  echo "Revert rate ${rate}% is above ${max_rate}%." >&2
  exit 1
fi
```

It counts commits whose subject starts with `Revert `, which is what GitHub's revert button produces. Adapt it if your team reverts differently. With few merges a single revert swings the rate, so alarm only above a minimum sample (for example 50 merges in the window) or use a 30-day window.

`.github/workflows/revert-monitor.yml`:

```yaml
name: revert-monitor
on:
  schedule:
    - cron: '17 * * * *'
  workflow_dispatch:
jobs:
  monitor:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Pause agent auto-merge if reverts spike
        env:
          GH_TOKEN: ${{ secrets.FACTORY_ADMIN_TOKEN }}
        run: |
          if ! bash scripts/revert-rate.sh "7 days ago" origin/main 1.0; then
            gh variable set AGENT_AUTOMERGE --body off
            gh issue create --title "Agent auto-merge paused: revert rate above 1%" \
              --body "Revert monitor run: $GITHUB_SERVER_URL/$GITHUB_REPOSITORY/actions/runs/$GITHUB_RUN_ID"
          fi
```

The 1.0% threshold is a placeholder; set it from your baseline. Writing repository variables needs a token with that permission, such as a GitHub App token. The default `GITHUB_TOKEN` may not have it. Turning automation off is automatic. Turning it back on is a human decision.

### (l) A worked loop, from ticket to merge

*Sources. Talk: the pieces (checks that name fixes [8:52], verification artifacts [9:49], the feature map and driver [10:13-10:34], agents merging most of their own PRs [9:21]). pstack: the skills named at each step. Beyond the talk: the sequence and the example.*

The ticket: "Pinned chats are lost after restart." Acceptance: pin a chat, quit, relaunch, and the chat is still under Pinned.

| Step | Role | Skill or tool | Output |
|---|---|---|---|
| 1. Pick | owner | queue rules | a claimed ticket with a user-visible acceptance check |
| 2. Sharpen | owner | pstack `sharpen` | goal, smallest change, acceptance check |
| 3. Reproduce | verifier | verification skill | a failing journey with a screenshot |
| 4. Name the data shape | planner | pstack `architect` | types and the owner of the state |
| 5. Build | builder | `npm run check` | green checks, a behavior test |
| 6. Verify | verifier | verification skill | passing journey, evidence in artifacts |
| 7. Clean the diff | builder | pstack `no-comments` | no justification comments |
| 8. Blast radius | reviewer | pstack `blast-radius` | safety fact at level 4 or 5 |
| 9. Second opinion | reviewer on another vendor | same prompt | settled or recorded objections |
| 10. Open the PR | owner | PR template | one verifiable unit with evidence |
| 11. Gates and merge | CI | section (k) | auto-merge or human review of evidence |
| 12. Learn | owner | pstack `correct`, `reflect` | new checks for any correction |

In detail:

1. **Pick.** The agent takes tickets labeled `agent-ready` that have a user-visible acceptance check and an entry in the feature map, here `features/chat-list.md`. It assigns itself so no other agent takes the same ticket.
2. **Sharpen.** Restate the goal and the smallest change first, as pstack `poteto-mode` requires. pstack `sharpen` rewrites a task to make it deeper, not bigger.
3. **Reproduce before fixing.** `bin/verify launch`, `bin/verify chat-list pin "Chat 3"`, `bin/verify restart`, then `bin/verify chat-list assert-pinned "Chat 3"` fails. Save the output and a screenshot. This proves the bug is real and that the journey can see it. pstack `principle-prove-it-works`: "Verify every output by checking the real thing directly."
4. **Name the data shape.** pstack `poteto-mode` says to name the data shape before writing code, and to use `architect` when the work crosses a function boundary. Suppose pins live only in renderer memory. The smallest change persists them through the existing settings store in the main process and reads them through the IPC client, with a `PinnedChats` type in `src/shared`.
5. **Build.** Types first, then code. Run `npm run check` until it passes. When a lint rule fires, its message names the fix, so the agent fixes the cause instead of patching around it [8:52]. Add the behavior test from section (d).
6. **Verify like a user.** Rerun step 3 from an empty data dir: launch, doctor, pin, restart, assert, shot, cleanup. The before and after screenshots and the command log stay in `artifacts/verify/<run-id>/`.
7. **Clean the diff.** Run pstack `no-comments`. Any comment explaining a workaround means the workaround should not exist.
8. **Blast radius.** The change touches persisted data, so name the safety fact: "settings files written by older versions, without a pins field, still load." Prove it at level 4 or 5: launch the new build against a copy of an old data dir through the driver.
9. **Second opinion.** Send the same review prompt, the diff and the evidence to another vendor's model. Settle each point it raises by running something, or record why not.
10. **Open the PR.** One verifiable unit. Goal, Change, Evidence and Risk sections filled in.
11. **Gates and merge.** CI runs `check`, the baseline guard, verification smoke and the evidence check. The auto-merge job classifies risk from the base branch's list. This PR touches persistence, which is on the high-risk list, so a human reviews the evidence and the blast-radius report. A low-risk PR would merge on its own.
12. **Learn.** If a human corrected anything along the way, the correction goes into the ledger and through section (h). After a long session, pstack `reflect` mines the transcript.

### (m) The outer loop, once the foundations hold

*Sources. Talk: once the foundations are in place, "many things become possible" and "you can really easily build your own factory on top of these foundations" [15:46]; poteto recommends Grok Bot for building that outer loop, citing its "connectors, routines that can kick off" cloud agents and projects that orchestrate "hundreds or even thousands of agents" [15:46-16:19]; "whenever we cut a new release now", an agent project fuzzes "the entire application, the entire build", finds bugs "by running the app and using it like a real user", opens a fix PR for each bug and auto-merges it [16:19]; this works "because our codebase is good enough that pull requests tend to just be good by default" [16:19]. pstack: `maintain-verification-skill`, `swarm`, `show-me-your-work`; `poteto-mode` lists "Autonomous run", "Autopilot-full" and "Autopilot-stack" playbooks (names only in the digest). Beyond the talk: the job designs, the controls and the gate.*

The talk uses its own product for orchestration. The designs below are tool-agnostic. `scripts/agent-run.sh` stands for whatever runs your agents: a headless agent CLI, a cloud agent API or a platform's scheduled routines.

#### Jobs worth automating

| Job | Trigger | What it does | Source |
|---|---|---|---|
| Release fuzzing | release published | drives the release build like a user, finds bugs, opens a fix PR per bug and auto-merges it | talk [16:19]; issue filing and the risk split are beyond the talk |
| Feature-map upkeep | nightly or weekly | runs `maintain-verification-skill`; one PR of proven fixes, or a blocked report | pstack skill; the schedule is beyond the talk |
| Correction mining | weekly | runs `correct` over the week's review comments and reverts; proposes checks | pstack, beyond |
| Ratchet burn-down | daily | fixes a few baselined violations per run, one PR per file and rule | talk [15:18], beyond |
| Model sync | when covered code changes | runs `maintain-formal-verification-skill` | pstack |

#### Release fuzzing, step by step

Beyond the talk, except where cited:

1. **Trigger** on a published release, using the release build rather than main.
2. **Launch** from an empty data dir with the verification driver.
3. **Fan out** one worker per feature file with pstack `swarm`. pstack `principle-build-the-lever`: when fanning out, write the recipe, the verification contract and the fences as one skill delegates read and cannot edit. Each worker explores its feature's sub-features and random sequences of driver steps, checking invariants after every step: no crash, no uncaught errors, no stuck loading state, plus the assertions in the feature file. This is the "using it like a real user" part [16:19].
4. **Confirm each finding.** Shrink the steps, then rerun the repro on three fresh launches. Drop it as flaky unless it fails at least twice. Fingerprint it (feature, first failing step, normalized error) and skip it if an open issue has the same fingerprint.
5. **File** an issue with the driver commands as the repro, plus the evidence.
6. **Fix.** A fix agent starts from the failing repro, as a test or a driver journey that fails before the fix. It fixes the bug and runs the same gates as any PR. As in the talk, there is one fix PR per bug [16:19].
7. **Merge.** In the talk, the fix PRs auto-merge [16:19]. This guide adds a risk split: low-risk fixes auto-merge, and high-risk ones wait for a human to review the evidence.
8. **Report** each run: findings, PRs, dropped flakes, product gaps that need a human decision, cost. pstack `show-me-your-work` keeps the decision log.

`.github/workflows/release-fuzz.yml`, as a skeleton:

```yaml
name: release-fuzz
on:
  release:
    types: [published]
jobs:
  fuzz:
    if: vars.FACTORY_FUZZ == 'on'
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
        run: >
          xvfb-run -a scripts/agent-run.sh
          --skill fuzz-release
          --features .cursor/skills/verify-app/features
          --max-prs 10
          --budget-usd 50
          --out "artifacts/fuzz/$TAG"
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: fuzz-${{ github.event.release.tag_name }}
          path: artifacts/fuzz/
```

#### Controls

- **Shadow mode first.** Run it on at least two releases filing issues only. Then open PRs without auto-merge. Then allow auto-merge for low-risk fixes. Each step is a human decision.
- **Caps.** PRs per run, money per run, wall-clock time per run.
- **Kill switch.** A repository variable checked at the start of every job, plus the revert monitor from section (k).
- **Same gates.** Factory PRs get no shortcuts. They go through `check`, verification smoke, evidence and risk classification like any agent PR.
- **Product gaps go to people.** pstack `maintain-verification-skill` reports product gaps instead of papering over them. The factory should do the same.

#### The gate before you turn it on

The talk's rule: "if your inner coding loop produces slop, then automating that loop just produces more slop" [15:18]. Turn the outer loop on only when the inner loop has earned it, which means the auto-merge and outer-loop checklists below are complete and a human has approved it.

### (n) What humans still own

From the talk:

- The constraints themselves. They are "the concrete foundations that the new code that your agents write grow around" [4:01], which is why the talk says the job is "becoming like gardening" [4:01-4:21].
- Corrections. Every correction becomes a check or a design change [8:52-9:21].
- Judgment, which is what the remaining prose is for [2:46].
- Reviewing verification artifacts [9:49] and state charts [12:52-13:16].
- Deep review where it is still needed. The talk says "most product code" no longer needs it [16:19-16:53], not all of it.

From pstack and beyond the talk:

- Deciding that a correction was right before it becomes a check. An agent can draft the check.
- Irreversible actions. pstack `poteto-mode`: "Always pause for irreversible writes: force-push to shared branches, deploys, data deletion, customer messages." This guide adds turning on auto-merge, scheduled agents and release-triggered agents, and changing branch protection.
- High-risk change classes: auth, payments, permissions, migrations, persistence formats, privacy, security.
- The guardrails: lint config, baselines, CI, CODEOWNERS, the high-risk list, the verification harness.
- Exceptions to rules, with their expiry dates.
- Product gaps that verification finds, and acceptance criteria for new work.
- Budgets, the kill switch and the decision to turn automation back on.
- Choosing formal verification targets and accepting each model's stated scope.

## Phased rollout

*Sources. Talk: the order (codebase first, then verification, then automation [14:55-15:46]) and the pace (six months for poteto, "much less time" for you [1:20-1:49]). Beyond the talk: the phases, tasks and thresholds. The thresholds are starting points; set your own from the baseline.*

### Day 1: measure, and land the first real check

Tasks:

1. Record the baseline from section (a): revert rate over 30 and 90 days, merged PRs per week, median human review comments per merged PR, and the top five correction classes with counts.
2. Create one `check` command and make CI call exactly that command.
3. Encode the top correction class at the highest level that works, with a message that names the fix. Ratchet existing occurrences.
4. Prove the check on a real past violation (section h).
5. Cut the agent instruction file: delete restatements and add the rule table.
6. Propose CODEOWNERS for the guardrail files. A human merges it.

Exit criteria:

- `docs/factory/baseline.md` exists, dated, with the four numbers.
- CI runs the same `check` command as local runs, and it passes on main.
- One new check is merged, and its PR shows the check failing on a real past commit (SHA cited) and passing on main.
- The instruction file is shorter than it was this morning, and every remaining rule row names an enforcer or says "judgment".

### Week 1: structure, the top classes, and a verification skill

Tasks:

1. Enforce the most important boundary with a dependency-graph check (section b). Baseline known violations.
2. Encode the next two to four correction classes, one PR each.
3. Add the comment rule with a ratchet, and run pstack `no-comments` on every agent diff.
4. Delete dead code and finish or revert half-done migrations.
5. Build the runtime verification skill with pstack `create-verification-skill`: Launch, Doctor, Drive, Evidence, Cleanup, Helpers, a feature map for the top three to five features, and a CLI driver with its own tests.
6. Add the PR template and the evidence check.

Exit criteria:

- The top three correction classes have checks, each proven on a real past violation.
- The dependency check fails on a deliberate cross-boundary import on a scratch branch, and passes on main.
- A fresh agent session runs the verification skill end to end from a clean checkout. Artifacts exist after cleanup, no process from the run is still alive, and doctor fails against a stale build.
- The driver's tests run in CI.
- Every rule table row names an enforcer or is marked "judgment".

### Month 1: the correction habit, evidence-based review, auto-merge in shadow

Tasks:

1. Turn each new correction into a check within one working day. Run a weekly `correct` sweep over review comments and reverts.
2. Review evidence first. Use pstack `blast-radius` for risky diffs and another vendor's model for second opinions.
3. Run verification smoke in CI. Schedule `maintain-verification-skill` weekly.
4. Pick the first formal verification or property-based target with pstack `create-formal-verification-skill`.
5. Install the revert monitor and the kill switch.
6. Run auto-merge in shadow mode for at least two weeks: log which agent PRs would have auto-merged, and compare with what humans did.

Exit criteria:

- Zero repeat corrections on enforced rules for two consecutive weeks.
- Median human review comments per agent PR down at least 50% from the baseline.
- At least 90% of PRs that change product code carry evidence.
- Revert rate over the last four weeks at or below the baseline.
- The formal or property target fails on a broken variant, passes on main and runs in CI.
- In shadow mode, none of the PRs that would have auto-merged was later reverted or needed a code change from human review.

### Month 2 and later: the factory

Tasks, each switched on only with explicit human approval:

1. Turn on auto-merge for the low-risk class.
2. Schedule feature-map upkeep, correction mining and ratchet burn-down jobs.
3. Turn on release fuzzing in shadow mode, then with PRs, then with auto-merge for low-risk fixes.
4. Widen the low-risk class only when the data supports it.

Exit criteria, checked monthly:

- The revert rate of auto-merged PRs is at or below that of human-reviewed PRs over 30 days.
- The overall revert rate stays at or below the baseline.
- Three consecutive releases were fuzzed, each with a run report. Factory fix PRs revert no more often than other PRs.
- A kill-switch drill passed: switch off, confirm nothing auto-merges, switch back on by a human.
- Verification's share of tokens and the cost per merged PR are tracked.

## Readiness checklists

**Beyond the talk:** these checklists and their thresholds (four weeks, two weeks, two releases) are this guide's. Set your own numbers from the baseline.

### Before you turn on agent auto-merge

- [ ] The baseline was recorded at least four weeks ago, and the current revert rate is at or below it.
- [ ] `check` is identical locally and in CI, and it is a required check.
- [ ] Every rule table row names an enforcer or is marked "judgment".
- [ ] No repeat corrections on enforced rules in the last two weeks.
- [ ] Ratchets are in place: no file and rule pair can grow, and the baseline guard runs in CI.
- [ ] Guardrail files are under CODEOWNERS, code-owner review is required, and force-pushes are blocked.
- [ ] Lint exceptions need a reason, an expiry and a human approval; expired ones fail CI.
- [ ] The verification skill ran end to end this week, smoke runs in CI, and artifacts are uploaded.
- [ ] The evidence check is required for PRs that change product code.
- [ ] The high-risk path list exists and is read from the base branch.
- [ ] The revert monitor runs, the kill switch was tested, and re-enabling needs a human.
- [ ] Shadow mode ran at least two weeks with acceptable results.
- [ ] A human explicitly approved turning it on, and the scope.

### Before you turn on the outer loop

- [ ] Auto-merge has run at least four weeks with the revert rate at or below the baseline.
- [ ] `maintain-verification-skill` (or your equivalent) runs on a schedule and its last run was clean or changed with proven fixes.
- [ ] The driver launches a release build from an empty data dir in CI, with no human help.
- [ ] Findings are confirmed on fresh launches and deduplicated before anything is filed.
- [ ] Every fix PR starts from a failing repro or test.
- [ ] Caps on PRs, money and time per run are set, and the kill switch is checked at the start of every job.
- [ ] Shadow runs on at least two releases were reviewed by a human.
- [ ] Someone owns the factory's output and reads its run reports.
- [ ] A human explicitly approved turning it on.

## Anti-patterns

| Anti-pattern | Symptom | Fix |
|---|---|---|
| Correcting with prose | AGENTS.md keeps growing and the same mistakes repeat | Turn the correction into a deterministic check and delete the line [3:10]; pstack `correct`, `no-prose` |
| Justification comments | Comments explain why a workaround is fine, and the workaround spreads [7:49-8:09] | Ban almost all comments [8:09] (the directive allowlist is beyond the talk); run pstack `no-comments`; make lint messages point at the root cause [8:52] |
| Nuanced primitives in product code | An API that needs nuance keeps being misused, as useEffect was [5:14-5:42], and review keeps catching it | Wrap it in one framework directory and ban it everywhere else, so review never needs to catch it again [5:42-6:00] |
| "Not allowed" messages | The agent suppresses the rule or contorts the code to dodge it | Make the message name the root-cause fix [8:52] |
| Banning without cleaning up | Old instances remain and keep being copied [4:21] | Ratchet, then burn down the old patterns [15:18] |
| Weakening checks to get green | New disables, raised baselines, edited lint config in agent PRs | CODEOWNERS, the baseline guard, exception expiry and approval (beyond the talk; pstack `correct` exceptions) |
| Over-rotation | A one-off correction becomes a rule agents apply everywhere [6:53-7:19] | Beyond the talk: encode it as a scoped check with explicit file globs, or delete it |
| Mock-heavy tests | Tests pass while the app is broken | Behavior tests, mocks only at production boundaries, runtime verification |
| An unexecuted verification skill | The skill exists, nobody ran it, and its first real use fails | Prove it end to end; "A generated skill that was never executed is a draft, not a deliverable" (pstack) |
| A stale feature map | Drives fail on renamed UI, and agents go back to guessing | Run `maintain-verification-skill` on a schedule |
| Weakened journeys | Verification steps get removed to make a run pass | "Never weaken the journey to make it pass" (pstack); CODEOWNERS on the skill |
| A formal model that drifted | The model passes and the code breaks | Coverage record, sync commits, replay bug paths against the real code (pstack) |
| Self-review | The reviewer agrees with the builder | Review with another vendor's model (pstack `poteto-mode`) |
| Automating too early | More slop, and more and more tokens thrown at it [15:18] | Foundations first [14:55-15:18]; use the readiness checklists |
| Factory floods | Duplicate or flaky fix PRs | Confirm on fresh launches, fingerprint, cap, run in shadow first (beyond the talk) |
| Volume as the goal | PR counts are celebrated while reverts creep up | Track the revert rate and performance next to throughput, as the talk reports them [14:10-14:27] |

## Mapping: talk ideas, pstack mechanisms, and the gaps

| Talk idea | pstack mechanism | Where one goes beyond the other |
|---|---|---|
| Trust through investing in the agent's environment [1:20] | `poteto-mode`: principles, autonomy rules ("Just do it" for reversible work, pause for irreversible writes) | pstack adds explicit autonomy limits; the talk states the goal |
| Inverse pyramid: codebase, static checks and tests, verification, a little prose [1:49-2:46] | `correct`'s fix order: architecture, types, lint or CI, tests, docs last | The talk makes verification its own layer; pstack covers it in separate skills |
| Corrections become deterministic checks, not prose [3:10] [8:52-9:21] | `correct`, `reflect`, `principle-encode-lessons-in-structure` | pstack adds the two-occurrence threshold, proof on a real past mistake, same command locally and in CI, the rule table, and structural fixes for repeat corrections |
| Agents copy the established pattern; keep the garden pristine [4:21] [4:47] | `correct`: contributors copy the nearest example; delete old ways and dead code | pstack turns the metaphor into a contributor model |
| Nuance often leads to slop [5:14]; useEffect banned in product code, allowed only inside the framework [5:42-6:00] | `correct`: one supported way, hide internals | The talk gives one concrete case; pstack and this guide generalize it |
| Directory structure as context, imports banned by a dependency graph analyzer [6:00-6:25] | `correct` (hide internals); a principle named "Boundary Discipline" (name only) | Neither names a specific tool; this guide adds dependency-cruiser, import-linter and depguard |
| Ban 99% of comments [8:09] | `no-comments` | The talk describes a repo-wide policy; `no-comments` is a per-diff reviewer that converts constraint comments into encodings |
| Lint errors that point at the root cause [8:52] | `correct`: the error names the replacement | pstack adds ratchets and the exception policy; the talk's [15:18] advice is the ratchet in plain words |
| A little prose, for judgment [2:46]; agents over-rotate on small corrections [6:53-7:19] | `no-prose` | pstack adds the three-way classification and a blinded ablation eval |
| Nothing left to review; agents merge most of their own PRs [9:21] | no single skill; Shipping and Babysit playbooks in `poteto-mode` (names only) | The talk goes beyond the digest; auto-merge policy is not a skill there |
| Review shrinks to verification artifacts [9:49] | `create-verification-skill` (Evidence), `show-me-your-work`, `statechart` | pstack adds evidence rules and decision logs |
| Runtime verification with feature maps and custom CLIs [10:13-10:34] | `create-verification-skill`, `maintain-verification-skill` | pstack adds the six sections, the feature-file template, the live pass and drift triage |
| TLA+ and Lean [10:34-11:21] | `create-formal-verification-skill`, `maintain-formal-verification-skill`, `statechart` | pstack adds the target rule, failing on a broken variant, coverage records and bug-path replay |
| Property-based UI testing with Bombadil [11:21-11:44] | `create-formal-verification-skill` falls back to property-based tests on real code | The talk names Bombadil; the digest does not |
| Most tokens go to verification [11:44-12:20] | `poteto-mode`: verification on the cheaper "swarm workers" model | pstack adds per-role model choice; the talk gives no model guidance |
| State charts reviewed next to videos and screenshots [12:52-13:16] | `statechart` | pstack adds Mermaid in the operator's words and TLA+ rules as INVARIANTs |
| Not in the talk | `blast-radius` evidence ladder; cross-vendor review (`poteto-mode`, `interrogate`, `arena`) | pstack goes beyond the talk |
| Foundations before factories [14:55-15:46] | `correct` and the verification skills as prerequisites; Autonomous run, Autopilot-full and Autopilot-stack playbooks (names only) | The talk states the ordering; the digest has no explicit gate for turning automation on |
| Release-triggered fuzzing with auto-merged fix PRs [16:19] | `maintain-verification-skill`, `swarm` | The talk goes beyond the digest; no digested skill does release fuzzing or auto-merge |

## Metrics to track

| Metric | Definition | Talk reference | Note |
|---|---|---|---|
| Revert rate | reverted merged PRs divided by merged PRs, over 7, 30 and 90 days | about 0.5%, steady [14:10-14:27] | Alarm on change from your own baseline, above a minimum sample |
| Throughput | merged PRs per week, split by human, agent and factory | 3,000 in a month [0:36]; 11,000 in a month [13:16] | An outcome, not a goal |
| Release cadence | stable releases per week | about once a day [13:44] | |
| Contributors | people with at least one merged PR per month | about 227 in October [13:44-14:10] | |
| User-facing performance | startup, input latency, the key interactions | improved on multiple dimensions [14:27] | Gate regressions in CI once the numbers are stable |
| Verification share of tokens | tokens spent in verification roles divided by all tokens | "most of my token usage" [11:44-12:20] | Track it; the talk gives no target |
| Human review comments per PR | median and p90, agent PRs and human PRs separately | not in the talk | Should fall as checks absorb corrections |
| Repeat corrections | corrections in a class that already has an enforcer | not in the talk | Target zero; each one is a bug in the enforcer |
| Correction-to-check time | days from a correction to a merged check | not in the talk | |
| Prose ratio | rule table rows with an enforcer divided by all rows; instruction file lines | not in the talk | Rows with an enforcer should rise, lines should fall |
| Ratchet totals | baselined violations per rule | cleaning up old patterns [15:18] | Should only go down |
| Escape hatches | disables, `@ts-expect-error`, `any`, `noqa`, `nolint` | not in the talk | |
| Evidence coverage | share of product-code PRs with artifacts | review by artifacts [9:49] | |
| Auto-merge share and its revert rate | auto-merged PRs divided by merged PRs, and their revert rate | agents merge most of their own PRs [9:21] | Compare with human-reviewed PRs |
| Verification health | smoke pass rate, flake rate, doctor failures | not in the talk | |
| Factory yield | bugs found per release, fix PRs merged, their revert rate, cost per merged fix | release fuzzing [16:19] | |
