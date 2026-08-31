---
name: setup-worker
description: >
  Wire this repository to run Kanon tasks in GitHub Actions, so changes queued
  from the Kanon UI produce pull requests with nobody's laptop running. Use for
  "run Kanon without a worker", "set up the CI runner", "run tasks in GitHub
  Actions", "stop depending on my machine".
disable-model-invocation: true
---

# Kanon CI runner setup

Kanon executes work on a **runner**. Today that means `/kanon:worker` — a daemon
on someone's machine, which only works while that machine is awake. This wires
up a second kind: the customer's own GitHub Actions, paid for by the Claude
subscription of whoever mints the token below.

The whole setup is one workflow file and three secrets. The one thing that will
surprise you is at the end, so read step 6 before you start.

## Secrets rule (standing)

Never read, `cat`, print, echo, or screenshot a token. `claude setup-token`
prints a long-lived credential to the terminal: pipe it straight into
`gh secret set` and never into the conversation. If you ever find yourself about
to show a token — in a summary, an error, a "here's what I ran" — stop.

## Progress rendering (standing rule)

Re-render one checklist line after EVERY state change, using ⬜ 🔄 ✅ ⚠️ ❌:

`✅ Preconditions · ✅ Subscription token · 🔄 Kanon token · ⬜ Push token · ⬜ Workflow · ⬜ Merge`

Then at most three short lines: what just happened, what is happening now, and
what the user should do right now (or "nothing — I'm working"). Never go silent
across a tool call.

## 1. Preconditions (check, then fix or stop)

1. **A GitHub-backed repo.** `git remote get-url origin` names a GitHub
   repository. A repo Kanon knows only as a local path cannot be dispatched to
   → ❌ stop.
2. **`gh auth status` succeeds** and the account can write to this repo → ❌ stop
   with `gh auth login`.
3. **`claude --version` succeeds** → ❌ stop; Claude Code is what runs the work.
4. **`.kanon/config.json` exists** (or `KANON_REPO_SLUG` is set) → ❌ stop, run
   `/kanon:setup` first.
5. **You are a workspace admin in Kanon.** Only an admin can route a repo to a
   runner. ⚠️ warn and continue — you can do everything here except the final
   flip, which an admin does in Settings → Integrations.

## 2. Mint the subscription token

This is what pays for the runs. `claude setup-token` opens the same browser
authorization as `/login` and prints a long-lived token.

```bash
claude setup-token | gh secret set CLAUDE_CODE_OAUTH_TOKEN
```

Pipe it. Do not capture it, echo it, or paste it anywhere.

**Recommend a dedicated automation seat.** The token binds to one account's
plan and its weekly limits, so minting it from an engineer's own account means
worker runs eat that person's interactive budget.

## 3. Set the Kanon machine token

A workspace-scoped token so the runner can claim tasks and report back. Reuse
the one `/kanon:setup` provisioned, or create one in Kanon under
**Settings → API tokens** (its copy already says "for CI").

```bash
gh secret set KANON_API_TOKEN
```

## 4. Set the push token

**This is the step people get wrong, and it fails silently.**

A branch pushed with the workflow's default `GITHUB_TOKEN` **triggers no
workflows**. The pull request the task opens would sit with no checks, so no
coverage would ever reach Kanon and nothing would move to Verified. The feature
would look like it worked.

Create a **fine-grained personal access token**, scoped to this repository
only, with exactly:

- **Contents: write** (push the branch)
- **Pull requests: write** (open the PR)

Nothing else. Never a classic token with org-wide `repo` scope.

```bash
gh secret set KANON_PUSH_TOKEN
```

## 5. Write the workflow and the variables

Copy the template in, then set the three repository variables:

```bash
mkdir -p .github/workflows
cp ${CLAUDE_PLUGIN_ROOT}/skills/setup-worker/kanon-worker.yml .github/workflows/

gh variable set KANON_URL --body "https://gokanon.com"
gh variable set KANON_REPO_SLUG --body "<owner/repo as Kanon knows it>"
gh variable set KANON_PLUGIN_VERSION --body "<the installed plugin version>"
```

Show the user the workflow you copied. Then open a pull request for it:

```bash
git checkout -b chore/kanon-worker
git add .github/workflows/kanon-worker.yml
git commit -m "ci: run Kanon tasks in GitHub Actions"
git push -u origin chore/kanon-worker
gh pr create --title "Run Kanon tasks in GitHub Actions" --body "..."
```

**Open a PR, do not push to the default branch directly.** It respects branch
protection and review, and the next step explains why it changes nothing about
when this starts working.

## 6. Stop here and say this plainly

> `repository_dispatch` only starts workflows that already exist on your
> **default branch**. Nothing will run until this pull request is merged —
> Kanon's dispatches will be accepted by GitHub and quietly do nothing.

Do not attempt to verify before the merge. A dispatch now would be accepted,
run nothing, and fail fifteen minutes later with a message about exactly this.

Tell the user what happens after they merge:

1. An admin flips the repo to the CI runner in **Settings → Integrations**.
2. They queue anything from the Kanon UI.
3. The first task that actually runs is what marks the runner verified, and the
   buttons open for everyone.

## When it fails

- **A task sits at "waiting for a runner", then fails with "no runner picked it
  up".** The workflow is not on the default branch. Merge the PR from step 5.
  This is the single most common cause; check it before anything else.
- **The pull request the task opened has no checks, and nothing moved to
  Verified.** The branch was pushed with the default `GITHUB_TOKEN`. Redo step 4
  with a real token — GitHub will not trigger workflows from that push, and no
  amount of re-running fixes it retroactively.
- **`preflight failed: \`gh auth status\``** — the job has no `GH_TOKEN`. Check
  that `KANON_PUSH_TOKEN` is set as a secret and passed through in the `env:`
  block.
- **`claim failed (401)`** — `KANON_API_TOKEN` is missing, wrong, or was
  revoked. Re-run `/kanon:setup` and set the secret again.
- **`task is not claimable`** — something else already took it (a daemon, or a
  duplicate dispatch). The job exits 2, which is not a failure. Nothing to do.
- **`no repoSlug`** — `KANON_REPO_SLUG` is unset. A CI checkout has no
  `.kanon/config.json`; the variable is the only tier that answers there.
- **The job cannot find the plugin CLI.** The marketplace install failed. Check
  the "Install Claude Code and the Kanon plugin" step's log.

## What this does not change

The local daemon still works and is still the right choice for trying Kanon out,
for `discover` (which crawls an app on localhost), and for anyone who would
rather not put tokens in CI. A repo uses one runner at a time; switch back any
time in Settings → Integrations.
