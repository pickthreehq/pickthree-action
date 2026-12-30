# Prerequisites

What `pickthree review` needs, how preflight checks it, and the fix for each problem. Preflight runs before any
review work and stops the run (exit 1, `stopping before any review work; see …`) on a problem.

The release the action installs is the Public build: its one command is `pickthree review`. Notes marked _Internal
build_ are about the operator's own build, which also has `pickthree doctor`: it shows every check at once, with its
fix.

## Runtime

- **Node 24 or newer.** Fix: install Node 24 (https://nodejs.org).
- **The Claude Agent SDK** (`@anthropic-ai/claude-agent-sdk`, pinned in this repo's `devDependencies`, never
  bundled). Fix: `pnpm install` in this repo; for an installed release, `npm i -g @anthropic-ai/claude-agent-sdk`.
- **Claude Code 2.1.280 or newer.** The default LARGE model, `claude-opus-5-5`, refuses older builds, and the SDK's
  bundled build is 2.1.206. Sessions run `PICKTHREE_CLAUDE_BIN` when set, else the native install at
  `~/.local/bin/claude`, else the bundled build. Fix: install or update the native build (`claude update`, or
  https://claude.com/claude-code), or point `PICKTHREE_CLAUDE_BIN` at a new enough one. The CI action installs it.

## Model provider (your Anthropic API key)

- **Your Anthropic API key**, opted into with `PICKTHREE_ANTHROPIC_API_KEY` (in the CI action, the
  `anthropic-api-key` input). Every session gets it as `ANTHROPIC_API_KEY` and no subscription login, so a run never
  falls back to a subscription, and its costs are real API spend. A plain `ANTHROPIC_API_KEY` in the environment is
  ignored and removed from every session: only the opt-in moves a run onto the API
  ([ADR-0006](adr/0006-api-key-by-explicit-opt-in.md)).
- Preflight sends one 1-token probe with a 10 s timeout. An auth failure stops the run; a timeout only warns (the
  model pick decides).
- Fix for "the Anthropic API key was refused": check `PICKTHREE_ANTHROPIC_API_KEY` (the action's `anthropic-api-key`):
  it must be a live key with credit (https://console.anthropic.com/settings/keys).
- _Internal build_: doctor's first Model provider line names the credential a run uses and how its cost reads.
- _Internal build_: doctor also probes every configured model, on either credential: the default model and its fallbacks, the finder's,
  the audit's and the line scanner's. Only a fallback answering is a warning; no model answering is a problem.

### Operator only: the Claude subscription

Without the opt-in, sessions run on the operator's Claude subscription login, and costs are API-equivalent (what the
API would have charged).

- Fix for "the model provider login is missing or expired": run `claude` then `/login`, or set
  `CLAUDE_CODE_OAUTH_TOKEN` (`claude setup-token`). At a terminal outside CI, pickthree first tries each
  `~/.claude-<name>` profile that is still logged in (and says `using provider profile '<name>' (live session)`),
  then offers to run `claude /login` and probes once more.
- _Internal build_: `--profile <name>` uses `~/.claude-<name>` (`CLAUDE_CONFIG_DIR`) for every session. On the API key it is ignored,
  with a warning.

## Code host (GitHub)

- **A token** when there is a PR or `--post`: `GITHUB_TOKEN`, else `GH_TOKEN`, else `gh auth token`. It is read once
  at startup and removed from the environment, so no model session inherits it. The env token is only ever sent to
  github.com (or the Actions server on a GHES runner); other hosts ask `gh auth token --hostname <host>`.
  Fix for "no code-host token": `export GITHUB_TOKEN=…`, or `gh auth login`.
- **Access to the PR's repository**, tested with the token before the review:
  - 401: the token is expired or revoked. Fix: `gh auth refresh -h <host>` (or `gh auth login`), or a fresh
    `GITHUB_TOKEN`.
  - 403: if the organisation enforces SSO/SAML, authorize the token for it (`gh auth refresh -h <host>`, or
    "Configure SSO" on the token's settings page); otherwise grant it read access.
  - 404: the token cannot see the repository. Fix: check the PR URL, or grant the token access (a fine-grained token
    needs the repository selected).
- **The `gh` CLI** for a PR (a problem only when no env token stands in for it). Fix: https://cli.github.com, then
  `gh auth login`.
- **Code-host reads** when the audit is on: on a local run with a token, `GET /user` must accept it (a 401 is a
  problem). Without a token the audit simply has no cross-repo reads.
- Posting needs `contents: read` and `pull-requests: write`. A fork PR on a read-only token is skipped and logged.
  Resolving the threads of fixed findings also needs `contents: write` on an Actions job token; without it the review
  still posts and each thread left open is logged as a warning.

## Issue tracker (a warning only)

- GitHub issues use the code-host token. An issue in another repository is read only when that repository is public,
  or has the same owner and the reviewed repository is private (the PR's text is untrusted, and the token is yours).
- GitHub issues on an Actions job token need `issues: read`; without it each lookup is refused, logged as a warning
  and left out.
- Linear is optional: set `LINEAR_API_KEY` (a personal API key; read once at startup, then removed from the
  environment; the action's `linear-api-key` input). Preflight checks it with Linear's `viewer`; a refused key leaves Linear tickets out. Linear
  tickets are looked up only when the reviewed repository is private, so a public PR cannot pull them into a review.
- Jira Cloud is optional and read-only (Jira Data Center is not supported). Set `JIRA_API_TOKEN`; the rest depends on
  the token. All four variables are read once at startup, then removed from the environment.

  | Token | Also set |
  |---|---|
  | An Atlassian API token (without scopes) | `JIRA_EMAIL`, its account, and `JIRA_SITE`, `https://<your-site>.atlassian.net`. The action's inputs are `jira-api-token`, `jira-email` and `jira-site` |
  | An API token with scopes (`read:jira-work`) | `JIRA_EMAIL`, `JIRA_CLOUD_ID` (the site's Atlassian cloud id) and `JIRA_SITE`. The action has no input for the cloud id: set `JIRA_CLOUD_ID` in the job's `env` |
  | An OAuth access token (`read:jira-work`) | `JIRA_CLOUD_ID`, and no `JIRA_EMAIL`. Without `JIRA_SITE`, bare keys are read but links to the site are not |

  Preflight checks that the account can see a Jira project. An incomplete or refused credential leaves Jira tickets out.
  Like Linear's, they are looked up only when the reviewed repository is private.
- With both Linear and Jira set, a link names its tracker. A bare key such as `ABC-123` is looked up in Linear, then in
  Jira only when Linear has no such ticket. If Linear can't be reached the key is left out, because Jira's `ABC-123` could be another
  ticket.
- A ticket the PR names with a closing keyword (`Fixes ABC-1`) must exist in GitHub or Linear, or the run fails. Jira
  gives the same answer for a ticket that doesn't exist and one the account can't see, so there it is only a warning.
- `--quick` and `PICKTHREE_NO_ENRICH=1` skip the tracker check (and all ticket lookups).

## Network and TLS

- _Internal build_: doctor does an 8 s TLS handshake to the code host's API (`api.github.com` or your GHES host), `api.anthropic.com`,
  `api.linear.app` when a Linear key is set, and your Jira site (or `api.atlassian.com` with a cloud id) when a Jira
  credential is set. It records each issuer chain.
- `NODE_TLS_REJECT_UNAUTHORIZED=0` turns TLS verification off: unset it.
- Behind an intercepting corporate proxy (Zscaler, Netskope, Palo Alto Networks, Fortinet/FortiGate, Cisco Umbrella,
  Symantec/Blue Coat, Forcepoint, Sophos, mitmproxy, Charles Proxy, Fiddler), export the proxy's root CA to a PEM
  file and set `NODE_EXTRA_CA_CERTS=<file>`. Never disable verification. The Internal build's doctor names the proxy's CA when its chain is
  not trusted, notes it when it is (`trusted via NODE_EXTRA_CA_CERTS`), and warns when `NODE_EXTRA_CA_CERTS` points
  at a missing file.
- `PICKTHREE_NO_NETWORK=1` turns off every network use beyond the model and the PR itself (cross-repo reads and the
  dependency-freshness web search).

## Tracing

None to set up: the tracer is a strict no-op (no keys, no provider, no network). Each Run Result carries the usage
event (`usageEvent`) and the per-phase spans (`phases`), redacted.

## Releases and upgrades

- The action installs the release its `version` input (or its ref) names, checked against `releases.sha256`. The
  Public build has no update check and no self-upgrade.
- _Internal build_: a release carries only the Public build, so the Internal build never installs one over itself: it is
  updated from source (`git pull`, then `pnpm build`). Run from the source tree it is a dev build, which skips both
  steps below; anywhere else, the install below is refused and the current install stays as it is. An install of a
  release from before the Public build upgrades to the Public build; for every command, `pnpm run install:cli` from a
  checkout instead.
- _Internal build_: `pickthree doctor` installs the latest release first (unless `--no-upgrade`, or a dev build): it downloads
  `pickthree-<semver>.tgz` with `gh release download pickthree-v<semver> -R pickthreehq/pickthree-action`, checks its
  SHA-256 against `releases.sha256` at that tag (a mismatch, a missing line or an unreadable file refuses the upgrade
  and leaves the current install as it is), extracts it into `~/.local/share/pickthree/<semver>/`, repoints `~/.local/bin/pickthree`, removes stray npm, pnpm or brew copies,
  checks what PATH resolves and re-runs itself with `--no-upgrade`.
- _Internal build_: other commands check for a newer release first (a 5 s timeout and a 1 h cache in
  `~/.cache/pickthree/update-check.json`; skipped in CI, for a dev build and with `PICKTHREE_NO_UPDATE_CHECK=1`).
  At a terminal they offer to upgrade (the same checked install) and re-run the command on the new build; elsewhere
  they print one line.
- A PATH that still resolves an older pickthree after an upgrade is named; put `~/.local/bin` first on PATH.

## Environment variables beyond the standard ones

`PICKTHREE_CLAUDE_BIN` (the Claude Code executable), `PICKTHREE_AUDIT_SESSIONS` (live audit sessions, default 12),
`PICKTHREE_COMPLETION_SESSIONS` (pooled one-turn sessions, default 12), and the spec's `PICKTHREE_NO_UPDATE_CHECK`,
`NO_ENRICH`, `NO_SUPPRESS`, `NO_RESOLVE`, `NO_NETWORK`, `NO_SUMMARY_JUDGE`, `TRIGGER`, `CONTEXT_WINDOW`, `MAX_RUN_USD`, the sharding knobs and the
`LINE_SCANNER_*` knobs. The README describes each.
