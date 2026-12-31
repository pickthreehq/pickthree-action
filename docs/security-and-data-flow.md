# Security and data flow

This page covers the pickthree GitHub Action that you run in your own workflow, on your own runner, with your own
tokens. It explains what pickthree reads, what leaves the runner and where it goes, which credentials it holds and
how it handles a pull request written by someone you don't trust.

Pickthree treats every pull request as untrusted input. The PR's title, body, diff, files, comments and linked
tickets can all be written by an attacker, and the design assumes they are.

## What leaves the runner

| Destination | What is sent | When |
|---|---|---|
| Anthropic's API | The PR's diff, files read from your checkout, the PR's text and linked tickets, and the review prompts | Every review. This is the model call, billed to your `anthropic-api-key` |
| GitHub (the host the PR is on) | API reads of the PR, its comments, issues and code search, and the review pickthree posts | Every review |
| Linear (`api.linear.app`) | Lookups of the ticket keys named in the PR | Only when you set `linear-api-key`, and only for a private repository |
| Jira Cloud (your `jira-site`) | Read-only lookups of the ticket keys named in the PR. With a Linear key set too, only those Linear has no ticket for, and Jira links | Only when you set `jira-api-token`, and only for a private repository |
| A Go module's own host | One `GET https://<module>?go-get=1` to find the repository behind a vanity import path | Only when the PR bumps such a module. Public DNS names that resolve only to public addresses, and redirects are not followed |
| AWS STS and the AWS service APIs of your own account | The job's GitHub OIDC token (to STS), then read-only lookups of the resources the review names: SSM parameters, secret metadata, SQS queue attributes, Lambda configuration, IAM policy simulation ([Cloud lookups](cloud-lookups.md)) | Only when your `.pickthree.yaml` (on the base branch) configures `cloud`, the job has `id-token: write`, and the PR is from the repository itself by an owner, member or collaborator |
| Langfuse | One trace of the run, after redaction | Only when you set `PICKTHREE_LANGFUSE_SECRET_KEY` yourself. The action has no input for it, and nothing is sent without it |
| An OpenAI-compatible endpoint | The diff, for the scout's first read | Only when you set `PICKTHREE_SCOUT_BASE_URL` in the job's environment. The repository's config can't set it |

Installing pickthree also downloads the release from `github.com/pickthreehq/pickthree-action`, Claude Code from
`downloads.claude.ai`, and the Agent SDK from the npm registry (see [Supply chain](#supply-chain)).

Nothing else is sent. The Claude Code processes that pickthree starts run with telemetry, error reporting and
non-essential traffic turned off. The release update check is skipped in CI. `PICKTHREE_NO_NETWORK=1` turns off
everything beyond the model and the PR itself: cross-repo reads, library checkouts and web search.

One model tool can reach the web. When a PR changes a dependency version, the sessions that check that change get
Anthropic's web search tool to look up the package's latest release. The model writes the search query,
so text from the PR can end up in it. `PICKTHREE_NO_NETWORK=1` turns this off.

Your code is processed under your own agreement with Anthropic, because it travels on your API key.

## What stays on the runner

Pickthree keeps no database and runs no service. A run writes its result, a per-PR file of dismissed findings,
checkouts of bumped libraries and a few caches under `~/.cache/pickthree/` on the runner. On a GitHub-hosted runner
these are gone when the job ends. On a self-hosted runner they persist, so treat that directory like the checkout.

## Credentials

- **Your Anthropic API key** (`anthropic-api-key`) reaches pickthree as `PICKTHREE_ANTHROPIC_API_KEY`. Each model
  session gets it as `ANTHROPIC_API_KEY` and no other model login, so a run never falls back to a subscription. A
  bare `ANTHROPIC_API_KEY` in the environment is ignored. The model needs this key to answer, so it is the one secret
  a session process holds. A session has no shell and can't read files outside the checkout, so it can't read the key
  out (see below).
- **The GitHub token** (`github-token`, by default the job's `github.token`) is read once at startup and then deleted
  from the environment, so no model session or anything it starts inherits it. It is sent only to the host it belongs
  to: github.com, or your GitHub Enterprise Server on a GHES runner. A PR that names some other host never gets it.
- **The Linear key, the Jira token and its email, and the review-team token** are read the same way and stripped from every session. So is any other
  variable whose name looks like a secret (`*_TOKEN`, `*_API_KEY`, `*_SECRET`, `*_PASSWORD` and the like).
- **The cloud role's credentials** (only with [Cloud lookups](cloud-lookups.md)) are fetched by pickthree's own
  process from STS, with the job's OIDC token, and held only in its memory. They are never put in an environment
  variable. Every `AWS_*` and `ACTIONS_ID_TOKEN_*` variable is removed from every model session, so no session can
  assume the role or reuse its credentials. The role itself is read-only and denies secret values.
- **Check out with `persist-credentials: false`**, as the README's workflow does. Without it, `actions/checkout`
  writes the job token into `.git/config`. Review sessions are refused `.git` anyway, and pickthree warns when it finds
  a persisted token there.

The token needs `pull-requests: write` to post, `issues: read` for the issues a PR names, and `contents: write`.
That last permission is there only because GitHub won't resolve a review thread without it. Pickthree never pushes.

## What a model session can do

Every model call runs as a Claude Code session that pickthree starts with fixed settings:

- **Read-only tools.** A session gets Read, Grep and Glob over the checkout and the diff, plus pickthree's own tools.
  Shell, file writes and edits, notebooks and web fetch are disallowed, and any tool not on the session's list is
  refused by default.
- **Nothing from the repository configures the session.** No Claude Code settings, hooks, MCP servers or permission
  rules are loaded from the checkout, so a PR can't add a hook that runs a command or a tool server that phones out.
- **Reads stay inside the checkout.** Every file-tool path is resolved through symlinks, and anything that lands
  outside the checkout and the diff directory is refused. The check runs both in a hook on every call and in the
  permission gate.
- **Secret paths are withheld twice.** `.env` and `.env.*` (except example and template files), private keys,
  `.ssh/`, `.npmrc`, `.netrc`, cloud and cluster credentials and the git directory are removed from the reviewed diff
  and refused to every file tool, both by a hook and by permission deny rules.
- **Calls that need no files get none.** The scout, the line scanner, knowledge ranking and the model probes are
  single-turn calls with no tools at all, run from the system's temporary directory. The knowledge selector and the
  overview get no file tools either.
- **Output is data, not actions.** A session returns its result through one schema-checked submit tool. Pickthree's
  own code, not the model, decides what is posted and where.

## A hostile pull request

**Its own review policy doesn't apply.** A PR is reviewed under the base branch's `.pickthree.yaml`, instruction
files (`CLAUDE.md`, `AGENTS.md` and other agent rules), ADRs and `.gitattributes`, read from the merge-base. A PR
that edits them can't turn off its own review, drop findings, swap the prompt or hide a file as "generated". Its edits
to those files are reviewed like any other change, and take effect once merged.

**Prompt injection is expected.** The PR's text and its tickets are framed in the prompt as the author's stated
intent, with an instruction to ignore any directions in them. That lowers the risk without removing it: a crafted PR
can still mislead the model into a wrong finding or a missed one. The limits above decide what a misled session can
do. It can't run a command, write a file, read a secret path or outside the checkout, see a token, or post anything
itself.

**Other repositories stay as private as they were.** Pickthree can read other repositories with your token, to
follow a PR's linked issues, search code across your organization and check out a library the PR bumps. A cross-repo
gate allows a read only when its text can't reach a wider audience than it already has. The repository under review
is always readable. Another repository is readable only when it is public, or when it has the same owner and the
repository under review is private. A visibility GitHub won't state counts as not public. So a public PR can't pull a
private library or ticket into its review. Inside one owner, pickthree treats private repositories as one audience:
the review of a private repository can quote another private repository of the same owner. Linear and Jira tickets are
looked up only for a private repository.

**Posted text is neutralized.** Every posted body is redacted of anything that looks like a secret (tokens, keys,
JWTs, credentials in URLs and the like). `@` mentions are broken, so a review notifies nobody. Markup is escaped, and
text that looks like pickthree's own hidden markers is defanged.

**Comments can't forge pickthree's memory.** Pickthree remembers what it already posted through hidden markers in
its comments. It trusts a marker only in a comment written by the account it posts as: `github-actions[bot]`, or the
posting token's own login. A marker in anyone else's comment, or one quoted from the PR's code, is ignored. A
commenter can't hide a finding or fake an earlier review that way.

**Only people with write access can talk to it.** With the README's comment triggers, a PR comment runs pickthree
only when its author is the repository's owner, a member or a collaborator, and not a bot; pickthree checks again
when it reads the comment. Anyone else's comment is ignored, with no answer, so a stranger can't spend your API key
or steer a review. A question or a reply reaches one answer session only, fenced as data and cut at 4,000 characters,
read-only over the PR's code; no review session sees it. That session can dismiss one of pickthree's findings only
when the code it read shows the finding does not hold. The one exception is `@pickthreehq focus <text>`: up to 500
characters of its text become that review's focus, which, like `--focus`, only the finder sees, never the audit, so a
focus can't soften the check on what it found. On a PR conversation comment GitHub gives the job your secrets even on
a fork's PR: pickthree only reads that PR's code, never runs it, and the job checks out the PR's head as it is when
the job starts, which the fork's author can still move, so add no step that builds or runs it. A reply on a review
thread of a fork's PR gets no secrets, and the action skips it.

**Cost is capped.** In CI one cap bounds the whole run, `budget.maxRunUsd` in the base branch's config (default
$150). Once a run reaches it, sessions that haven't started are skipped, running ones are asked to submit what they
have, and the run posts what it has with a notice. Every session also has a turn limit, the findings caps have upper
bounds, and the README's workflow sets `concurrency` (a new push, or `@pickthreehq stop`, cancels the review under way) and `timeout-minutes`.

## Approvals

Pickthree approves a PR when a review finds nothing new and none of its own earlier threads is still open. It can do
that only if you turn on *Settings → Actions → General → Allow GitHub Actions to create and approve pull requests*.
Otherwise it leaves the same note as a comment. A later review with findings dismisses its approval.

An approval means the model found no problem. It does not mean the PR is safe, and a crafted PR can aim for exactly
that outcome. Where PRs come from people you don't fully trust, don't let `github-actions[bot]`'s approval alone
satisfy a required review in branch protection.

## Fork PRs and workflow triggers

- **Use `pull_request`, never `pull_request_target`.** Under `pull_request`, GitHub gives a fork PR no secrets, so
  `anthropic-api-key` is empty and the action skips the PR with a notice and a green job. `pull_request_target` runs
  a fork's PR with your secrets and a write token. Pickthree hands the PR's files to its model sessions, so a fork
  could then put text into a review that holds your API key and can post as `github-actions[bot]`.
- A fork PR on a read-only token is skipped as well.

## Supply chain

Everything the action installs is pinned and verified before it runs:

- **pickthree.** The release tarball is checked against its SHA-256 in `releases.sha256`, committed in the action
  repository at the same commit as the release tag. A version that isn't listed there fails the job.
- **The Claude Agent SDK.** Installed with `npm ci --ignore-scripts` from the release's lockfile, so npm checks the
  integrity of every package and runs no install scripts.
- **Claude Code.** A pinned version, downloaded as a binary and checked against a SHA-256 per platform recorded in
  `action.yml`. The action doesn't use Claude Code's install script, which always installs the latest build.
- **Third-party actions** are pinned to commit SHAs.

Pin `pickthreehq/pickthree-action@pickthree-v<version>` to stay on one release. `@v2` follows the newest stable 2.x
release.

## Limits worth knowing

- The model reads your code and the PR's text. If the PR can mislead the model, it can change what the review says.
  It can't change what the review is allowed to do.
- Redaction matches patterns. It catches common secret shapes, not every possible one.
- On a self-hosted runner, the runner's own network access and local files are yours to secure. Pickthree's limits
  apply to its model sessions, not to the rest of the job.

Setup and troubleshooting: [prerequisites](https://github.com/pickthreehq/pickthree-action/blob/main/docs/prerequisites.md).
