# Changelog

## 0.43.0 — 2026-12-27

**An app that does not start gets a second try.** Before an agent's work is
tried, its app is started from a copy. When something was in the way for a
moment, such as a port that another program had, nothing was checked. Nothing to
set up.

- **It waits a minute and starts the app once more**, from a new copy. Both tries
  share the same 10 minutes.
- **It says why the app did not start.** The end of what the command printed is
  kept now, because that is where the reason is. It used to be the start.

## 0.42.0 — 2026-12-26

**An agent knows when its time is up.** The worker stops a run after 30 minutes,
and nothing it did is pushed then. The agent was never told, so a fix that was
ready early could be lost to tests that ran on and on. Nothing to set up.

- **It plans for the limit.** It makes the change first, runs the tests that
  cover it, and leaves tests alone that already failed now and then. It hands
  over with 5 minutes left. What it could not check by then is in the pull
  request, which stays a draft.
- **The next run is told why the last one ended**, so that it does not end the
  same way.
- **A mistake in `KANON_TASK_TIMEOUT_MINUTES` no longer stops every run as it
  starts.** The usual limit counts when the value is empty or not a number.

## 0.41.0 — 2026-12-26

**Trying an agent's work no longer presses the wrong thing.** A check could ask
for another page and for a button in one go. The button was then looked for on
the new page, and whatever stood in its place there was pressed. Nothing to set
up.

- **A press meant for a page that is no longer open is refused.** The same goes
  for typing. The record says that nothing was done, and the check goes on with
  the page that is open.
- **The README says that the plugin is public.** It used to ask for access to a
  private repository, which nobody needs.

## 0.40.0 — 2026-12-26

**An agent no longer ticks off its own work.** Its pull request still lists what
the ticket asked for, but without ticks: the one who built it is not the one who
says that it works. Nothing to set up.

- **An agent on Kanon's machines can have its work tried before it is pushed.**
  The app is started from the finished code, with GitHub closed off, and each
  thing the ticket asked for is tried on it, on a page or with a request. This is
  not turned on yet. Until it is, a run goes as it did before.
- **What could not be tried says so.** It is listed as "Not checked", with the
  reason, and it never holds back the work.

## 0.39.0 — 2026-12-25

**Kanon says when the Claude account is empty, and takes one sentence for
several answers.** Nothing to set up, and it works with the server as it is.

- **A run that reads a ticket says when the account is out of credit.** It used
  to say only that Claude Code gave no answer, so the same run was tried again on
  the same account. Kanon can now ask for funds on the ticket and wait.
- **A question somebody left open stays open.** When a reply answers one question
  and leaves the other to a colleague, or says nothing about it, the run hands
  that one back. It no longer fills it in from the code or a document.
- **A run on an open pull request also does what people wrote.** Fixing a failed
  check, it reads the message that came with it and does what that asks, within
  the same change.

## 0.38.0 — 2026-12-25

**A fact sheet says what it is.** The page Kanon makes before anyone scans a
feature no longer opens with "X is part of the Y domain."

- **It opens with the feature's description**, or says that nothing has been
  written yet and how many files the facts were collected from.
- **What you can do there comes first**, where the map lists it. The collected
  facts follow.
- **A table used all over the product appears only on the pages whose name it
  carries**, and not on every page that reads it.
- **A key or password pasted into the code is listed without its value.** The
  page shows that there is an `API_KEY` and where; `[hidden]` stands in for
  what it is, here and on the server.

## 0.37.0 — 2026-12-25

**Kanon reads a ticket before an agent starts on it.** Where an admin has turned
that on, a ticket handed to Kanon in Linear is first read here, next to the code.
Kanon then shows a short scope on the ticket: what changes, what stays as it is
and how to check it. A clear ticket starts at once. An unclear one gets a
question with choices, and the answer starts the work, whether it is one of the
choices or in somebody's own words. Update the server first.

- **It only reads.** The run can read and search files in the repository. It has
  no shell, no network and no branch, and it ignores the repository's own Claude
  settings. The scope it writes is all that leaves the machine.
- **It is short.** Up to 8 minutes and at most $2 at API prices, on the same
  Claude account as the agent. `KANON_SCOPE_MODEL` chooses the model.
- **The agent builds what was settled.** The scope and every decision are in its
  brief, and its pull request opens with "Scope and assumptions".

## 0.36.0 — 2026-12-24

**Specialists read an agent's work before it is pushed.** Security, Clean code,
Tests, Data and Interface each look for one kind of problem. All five read the
work of new sessions. An admin can turn off each one in the app, under Settings,
Agents. A pull request that is already open is left alone. Update the server first.

- **They run here**, on the same machine and the same Claude account as the
  agent, and only when a change calls for them: Interface does not read a
  migration. They can read files in the repository and nothing else. They have
  no shell and no network, and ignore the repository's own Claude settings.
- **The agent answers.** It fixes what they find or says why not, once, and the
  same specialists check that. What stays open goes to a person, who can have it
  fixed or leave it as it is.
- **The pull request opens as a draft**, with who caught what in its
  description. Kanon marks it ready once the reviews are settled and the checks
  pass. Where GitHub has no drafts, it opens as an ordinary one.
- **It takes longer.** Up to 20 minutes on top of the run. New GitHub Actions
  setups allow 90 minutes for a job instead of 60; in an existing one, change
  `timeout-minutes` in `.github/workflows/kanon-worker.yml`.
- `KANON_REVIEW_MODEL` chooses the model they use.

## 0.35.1 — 2026-12-24

**Finished work is committed again in repositories that ignore `.kanon/`.** The
worker did the change and then failed to keep it, with "could not land the
change". It now commits the work and opens the pull request.

## 0.35.0 — 2026-12-23

**Agents follow your guidelines and stay out of the files you protect.** Both
are set in the app, under Settings, Agents. Update the server first.

- **Guidelines.** A run is told how your team works: tests first, security,
  design, when to stop and ask. Kanon brings a sensible set, and you can replace
  it or add to it for one repository or one kind of work.
- **Protected files.** The worker does not push work that changes one, whether
  the agent left it uncommitted or committed it itself. The agent stops and the
  app says which file it was. Until you choose others, these are
  `.github/workflows/` and `.kanon/`.

## 0.34.0 — 2026-12-23

**A worker stays with its pull request until it is merged.** When the checks
fail, a reviewer asks for changes, or the branch falls into conflict, Kanon
starts another run on the same branch, and the worker pushes the fix. Update the
server first: an older one never sends these runs.

- **Follow-up runs.** `/kanon:work` takes `--followup` with one of four reasons:
  the checks failed, a review asked for changes, the branch conflicts with the
  base, or somebody wrote to the agent. It works on the open pull request and
  never opens a second one.
- **`kanon_get_brief`.** A run asks Kanon what it is about: the ticket, the
  rules it touches, the failed checks with the end of their logs, the review.
  None of that text goes on the command line.
- **The discussion counts too.** When the work was delegated in Linear, the brief
  carries the issue's comments and the team's own guidance for agents.
- **An agent can ask.** When it needs an answer it stops and leaves the question
  in the app, instead of guessing.
- **Nobody's commits are lost.** The worker picks up what people push to its
  branch, never forces a push, and stops when both sides have moved.
- **Fixed: a change could not be run in GitHub Actions.** The job stayed on the
  default branch and had no git identity, so nothing could be committed or
  pushed.
- **Fixed: a run that mentioned another pull request** reported that one as its
  own and never pushed its work.
- **Fixed: the next slice could start without the one just merged**, because the
  worker had fetched moments earlier.
- **Fixed: `.kanon/` files no longer end up in a pull request** in repositories
  that do not ignore that folder.

## 0.33.1 — 2026-12-23

**`/kanon:work` reads what kind of work a change is instead of guessing it from
the title.** A change now says whether it is a bug, an improvement, a feature, a
reconciliation or a chore, and carries the ticket's full text.

- **Routing follows `kind`.** A ticket a person wrote, with no "Fix:" or "Add:"
  in front, used to be planned as a feature every time. The title is only
  consulted against a server that does not send a kind yet.
- **The ticket's text arrives in `body`.** Before this a worker had the title
  and the affected rules and nothing else.
- **Two more kinds.** `reconcile` (code and a documented rule disagree) and
  `chore` (no product behavior changes) both take the short path, with no plan.

## 0.33.0 — 2026-08-30

**Kanon tasks can run in your own GitHub Actions, so a queued change produces a
pull request with nobody's laptop on.** Your Claude subscription still pays for
the work; what changes is only where it happens.

`/kanon:setup-worker` mints the tokens, writes the workflow, and opens a pull
request for it. It deliberately stops there rather than declaring success,
because of the one thing about this that surprises everyone:
`repository_dispatch` only starts workflows that already exist on your DEFAULT
branch. Until that PR is merged, Kanon's dispatches are accepted by GitHub and
quietly do nothing. The skill says so plainly, and Kanon's own UI keeps the
buttons shut until a job has actually run once.

- **`/kanon:setup-worker`** — the whole setup: three secrets, three repository
  variables, one workflow, one merge.
- **The workflow refuses the default `GITHUB_TOKEN`.** A branch pushed with it
  triggers no workflows, so the pull request would get no checks, no coverage
  would reach Kanon, and nothing would move to Verified — while looking
  entirely successful. It asks for a fine-grained token scoped to the one repo
  with Contents and Pull requests write, and nothing more.
- **A sweep arrives as one dispatch, not one job per feature**, and is drained
  in Kanon's order so the fact-sheet pass still finishes before the scans that
  read what it wrote.
- **`/kanon:worker` now offers GitHub Actions as a third option** alongside the
  managed service and this session.
- `make plugin-validate` now lints skill frontmatter too — pointed at a
  directory with no manifest the validator checks components, which is the only
  thing that catches a malformed SKILL.md before it ships.

## 0.32.0 — 2026-08-30

**A task can now be handed to a runner instead of only being found by one.**
The daemon polls forever and takes whatever is next, which is the right shape
for a laptop and the wrong shape for anything the server starts. A CI job or a
cloud session is launched WITH a task id and has to take that work
specifically — otherwise a dispatch for task A runs task B while A waits for a
dispatch that already happened.

Nothing about executing a task changed. Claim, lease, heartbeat, activity
idempotency and cancellation are the same code; what is new is only which row
gets claimed and that the process can end afterwards.

- **`run-task --task <id>`** — claim one named task, execute it, exit. The exit
  code is the point: `0` finished, `1` failed or was never reported to the
  server, `2` nothing was claimed. `2` is deliberately not `1`, because a
  re-fired dispatch losing the claim race is a duplicate, not a failure, and
  marking it red would teach people to ignore red.
- **`run-task --batch <id>`** — drain one sweep in the server's order. A sweep
  enqueues a fact-sheet head plus one scan per feature, and the scans must wait
  for the head. Dispatching each member separately would both break that
  ordering and open one CI job per feature, so a sweep is handed over once and
  drained here. A failed member no longer costs the rest of the sweep.
- **`--worker-id`** — a stable identity for an ephemeral runner. Without it
  every CI job mints a fresh worker id and the workspace's runner list fills
  with single-use ghosts.
- **`--no-worktree`** — run in the checkout instead of a git worktree. A CI
  checkout is already disposable and already on the right ref, and the worktree
  helper is actively hostile there: it resolves a ref `actions/checkout` does
  not create, then adds a worktree from a base a shallow clone never fetched.

## 0.31.0 — 2026-08-19

**The daemon lands the change now, so a worker run can no longer do the whole
job and then fail to keep it.** A session implemented a full slice — tests
green, PR body written — and was refused `git add`, `git commit` and `git
stash` seven times. The work survived only because the worktree is kept on
failure.

The cause is not a missing grant. Claude Code evaluates permission rules
`deny → ask → allow`, first match wins, and specificity does not enter into it.
Anyone with `Bash(git add:*)` or `Bash(git commit:*)` in their `ask` rules — an
ordinary, sensible thing to have — outranks the worker's `Bash` grant, and a
headless `-p` session has nobody to answer the prompt, so the call is denied
outright. Every escape hatch is closed by design: an explicit ask rule is not
auto-approved in ANY permission mode, `bypassPermissions` included, and a
PreToolUse hook returning `"allow"` does not bypass it either. **Nothing the
daemon can pass on the command line fixes this.**

What the daemon can do is not ask.

- **`/kanon:work` hands off instead of committing** when `KANON_TASK_BRANCH` is
  set. It writes `.kanon/handoff.json` — `commitMessage`, `prTitle`, `prBody`,
  `draft` — and stops. Interactive runs are unchanged: a human can approve a
  prompt, so they still commit, push and open the PR themselves.
- **The daemon commits, pushes and opens the PR** as a plain child process,
  with no permission layer anywhere near it — the same way it already runs git
  for worktree and fetch plumbing. `git add -A`, because the worktree is the
  session's alone and a curated pathspec silently drops a file the session
  created and forgot to name.
- **`draft` stays true unless the session explicitly says otherwise**, so a
  missing or malformed flag can never promote unverified work to review-ready.
- **Idempotent.** Nothing to land returns without an empty commit; work the
  session managed to commit itself is pushed rather than re-committed; a branch
  that already has a PR gets that PR back rather than a second one.
- **A failed landing fails the task and IS retryable** — unlike a denial. The
  commit is already made or the work is still in the worktree, so the retry
  re-enters a session with nothing to do and the daemon simply pushes again. A
  flaky `gh` must not strand a finished slice.

## 0.30.0 — 2026-08-17

**A scan refused by the plan cap no longer reports itself as a success.**
Stopping at `entitlement.atLimit` in §1 is a CLEAN exit — the skill reads
`whoami`, refuses, and finishes its turn normally — so the daemon filed the run
as succeeded with the summary "Scanned all approved features" when nothing had
been scanned. The app's upgrade card only renders on a failed task, so the
better the preflight worked, the less the refusal was ever seen.

- **Headless, §1 now emits a marker** on the refusal:
  `KANON_PLAN_LIMIT used=<n> limit=<n> upgrade=<url>`. Interactive runs are
  unchanged — a human reading the terminal gets the prose, not a token.
- **The daemon reads it** and files the task `failed`, not `succeeded`, with
  "at the scanned-feature limit (5 of 5) — nothing was scanned, so nothing was
  spent" and the upgrade link. Never retried: the entitlement does not change
  between attempts, so a retry buys the same refusal three times on the
  customer's subscription.
- **The worktree is cleaned up** as it is on success. Nothing ran, so there is
  no partial work to resume into.

## 0.29.0 — 2026-08-17

**A pushed taxonomy is ranked on evidence, not on the outline alone.** Kanon
orders every domain and feature by *relevance* — how much of the product runs
through it — and that ranking is fed by a deterministic prior fused from six
mechanical readings (schema in-degree, nav slot, route surface, doc mentions,
affinity, file count). Server-side discovery had it. A plugin push did not:
the collectors run HERE, on your machine, and the harvest never left it, so
the server ranked bundle-produced taxonomies with no mechanical evidence at
all — silently, since ranking is deliberately non-fatal.

- **`discover-collect` keeps the raw harvest** in `signals-raw.json` (the
  machine copy; `signals-digest.md` is still the one you read).
- **`assemble` carries it into the bundle** as the new optional `signals`
  field, and reports the count in its stats. A crawl-only run has no harvest
  and pushes exactly as before.
- **The server computes the prior** from those signals on ingest — the same
  `buildPrior` a server-side run uses, so re-weighting relevance never needs
  a plugin release. What you see in triage is the same explained rank: the
  reading behind it, not just a number.

Against a server too old to know the field, the push is retried once without
it and reports `signalsDropped` — the taxonomy lands either way, and a
degraded push never reads as a clean one.

## 0.28.0 — 2026-08-14

**A scan that cannot be stored is refused before it costs anything.** The
scanned-feature cap used to be discovered at the very last step, after the
research was already paid for — and it arrived as an opaque HTTP 500, so the
one refusal the product actually wants to have read like a server crash.

- **Entitlement preflight.** `kanon_whoami` now reports `entitlement` — the
  plan, features used/limit/remaining, `atLimit`, `lastSlot` and an
  `upgradeUrl` — and §1 of `/kanon:scan` acts on it before a single file is
  read. At the cap, a NEW feature is refused up front with the numbers and the
  way out; re-scans of features that already have a guide are never blocked,
  because they consume no quota, so they are offered as what still works. One
  slot left is announced up front rather than discovered by spending it.
- **A plan-limit push answers 403, not 500.** The server's guide route dropped
  every error kind it did not name into a 500, so `AppError.forbidden` — which
  deliberately carries `{limit, plan, current, max, upgradeTo}` for exactly
  this purpose — lost its meaning in transit. It now maps to 403 and carries an
  `upgradeUrl`, and the plugin turns that into one line that says the guide is
  fine, the workspace is full, and re-pushing the same bundle lands it.
- **The assembled bundle is treated as the artifact it is.** On a capped push
  the run dir is kept, the manifest records `failed` with the reason, and the
  report says the bundle re-pushes with no re-research — plus a warning when it
  lives in a worktree that cleanup will delete.

Requires a server new enough to send `entitlement`; against an older one the
field is simply absent and the plugin proceeds exactly as before.

## 0.27.0 — 2026-08-05

**The KB is populated in minutes; depth arrives where it matters.** A scan
sweep no longer funnels through one four-hour dispatcher session — the Kanon
server fans "scan everything" into one `draft_guides` task plus one banded
scan task per approved feature, and the daemon runs them concurrently.

- **`draft-guide` (new CLI command, new `draft_guides` worker task).** A
  zero-LLM fact sheet per approved feature: boundary-only closure, the real
  fact collector, a deterministic bundle compiler — pushed with
  `mode: "draft"` in ~seconds per feature, no Claude session at all. The
  server stores drafts unmetered with draft provenance: they never set
  `hasGuide`, never consume a plan seat, never freshness-skip a real scan,
  and are replaced in place by the first deep guide. Measured on the golden
  dataset: **85.4% weighted inventory coverage for $0** (the fact-kinded
  inventories all at 100%; only prose-matched entries are out of reach).
- **The queue is the fleet.** Per-feature sweep tasks carry their relevance
  band and claim in priority order (core first; a human's ad-hoc enqueue
  never waits behind a sweep backlog). The daemon runs up to
  `KANON_WORKER_CONCURRENCY` tasks at once (default 2), each feature in its
  own session with its own 45-minute timeout, resume, and progress row —
  batch-grouped in the runs ledger as `Scan sweep · n/m done`. Worktree
  setup serializes on a per-repo lock so parallel tasks stop tripping over
  git's ref locks. The daemon now declares `supportedTypes` on claim, so an
  older daemon is never handed a task type it would crash on.
- **Depth is pull, not push.** Bands 1–2 now scan as one-chapter CAPSULES by
  default (`--sweep` members honor the band; an explicit `/kanon:scan
  <feature>` still always runs full depth). Backed by a clean-room capsule
  eval: **weighted 0.974 vs the full pipeline's 0.975**, depth 0.708,
  inventory 0.944 — the one-chapter guide gives up chaptered breadth, not
  completeness. Every capsule page carries "Deepen this guide".
- **Capsule runs actually assemble now.** `check:"aspects"` accepted only
  3–8 aspects, so the one-aspect capsule the depth policy mandates could
  never pass; the gate now reads the manifest's `relevanceBand` (capsule =
  1 aspect allowed). The `select-files` CLI twin also gained
  `--max-forward-depth`, which capsules need and only the MCP twin had.


## 0.26.0 — 2026-08-05

**The session edits the taxonomy; it no longer types it.** After 0.25.0 the
slow part of a discover run was the synthesis pass authoring ~70KB of
proposal JSON — minutes of pure output generation, most of it transcription
of facts the signals already held. `discover-collect` now also compiles a
complete **draft proposal** deterministically (nav labels → feature names,
route-prefix clusters → lifecycles, sidebar sections → domains, affinity +
`backendExpectations` + module/dir matches → boundaries, evidence copied
verbatim from signals) plus a `draft-report.md` naming exactly what it could
not decide: IA-law violations in the server repair-pass's own wording, dead
nav links, unclaimed routes, unplaced backend clusters. The session authors a
small **edit script** (`patch.json` — merge/rename/set-capabilities/prune;
op vocabulary in synthesis.md) and the new **`apply-patch`** command applies
it: always from the draft (`proposal.json = f(draft, patch)`, so re-running
never compounds), atomic, unknown targets failing with the available keys in
the error, a 30% shrink guard, route grounding against the collected
inventory, and one violation-driven repair pass — the plugin path's first
real IA-law enforcement point.

**Measured** (every-io, producer eval, all lanes committed as ratchets): the
**zero-LLM draft alone** scores feature recall 74.1%, route accuracy 90.0%,
route grounding 100%, boundary-vs-target F1 99.1% — a reviewable taxonomy in
1.2 seconds for $0 (its own eval lane recompiles it from the pinned clone
every run). Draft + clean-room patch: recall 77.8% (ties full synthesis),
cohesion 73.3% (+12 over full synthesis), grounding 100%, fragmentation 1,
zero globless features — for **2.7× less authored output** (26KB patch vs
70KB proposal). Full-proposal authoring survives as the explicit fallback
(`usable: false` in the draft report, mapper-fleet mode, refine mode) and
keeps its own eval lane.

## 0.25.0 — 2026-08-05

**Discovery in minutes, not half an hour — collectors first, agents as the
fallback.** A discover run cost 19–31 minutes and $10–31 of the customer's
subscription, most of it a six-agent mapper fleet re-deriving with LLMs what
is mechanically extractable: routes are a file layout, nav labels are grep,
schema models are a parse. The plugin now bundles the Kanon server's ten
signal collectors (`discover-collect`) and runs them locally — 220 signals
from this repo in **92 milliseconds** — then the session makes ONE synthesis
pass over the same digest the server's eval'd proposer reads. Boundaries come
from the digest too (route directory globs + the affinity bridge's
`backendExpectations`), so the boundary fan-out leaves the critical path with
its confidence un-halving intact.

The mapper fleet is still there, demoted to what it is uniquely good at:
stacks the collectors can't parse. The coverage gate is explicit — `route`
count 0, or `route + nav < 10`, falls back to the fleet and says so — and
`--deep` forces the fleet when someone wants the exhaustive pass. Everything
downstream (bundle shape, review gate, shaped mode) is unchanged.

**Measured** (every-io, blind clean-context synthesis, producer eval): the
first run exposed three synthesis losses and all three got fixes in this
release — the digest was hiding 703 of 783 routes (the plugin now digests
with wider caps: 300/section vs the server proposer's 80), capabilities were
written in GraphQL-operation language (synthesis.md now demands the USER'S
words — nav labels, page titles, buttons), and page-route variants beat nav
routes (synthesis.md now says the nav route IS the route). Round 2: feature
recall 59→78%, route accuracy 90.5% (beats the crawl fixture's 76%),
grounding 97%, **credit-boundary F1 0.997 with zero globless features** —
the axis a crawl bundle scores zero on. Capability coverage (18%) stays
structurally below crawl (65%): code cannot echo UI wording it never saw.
The bundle is committed as the code-mode eval fixture with its own floors.

## 0.24.0 — 2026-08-05

**The activity feed shows the fleet, not just the dispatcher.** The skills fan
work out to background subagents — a discover run launches six mappers inside a
minute — but only the parent session's own events reached the Kanon UI, so the
feed went silent for exactly as long as the agents were grinding: a 12-minute
parallel mapping phase rendered as one "Agent: Map routes and pages" row and
then nothing. The daemon now maps the subagents' lifecycle events too: each
progress heartbeat lands as `↳ <agent> · <what it is doing>`, and every agent
reports `subagent completed` (or `failed`, as an error row) by name. The
agent's full report never crosses the wire — repo content stays on the box;
only the one-line descriptions do.

Also granted the worker's sessions the `Agent` tool by name. The skills' fan-out
ran on the `Task` grant only because the CLI still honors the pre-rename alias —
now both names are in `WORKER_ALLOWED_TOOLS`, so parallel subagents keep working
whichever way a future CLI resolves it.

## 0.23.3 — 2026-07-29

**The worker can reach its own API, and a blocked run stops calling itself
done.** A daemon session ran with `--permission-mode acceptEdits` and no tool
grant, which covers file edits under the working directory and nothing else — so
the first UI-triggered scan was refused `kanon_get_taxonomy`, had no boundary to
read the feature from, stopped at preflight, and exited 0. The daemon read that
exit code as success: task completed, worktree deleted, nothing to resume, $0.57
for zero work. The customer's own allowlist could not have saved it either, since
it lives in the untracked `.claude/settings.local.json` and does not follow into a
git worktree.

Worker sessions now spawn with an explicit grant — the Kanon MCP server plus
`Bash`, `Read`, `Write`, `Edit`, `Glob`, `Grep`, `Task` and `TodoWrite`. Scoped,
not `bypassPermissions`: `WebFetch` and every other MCP server on the machine
stay gated, so the worker's reach is this repo and Kanon's own API. And a refused
tool call now **fails** the task, non-retryably, naming the tools it was denied —
the grant being incomplete is a bug to fix, not something to burn three attempts
on, and the worktree is kept so the run can be resumed once it is.

## 0.23.2 — 2026-07-29

**The stage checklist reaches the app.** Discover and scan re-render a progress
line after every state change — `✅ Preflight · 🔄 Code analysis (4/6 mappers) ·
⬜ Boundaries · …` — but the daemon forwarded only the FIRST line of each
assistant message, and the skills print their prose summary first. Of every
checklist ever rendered against this instance, three reached the server. The
mapper now emits each checklist as its own `status` activity wherever it sits in
the message, deduplicated, and the prose line underneath still lands as the
thought it was — so the Kanon session view can draw the run's real stages
instead of a wall of near-identical rows.

## 0.23.1 — 2026-07-29

**`worker-install` no longer reports a worker you don't have.** Loading a unit
is not starting one: `launchctl bootstrap` exits 0 having merely REGISTERED the
job — observed leaving `runs = 0` despite `RunAtLoad`, notably from a sandboxed
shell — and the old command called that success. Install now asks the service
manager whether the process is actually up, starts it explicitly if the load
left it idle (`launchctl kickstart` / `systemctl --user restart`), and re-checks
after a beat, because a daemon holding a revoked token exits 1 on its first poll
and `KeepAlive` respawns it forever — "running" in one sample, a different pid
in the next. The result carries `running`, `pid`, `kickstarted`, `crashLooping`
and a `startError` that names the likely cause (revoked token · failed
preflight · never started) with the log path; the command exits nonzero unless
the worker is up and stayed up. `loaded` keeps its old meaning — the load
command's exit code — and is no longer the field that decides.

**Installing no longer kills the worker it is installing.** The old command
booted the job out unconditionally, so every re-run SIGTERMed a healthy daemon —
which drains the task it is executing before exiting — to re-register a
definition that was usually byte-identical. The unit is now compared against
what is on disk: unchanged and already registered means the definition is left
alone (an idle one is still started), and only a genuine change reloads. That
race was also swallowing its own cause, since `bootout` returns before the job
is gone and the bootstrap that followed failed with nothing but "Command failed"
— reloads now wait for the teardown, retry the transient failure, and report
launchctl's actual words.

## 0.23.0 — 2026-07-29

**The scan spends by relevance, not by size.** The taxonomy now carries a
`relevanceBand` per node (0 core · 1 standard · 2 edge · 3 never ranked), and
`/kanon:scan`'s queue reads it: core features get the full 3–8-chapter
treatment, standard features cap at 4 chapters, and edge features get a
one-chapter **capsule guide** — real cited claims over the boundary's own
files, through the same grounding gates, just one chapter deep. A never-ranked
repo runs at full depth everywhere: a band decides how MUCH gets researched,
never how carefully. An explicit `/kanon:scan <feature-key>` always runs the
deep scan — and the Kanon guide page offers exactly that button when a worker
is online and the guide is thin.

**Scan-all schedules chapters, not features.** The fleet used to run three
feature workers, each researching its chapters serially inside itself. The
dispatcher now draws prep / research / finish stages from ONE global pool
(4 subagents in flight), so a feature's chapters run in parallel with each
other AND with other features' work — largest chapter first, finishing beats
starting. Same gates, same per-aspect files; the wall clock just stops paying
for idle slots.

**Discover derives boundaries in parallel.** Boundary derivation — one grep +
reduce-to-prefixes per feature, the longest serial stretch of a discover run —
now fans out across up to 4 subagents after the mapper merge, under the same
final-message-is-the-report contract as the mappers.

**Runs now say where their time went.** Both skills stamp `manifest.timings`
(`select`, `research:<aspectKey>`, `synthesis`, …) with real `date -u` output
at every phase turn. Diagnostic only, never blocking — and the first data
anyone has had on where a customer-side run actually spends its wall-clock.

**Two silent costs removed.** A worktree attempt within 5 minutes of the last
successful `git fetch` skips the refetch (retry backoffs used to pay a network
round-trip each time), and a taxonomy push no longer waits on the server's
relevance ranking — the server ranks behind the response, so `/kanon:push`
stops reporting timeouts on pushes that actually landed.

## 0.22.0 — 2026-07-29

**A worker run resumes where it stopped instead of starting over.** A task that
died used to leave everything behind: the worktree was named after the task id,
so the re-queue got a fresh clone of the branch and the uncommitted work, the
plan file and the crawl state under `.kanon/` all stayed in a directory nothing
would ever open again. Worktrees are now named after the task's LINEAGE, so
every attempt at the same work — an in-task retry or a re-queue days later —
reattaches the same directory. Reuse never moves `HEAD`: a fetch is safe, a
checkout would discard the very work being kept.

**The Claude session is resumed too, not just the files.** The session id is
read off the stream's `init` line and recorded against the lineage, so the next
attempt continues that conversation via `--resume` rather than re-deriving
everything from a directory it has never seen. It stays on the machine that owns
the transcript — an id means nothing on another box — and a resume that cannot
start forgets the id and retries cold, which is a different attempt rather than
the same failure twice.

**Slice progress now survives the machine.** `kanon_push_plan`,
`kanon_get_plan` and `kanon_complete_slice` mirror a feature's plan and its
per-slice completion to Kanon. `/kanon:work` pushes the plan when it writes it,
reports each slice as its PR opens, and treats the server's `nextSlice` — not
the gitignored plan file — as the authority on where to start. A re-queue after
a genuine failure, on a wiped worktree or a different daemon, now resumes at the
first unfinished slice instead of re-planning or redoing slice 1. The last slice
landing resolves the change.

## 0.21.0 — 2026-07-29

**A boundary glob that matched nothing was invisible; now it is loud.** The
matcher ignored the literal before a `*`, so `dir/name-*` matched every file in
the directory and `dir/*name*` matched none — a scan could be silently far
wider or far narrower than the boundary it was given. Both are fixed, and
`kanon_select_files` now reports per-glob hit counts and a `deadGlobs` list so a
glob contributing nothing is named instead of shrugged off. `kanon_validate_bundle`
warns about globs whose FORM can never match, before a push, and the scan skill
must act on them.

**The worker survives what killed it.** A provider fault or a session that goes
silent for 15 minutes is now retried (3 attempts, resuming the same worktree)
instead of ending the task; the cause is read off the session's stdout, where
API errors actually appear, rather than the stderr that stayed empty. Every
session's raw stream is kept at `.kanon/sessions/<taskId>-attemptN.jsonl`. The
session runs in its own process group, so a SIGTERM aimed at the daemon no
longer kills the work it just promised to finish — and a second Ctrl-C abandons
the task honestly, letting the lease expire so it re-queues.

**`worker-install` runs the daemon as a service.** Writes a LaunchAgent (macOS)
or systemd user unit (Linux) with the current `PATH` baked in — a service
manager's minimal PATH cannot find `claude`, `gh` or `git`. `worker-uninstall`
removes it.

## 0.20.0 — 2026-07-29

**Setup now ends at the worker, not at discovery.** `/kanon:setup`'s handoff
step asks to start `/kanon:worker` instead of offering a one-off
`/kanon:discover`, and says why: with a worker running, nobody else on the team
needs a terminal — discovery, guide scans and product changes are queued from
the Kanon app and executed on this machine. Discovering inline is still one of
the offered answers, and every slash command still works interactively; this
changes which path the skill *leads with*.

The progress line's last state is `Worker`, and the summary card's next
command is `/kanon:worker`.

## 0.19.0 — 2026-07-28

**The worker daemon: execute Kanon-queued tasks without opening Claude Code.**
`node dist/cli.js daemon` turns any box with this plugin's auth into a worker:
it polls the Kanon API for tasks queued from the UI ("Run with worker" on a
pending change), creates a git worktree per task on a server-derived branch,
runs `/kanon:work <change> --non-interactive` headlessly through your own
`claude` CLI, streams a live activity trace back to the Kanon session view,
and reports the PR it opened. Cancel from the UI stops the session; a killed
daemon's tasks fail honestly via lease expiry (nothing silently re-runs).

The worker runs the WHOLE pipeline, not just changes: the Kanon UI can queue
**discovery** (code-only, proposals land for review) and **guide scans**
(all approved features, honoring the freshness pre-skip) alongside change
tasks — so discover → review → scan → work runs end-to-end from the browser.
Discover/scan tasks execute in detached worktrees; review stays a human gate.

`/kanon:work`, `/kanon:discover`, and `/kanon:scan` gain `--non-interactive`
(skip confirmations; work: unknown type → plan-first, draft PR unless
verification is fully green; discover: code-only, push without asking, never
auto-approve; scan: full sweep, report instead of prompting). `/kanon:work`
honors `KANON_TASK_BRANCH` (the daemon's worktree is already on the branch).
The API client now has request timeouts and jittered retries on transient
failures.

Code never leaves your machine — Kanon receives one-line activity labels and
the PR URL, nothing else.

## 0.15.0 — 2026-07-27

**The default instance is now `https://gokanon.com`** — the apex, which is the
canonical host. `www` redirects onto it. Defaulting to the canonical spelling
means the first authed call is never a redirect, and so never loses its
`Authorization` header.

Nothing breaks if you were already signed in: an existing `www` credential
still authenticates until the redirect flips, and after it flips the 0.14.0
redirect detection names the exact URL to move to. Re-run `/kanon:setup` to
file the credential under the apex.

## 0.14.0 — 2026-07-27

**A redirecting host no longer produces a sign-in that can never
authenticate.** Pointing the plugin at `https://gokanon.com` (which 308s to
`www.`) signed you in successfully and then answered `401` on every call
afterwards — because `fetch` strips the `Authorization` header on a
cross-origin redirect, and "cross-origin" includes the scheme, so a
self-hosted `http://`→`https://` hop broke identically. The 401 was reported as
"authentication failed — run /kanon:setup to sign in", which sent you back
through the sign-in that had just worked, forever.

- **Sign-in canonicalizes the host.** `kanon_setup_begin` now returns the
  `serverUrl` the server actually answered on, files the credential under it,
  and reports `redirectedFrom` when it differs. `/kanon:setup` writes that exact
  value into `.kanon/config.json`, so the credential store and the project
  config can no longer disagree — previously one host could accumulate two
  credential entries, silently pointing at two different workspaces. Sub-path
  installs (`https://host/kanon`) are preserved rather than flattened.
- **Authed calls name the hop instead of its symptom.** Any redirect that would
  strip the token now fails with the canonical URL to switch to, in
  `redirectedTo`. Same-origin redirects, which keep the header, are untouched.
- **`whoami` stops misreporting a rejected token as "not signed in."** When a
  credential was resolved and refused, it now says so, names where the token
  came from, and points at the shell/keychain override that may be shadowing it.
- **The repo-slug 404 says what it means.** A workspace-scoped token auto-claims
  an unclaimed slug, so a 404 is never "not created yet" — it is always "owned
  by another workspace". The guidance now says that outright and lists moving
  the repo as an option, alongside switching account or picking a new slug.

## 0.13.0 — 2026-07-27

**`collect_facts` output always passes `assemble_guide check:"full"`.** During a
`/kanon:scan` fleet run, feature workers hit a wall: the fact collector emits
`security` and `experiment` facts, plus enrichment keys on `flag`/`event`
(`provider`, `category`, …), that the guide-bundle schema had no variant for —
so assembly rejected them with hundreds of Zod issues and each worker had to
hand-delete fact entries from `facts.json` before it could pass. The wire
`FactSchema` now mirrors the domain fact model exactly; the two tools agree on
one contract, verified by a round-trip test and a compile-time parity pin over
the fact kinds.

- **No more comment-mined facts.** The route/flag/event/experiment extractors
  now blank comments before scanning, so a JSDoc example like
  `app.post('/orders/submit', …)` or `analytics.track('order_refunded')` is
  never mined as a real fact — the worst offender being the collector's own
  extractor sources when Kanon scans Kanon.

## 0.10.1 — 2026-07-25

**Published from a dedicated public marketplace.** The plugin now ships from
`KanonAI/kanon` — a self-contained, dist-only mirror — instead of the
private product repo. Install with:

    claude plugin marketplace add KanonAI/kanon
    claude plugin install kanon

- Fixed the README install command, which still pointed customers at the
  private `kanon-web` product repo.
- Documented the short install form (`kanon`, not `kanon@kanon`) —
  the `@marketplace` suffix is only needed to disambiguate across marketplaces.

## 0.8.0 — 2026-07-21

**Passing tests now verify claims.** Until now every scanned claim landed
_Asserted_ (inferred from code) and stayed there — guides showed 0% Verified
because nothing linked the customer's tests to claims. This release adds the CI
half of that link.

### Per-test line coverage → Verified

- **`/kanon:setup-ci`** — wires a tiny coverage collector into your test
  suite. It ships as `dist/ci/vitest-setup.js` (Vitest) and
  `dist/ci/jest-setup.cjs` (Jest); both require an **Istanbul** coverage
  provider. The collector snapshots `globalThis.__coverage__` around each test
  and records the exact source lines that test executed, into per-worker shards
  under `.kanon/coverage`.
- **`cli.js push-tests [repoSlug]`** (and the `kanon_push_tests` MCP tool)
  — merges the shards and POSTs them to the new **`POST /api/tests`**. The
  server replaces the repo's coverage snapshot and re-links its claims, so a
  covered claim earns **Verified** immediately — no re-scan needed. Run it only
  after a green suite: `vitest run --coverage && node dist/cli.js push-tests`
  (the `&&` is what makes every recorded test a pass).
- `coverage-merge <out.json>` writes the merged payload without pushing, for
  inspection. The wire contract is vendored as `schemas/test-coverage.schema.json`
  and validated offline before every push.
- `/kanon:scan` now closes with a verification footer — a fresh scan's
  claims land **Asserted**, and the footer points the user at
  `/kanon:setup-ci` so they know how to make passing tests verify them.

Requires a Kanon server with `/api/tests` (deploy the server before
releasing this plugin). Additive — no existing wire contract changed.

## 0.7.0 — 2026-07-20

**Guides that answer, not just record.** A two-expert evaluation of a generated
guide found it an honest *source of record* but a weak *answering instrument*:
the flows and business logic were on the wire but flattened, there was no
at-a-glance layer, and a textbook Active→Frozen feature shipped with zero state
diagrams. This release makes the scan produce the structure the guide renders.

### An at-a-glance layer

- **`frontMatter.keyFacts`** — 4–8 at-a-glance facts (`label`, `value`, optional
  `unit`/`meaning`, plus `ruleRefs`/`anchors`) that render as the stat band at
  the top of the guide: the spending cap, the grace period, the interest rate a
  stakeholder asks first. Every value is held to the worked-example bar — a real
  constant from `facts.json` or a claim — and **assembly DROPS any row grounded
  by neither a `ruleRef` nor an `anchor`**, with a named warning. The
  anti-fabrication number scan now covers key-fact values too.
- **`frontMatter.feeSchedule`** — a fee table (`fee`, `amount`, `trigger`,
  optional `timing`/`waiver`) for features that charge fees, grounded row by row.
  Omit it entirely for fee-less features; never manufacture a fee. Fee amounts
  join the number scan.
- Both are additive-optional on the wire — `bundleVersion` is unchanged and old
  bundles stay valid. The vendored `guide-bundle.schema.json` carries the new
  fields; `unit`/`meaning`/`timing`/`waiver` are stripped when absent (the wire
  marks them optional, not nullable).

### The lifecycle is no longer silently optional

- **`check:"synthesis"` warns when a feature looks status-bearing but
  `synthesis.lifecycle` is null**, and NAMES the signal it found — a
  status/state enum in `facts.json`, a dive that already declares a
  `stateMachine`, or a claim describing a freeze/suspend/reactivate transition.
  It's a warning, never a bounce (a generic open/closed enum shouldn't block a
  session), but the skill now says to treat it as a bounce unless the feature is
  genuinely stateless — in which case record why in `manifest.notes`.
- `check:"front-matter"` notes when `synthesis.lifecycle` exists but
  `frontMatter.lifecycle` is absent — carry it across so the guide renders the
  state diagram — and validates key-fact/fee anchors against the same read∪
  closure universe as the narrative.

### Cleaner constants, honester prose

- **Schema-default parameter facts are restricted to seed-evidenced tables.** A
  near-neighbor table dragged in by the import closure kept its entity fact but
  no longer leaks its column defaults into an unrelated feature's constants
  table (the payroll `futa_rate` in a credit feature). Unknown closure depth now
  coarsens to `2`, not `1`, so a neighbor never reads as a strong-evidence
  near file.
- **Parameter facts carry an optional `category`
  (`fee`/`limit`/`threshold`/`timing`/`toggle`) and `unit`
  (`cents`/`percent`/`ratio`/`days`/…)**, classified heuristically, so the guide
  can group and humanize constants instead of dumping a flat list.
- **Prose discipline, documented and enforced by the skill.** The narrative must
  not restate the principles (which now render *after* the chapters, under "Under
  the hood", not as a redundant opening); any enumeration of 3+ like items is a
  markdown list, never a comma-splice, because paragraph text renders as
  markdown.

### Parallel research

- **Aspect research fans out.** Each aspect worker appends to its OWN
  `claims/<aspectKey>.jsonl` and `readlog/<aspectKey>.jsonl` and writes its own
  `dives/<aspectKey>.json`, so concurrent workers never race on one append-only
  file. **New `check:"merge"`** folds the per-aspect files into the flat
  `claims.jsonl` + `readlog.jsonl` once every dive has passed — first-wins on
  `normalizedRuleKey` (the same rule surfacing in two aspects is expected), and
  only a genuine one-key-two-statements CONFLICT is reported. Resume re-dispatches
  only the aspects whose dive is missing or still bouncing.
- **`scan-all` runs a feature pool.** Approved features go through a bounded pool
  of workers (FLEET_CONCURRENCY 3) instead of a serial loop; aspects stay serial
  *inside* each feature worker (no nested workers), so at scan-all scale the
  parallelism is across features. One feature failing terminally never stalls the
  fleet.
- **Pre-research freshness skip — `check:"freshness"`.** After `select_files`,
  the skill computes the server's plugin guide-input hash locally (the SAME
  `computePluginGuideInputHash` the server stamps, so the two can't drift) and
  compares it to the stored hash from `kanon_get_guide_status`; an
  `unchanged:true` skips §3–§9 entirely — a re-scan of an untouched feature no
  longer pays a full research pass just to reach `skipped:true` on push. The hash
  folds in the feature's `capabilities` (new `manifest.capabilities`, copied from
  the taxonomy); a missing or mismatched value fails toward researching, never a
  false skip, and the push stays authoritative.

## 0.6.0 — 2026-07-20

**The pipeline stopped making sessions guess.** A full dogfood run — setup →
discover → push → scan of a 16k-file monorepo — spent **29% of its Kanon
tool calls (11 of 38) being rejected for shape**, and another ~5 minutes
retrieving reports from subagents that had already finished. The grounding gates
themselves were flawless (309/309 assertions grounded, zero bad anchors) and are
untouched here; everything below is the friction around them.

### A shape rejection now carries the contract

The dominant cost was discovering required fields by submitting and being
rejected — worst of all because the reference docs demonstrated shapes the
validator refuses (`"stateMachine": null`, `"lifecycle": null`).

- **Rejections name the file and include a working example.** `checkFull` parses
  five artifacts back to back; a bare `rules.0.requirementLevel: ...` never said
  which file to open. Every shape failure now returns `artifact`, `requiredKeys`,
  and a validator-accurate `example` — the contract arrives *with* the
  rejection, so it costs zero extra round-trips.
- **`check: "schema"`** returns a full and a minimal example per artifact and
  needs no run dir, for a session that wants the shape before writing.
- **`null` means "there isn't one"** for `dives[].stateMachine`,
  `frontMatter.lifecycle`, `manifest.currentAspect`, and the other wire-optional
  fields — the form the docs already taught. The three fields the wire requires
  *present and nullable* keep their defaults, so an omitted key still
  serializes.
- **Unknown keys are rejected, not dropped.** Session-written artifacts are
  strict now. A session that wrote `entities[].name` and `.description` had that
  research silently deleted on its way to the wire, with no error at any stage.
  Tool-written artifacts, the resume anchor (`manifest.json`), and
  `readlog.jsonl` stay permissive on purpose — strictness there would break
  resume, or shrink the read set and bounce a dive for the wrong reason.
- **`synthesis.json` finally has a literal example.** It was the one artifact
  documented only in prose. Both new tests are drift guards: every example must
  parse *and* exercise every field in its schema, and every JSON block in the
  reference docs is parsed by the validator in CI. A doc example the validator
  would reject now fails the build.
- **Invalid `claims.jsonl` lines are reported.** They were counted and never
  surfaced, so a typo'd claim silently shrank the valid rule-key set and
  resurfaced as a bogus "unknown ruleRef" blamed on the dive.
- Synthesis lifecycle is validated against the *stricter* of the wire's two
  state-machine contracts, so `tone`/`on` failures surface at `check:"synthesis"`
  instead of four stages later at `check:"full"`.

### Discovery documents the fan-out it was already doing

`/kanon:discover` §3 was a serial six-step procedure; sessions improvised a
parallel mapper fan-out that produced adopt-verbatim output — then lost minutes
because nothing told the mappers how to deliver.

- **§3a prescribes the fan-out and the return contract**: one mapper per area,
  all spawned in a single message, each told that **its final message IS its
  report**. Includes the prompt template that produced the good output
  (file-path evidence, per-finding confidence, an honest "could not verify").
- **`.github/CODEOWNERS` is now swept** (§3.7) — the strongest available signal
  for a domain's `space`, previously only namedropped as an evidence source.
- **Nav links are resolved** against real page files during synthesis; dead
  entries are reported as gaps.
- Discovery gained the progress-rendering rule and failure playbook that setup
  and scan already had.

### `route` is optional — a feature may have no surface

The contract required `route` on every feature, so a workflow engine, an RBAC
model, and four pieces of app chrome were anchored to `/v2` purely to pass
validation: the schema editing the taxonomy. Every layer below already accepted
absence (`ProposedFeature` documents `""`, ingest maps it to SQL NULL, the column
is nullable). **Omit `route` when there is no user-facing route; never invent
one.** `bundle.schema.json` re-emitted; this is a backward-compatible
relaxation, so `bundleVersion` is unchanged and existing bundles stay valid.

### Fewer, smaller round-trips

- **`kanon_get_taxonomy` returns a compact projection by default.** At 77
  approved nodes the full payload is 77 KB and **exceeded the MCP response limit
  outright** — in three separate preflights. Compact drops `description` and
  `capabilities` and keeps every structural field; pass `view: "full"` for the
  prose.
- **The scan-all queue is built from the taxonomy alone** — zero extra calls,
  down from one `get_guide_status` per feature (60+ at real scale) for an answer
  it could not give: input-hash staleness needs the local file closure, which
  does not exist until `select_files` runs.
- **A >300-file closure is re-walked at depth 2 automatically.** The graph is
  already in memory, so the retry is one BFS; an explicit `maxForwardDepth` is
  never overridden.
- **`/kanon:setup` fast-paths** a signed-in session whose config already
  agrees with `git remote` — one confirmation instead of re-walking §2–§5.

### Gates that were crying wolf

- **The worked-example number check compares numeric values, not digit
  strings.** `0.80` became `"080"` and never matched the real `0.8`, so the
  anti-fabrication warning fired on the very constants it exists to protect —
  ~90% false positives, which trains sessions to ignore it. File paths no longer
  count as corroboration either (a digit in `v2/` is not evidence).
- **`check:"aspects"` warns when an entry point goes unassigned.** A route table
  and every cron handler landed in `unassigned` and were caught only by
  eyeballing a ten-item sample. It also warns when a `pathPattern` matches
  nothing — usually a mid-directory wildcard like `src/*/handlers/**`, which the
  matcher cannot take.

## 0.5.2 — 2026-07-20

**Fix: a code-only run could not produce a valid bundle.** The bundle contract
required `screenGraph.screens` to have at least one entry, and the assembler
threw `nothing was crawled` when `screens/` was absent — so the mode 0.5.1 made
the default was unassemblable. Code-only mode has been documented since 0.4.0
but was never able to complete; 0.5.1 is what made that reachable.

`screens` may now be empty. The invariant it was standing in for is preserved
where it actually belongs: a bundle citing **`crawl` evidence** with zero
screens is rejected by `/api/ingest`, because that pair is fabricated support
for a taxonomy a human is asked to trust. Empty screens plus code-signal
evidence (`route`, `nav`, `guard`, `schema`, …) is the legitimate code-only
shape.

- `schemas/bundle.schema.json` re-emitted (`minItems` dropped from `screens`).
  The cross-field crawl-evidence rule is not expressible in JSON Schema, so the
  plugin-side validator does not enforce it — the server does, at ingest.
- The synthesis reference now lists the code-signal evidence sources and states
  that `"crawl"` is refine-mode only; previously it offered only
  `crawl`/`nav`/`agent`, which pushed code-only runs toward mislabeling.

## 0.5.1 — 2026-07-19

**Fix: `/kanon:discover` ran the browser crawl by default.** Code-only
was already the documented default, but refine mode triggered on "`--refine`
**or a target URL**" — and a target URL is present on essentially every run,
because `/kanon:setup` asks for one, writes it to
`.kanon/config.json`, and hands it to discovery, while discover's own
preflight asks for one when it's missing. The condition was true by
construction, so the default was unreachable.

`--refine` is now the sole trigger. A `targetUrl` from any source — argument,
config, or setup handoff — is bundle metadata (the bundle contract requires
it) and never implies a crawl. Docs that still described discovery as
crawl-first are corrected: both plugin manifests, the README, and
`/kanon:setup` (Claude in Chrome is no longer presented as a
prerequisite — it's only needed for `--refine`).

## 0.4.0 — 2026-07-18

`/kanon:scan` with no arguments now scans **all** approved features in a
loop: it partitions the taxonomy into queued / up-to-date (server input hash
unchanged) / not-scannable (no boundary), confirms once, then runs the full
pipeline feature by feature — one failure never stops the fleet, and a final
summary lists pushed / skipped / failed with review links. The previous
single-feature behavior moved behind **`--next`** (an interactive pick over
the queue, the next feature needing a guide recommended first); naming a
feature-key still scans exactly that one. The loop
keeps no fleet state: an interrupted run resumes per §0 and the queue is
re-derived from the server's hash-skip.

## 0.3.0 — 2026-07-18

Plugin-generated feature guides: **`/kanon:scan`**. The session researches
one approved feature natively (Read/Grep) while the mechanical stages run the
**real Kanon server code**, bundled into the MCP server at build time
(esbuild aliases `@/*` → the app's `src`, with a `server-only` shim) — the same
import-graph closure, file selection, pruning, and fact collection the server
uses, so a guide built on your machine matches a server-side scan.

- New tools: `kanon_select_files` (boundary globs → research file set via
  the real import graph, written to `files.json`), `kanon_collect_facts`
  (the real fact collector → `facts.json`), `kanon_assemble_guide` (the
  grounding gate: `aspects`/`dive`/`synthesis`/`front-matter`/`freshness`/`full`),
  `kanon_push_guide`, `kanon_get_guide_status`. CLI twins:
  `dist/cli.js select-files|collect-facts|assemble-guide|push-guide`.
- The gate enforces the server's discipline mechanically: priority files must be
  read, ≥80% of paragraphs and flow steps must be grounded (a claim ruleRef or a
  `path:line` anchor onto a file actually read), principles must span ≥2 aspects,
  worked-example constants must be real, and the assembled `guide-bundle.json` is
  validated against the vendored wire schema before push. Rule references are
  written as human keys in the run dir and mapped to symbolic `rule:`/`cited:`
  indices at assembly. The model never hand-writes facts or the bundle.
- `/kanon:discover` now derives a per-feature `boundary` (prefix globs +
  route prefixes) when run inside a repo — this un-halves the feature's
  confidence and is what makes it scannable. `/kanon:status` shows which
  features are scannable and which already have a guide.

## 0.2.0 — 2026-07-17

One-command onboarding: **`/kanon:setup`**. Sign in from your own Claude
Code session via device authorization — `kanon_setup_begin` returns a
short code + verify URL you approve in a browser (sign-up and workspace creation
happen there), and `kanon_setup_poll` waits for approval and writes the
machine token to `~/.kanon/credentials.json` (0600). The token is issued
to disk and **never returned to the model or shown in the conversation**; the
device secret lives only in `~/.kanon/device-pending.json` and is likewise
never surfaced. The skill then verifies the workspace (`kanon_whoami`),
writes `.kanon/config.json`, and hands off to `/kanon:discover`.

- New tools: `kanon_setup_begin`, `kanon_setup_poll`,
  `kanon_whoami`. CLI twins: `dist/cli.js setup-begin|setup-poll|whoami`.
- New config tier: `~/.kanon/credentials.json`, keyed by normalized server
  URL (multiple instances supported). Precedence now: shell env → plugin
  settings (keychain) → credentials file → project file. Sign out = delete the
  entry (or the file). `KANON_HOME` overrides the location.
- Config resolution is per-tool-call, so a fresh sign-in is picked up without an
  MCP restart. `kanon_whoami` reports each field's *source*, surfacing a
  shell `KANON_API_TOKEN` that shadows a fresh sign-in.
- Guidance across the API/skills now points at `/kanon:setup`; 404 reflects
  the "unclaimed slug claims into your workspace on first fetch/ingest" model.

## 0.1.1 — 2026-07-17

Fix: the bundled MCP server never started in `--plugin-dir` dev sessions —
`required: true` userConfig fields fail validation when the install-time
prompt hasn't run, and Claude Code withholds the plugin's MCP server
entirely. Config fields are no longer required (the config tiers in
`config.ts` — shell env → userConfig → `.kanon/config.json` — handle
absence, and tools return actionable guidance when unset). Skills now carry
explicit fallbacks for tool-less sessions: `dist/cli.js validate|assemble`
and a curl-based push.

## 0.1.0 — 2026-07-16

Initial release.

- `/kanon:discover` — breadth-first crawl via Claude in Chrome
  (human-in-the-loop login, read-only guardrails, incremental disk recording,
  compaction-safe resume), nav→capability synthesis, validated bundle
  assembly.
- `/kanon:push` — schema validation + POST to `/api/ingest`; proposals
  land behind Kanon's human review gate.
- `/kanon:status` — taxonomy state + recent ingest runs.
- Bundled MCP server: `kanon_validate_bundle`,
  `kanon_assemble_bundle`, `kanon_push_bundle`,
  `kanon_get_taxonomy`, `kanon_ingest_status`.
- Bundle contract v1 (`schemas/bundle.schema.json`, emitted from the server's
  Zod schema).
