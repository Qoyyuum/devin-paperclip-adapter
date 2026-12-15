# devin-cli-adapter

[![CI](https://github.com/Qoyyuum/devin-paperclip-adapter/actions/workflows/ci.yml/badge.svg)](https://github.com/Qoyyuum/devin-paperclip-adapter/actions/workflows/ci.yml)

A [Paperclip](https://paperclip.ing) **external adapter** that runs the
[Devin CLI](https://docs.devin.ai) as a local process, so a Paperclip company
can hire Devin as an agent. It is designed around the free SWE-2 models
(`swe-2-high` is the default) but works with any model the operator's Devin
account can see in `devin models list`.

## How it works

Each Paperclip heartbeat runs one Devin turn:

```
heartbeat -> devin -p --prompt-file <tmp> --model <m> --permission-mode <m> [--sandbox] [-r <sessionId>]
```

- The Devin CLI runs non-interactively (`-p`) in the agent's working directory.
- After the run, the adapter discovers the session id via
  `devin list --format json` and stores it in Paperclip `sessionParams`.
- The next heartbeat resumes the same Devin conversation with
  `-r <sessionId>` (when the cwd still matches), so the agent keeps context
  across wakes.
- If the stored session no longer exists, the adapter retries once with a
  fresh session and reports `clearSession: true`.
- All stdout is emitted as `devin.*` JSON event lines; the bundled
  `./ui-parser` renders init/status/assistant/result entries in the run
  viewer.
- An `acp` engine is also available: it drives `devin acp` over the Agent
  Client Protocol for structured thinking/tool-call/usage events in the
  transcript and session resume via `session/load`.
- On the acp engine, a retryable provider error mid-turn (Devin's
  `cognition.ai/retryable` / `errorKind: unavailable` JSON-RPC error) is
  retried in place up to 3 times (15s/30s/60s backoff) by sending a
  continuation prompt on the same session, per the error's own
  "send a message to continue retrying" instruction. If the `devin acp`
  process died, the adapter respawns it, reloads the session via
  `session/load`, and retries there. Exhausted retries report
  `retryableProviderError: true` and `providerErrorKind` in `resultJson` so
  recovery layers can distinguish retry-worthy failures.

## Prerequisites

- **Node.js >= 24.11** on the Paperclip host.
- **Devin CLI** installed on the Paperclip host (`devin` in `PATH`).
- **`devin auth login`** completed for the OS user that runs the Paperclip
  server — the adapter inherits that user's credentials.

## Setup: connect Devin to Paperclip

### 1. Install the adapter

**From an existing Paperclip instance**:

1. Login to your paperclip instance.
2. Click on your user bottom left corner and click "Settings", then "Adapters".
3. Click "Install Adapter".
4. Ensure that the "npm package" option is selected.
5. Enter the package name "devin-cli-adapter".
6. Optionally enter "latest" or whichever version you want or leave it empty.
7. Click "Install".

**From npm** (recommended):

```http
POST /api/adapters/install
{ "packageName": "devin-cli-adapter", "version": "1.0.3" }
```

Or pick `devin-cli-adapter` from the Adapter Manager UI if your
Paperclip instance browses the registry.

**From a local checkout** (development / unpublished):

```bash
git clone https://github.com/Qoyyuum/devin-paperclip-adapter.git && cd devin-paperclip-adapter
npm install && npm run build
```

```http
POST /api/adapters/install
{ "packageName": "/absolute/path/to/devin-paperclip-adapter", "isLocalPath": true }
```

Paperclip imports `dist/index.js`, so build first for local installs.


### 2. Register the adapter type

The package self-describes as adapter type **`devin_local`**. After install it
appears in the adapter list; the bundled config schema
(`getConfigSchema`) drives the agent-config form in the UI.

### 3. Verify the environment

Run the adapter's environment test (UI "Test environment" button, or the
adapter test endpoint). It checks, in order:

| Check | What it verifies |
|---|---|
| execution target | local host only — remote/SSH targets are rejected |
| `cwd` | configured working directory is absolute (missing dirs are OK — created on first run) |
| `devin version` | the CLI is resolvable in `PATH` |
| `devin auth status` | the CLI is logged in |
| ACP hello probe | `devin acp` initialize handshake (acp engine only) |
| skills home | `~/.agents/skills` parent is reachable (created on first run) |

Fix any `error`-level checks before hiring an agent on this adapter.

### 4. Hire a Devin agent

Create an agent with adapter `devin_local` and set the fields below. The
minimal viable config is just `model`; everything else has defaults.

## Agent configuration

| Field | Default | Notes |
|---|---|---|
| `command` | `devin` | CLI binary name or absolute path |
| `cwd` | Paperclip workspace | Absolute working directory for the Devin session |
| `model` | `swe-2-high` | Any id from `devin models list` |
| `engine` | `cli` | `cli` = `devin -p` one-shot per heartbeat; `acp` = `devin acp` structured session |
| `acpMode` | derived | Devin ACP session mode id (`ask`, `plan`, `smart`, `accept-edits`, `bypass`). Defaults to a mapping from `permissionMode`; acp engine only |
| `permissionMode` | `dangerous` (`autonomous` when `sandbox` is on) | `auto` / `accept-edits` / `smart` / `dangerous` / `autonomous` |
| `sandbox` | `false` | bwrap/seatbelt exec sandbox; forces the `autonomous` permission mode. `--sandbox` on the cli engine, `DEVIN_SANDBOX` env on the acp engine |
| `instructionsFilePath` | — | File prepended to the run prompt |
| `promptTemplate` | built-in | `{{agentId}}`, `{{runId}}`, `{{context.*}}` vars |
| `timeoutSec` | `0` | Hard turn timeout (0 = unlimited) |
| `graceSec` | `20` | Grace period before force-kill |
| `extraArgs` | `[]` | Extra CLI args appended to the invocation |
| `env` | `{}` | Extra env vars for the Devin process |

Every run is non-interactive (`-p`), so Devin auto-rejects any tool call that
requires confirmation — there is no one at the terminal to approve it. Modes
that can require confirmation (`auto`, `accept-edits`, `smart`) therefore
leave the agent able to produce text but unable to act, which is why
`dangerous` is the default. `dangerous` auto-approves every tool call
including arbitrary shell commands — use it only on trusted, isolated hosts.
`autonomous` carries the same approve-everything posture with exec sandboxed
at the OS level; it requires sandboxing, and requesting a sandbox forces it.
The `acp` engine applies the same isolation via `DEVIN_SANDBOX` in the Devin
process env (`devin acp` has no `--sandbox` flag); Devin refuses to start
rather than run unsandboxed when the host can't provide it.

## Behavior notes

- **Local only.** Remote/SSH execution targets are rejected; Devin runs on the
  Paperclip host under the server's OS user and credentials.
- **Skills.** Desired Paperclip skills are symlinked into `~/.agents/skills`
  (a directory Devin scans globally) on each run; stale Paperclip-managed
  links are removed. The agent's cwd is never touched. On Windows, directory
  junctions are used so no elevated privileges are needed.
- **Env injection.** `PAPERCLIP_API_URL`, `PAPERCLIP_API_KEY` (the run-scoped
  token), `PAPERCLIP_RUN_ID`, `PAPERCLIP_TASK_ID`, wake/approval vars and
  workspace vars are injected so Devin can call the Paperclip API from its
  shell.
- **Billing** is reported as `subscription` (account-backed; free-tier models
  report no per-run cost).
- **Failure recovery.** Each heartbeat is one resumable Devin turn, so failed
  and timed-out turns report `conversationContinuation: "continue_conversation_v1"`
  in `resultJson`. Paperclip then treats them like its built-in CLI adapters:
  bounded retries and "send a new message" continue the conversation instead
  of parking the issue behind an execution-reconciliation hold.
- **Lost runs (`process_lost`).** If the Paperclip server dies mid-run, the
  adapter never returns, so it cannot report that policy. Paperclip
  (<= 2026.1106.0) only infers it for built-in adapter types and blocks the
  issue until a board operator reconciles it. The bundled
  `devin-paperclip-recover` CLI performs the reconciliation:

  ```console
  $ export PAPERCLIP_API_URL=http://localhost:3100 PAPERCLIP_API_KEY=<board-api-key>
  $ devin-paperclip-recover list <issueId>            # show the open hold + run id
  $ devin-paperclip-recover resolve <issueId> \
      --action-outcome not_performed \
      --outcome-evidence "Server restarted; devin processes were gone."
  ```

  The key can be omitted against a loopback API base in Paperclip's default
  `local_trusted` mode; remote API bases require a key and `https://`. Use
  `--outcome-evidence=<text>` for text that starts with a dash.

  `resolve` posts `outcome: "restored"`, `sourceIssueStatus: "todo"`, and an
  `executionReconciliation` decision (run id taken from the hold's evidence)
  to `POST /api/issues/{issueId}/recovery-actions/resolve`. Add `--dry-run`
  to print the payload first. The assignee is then woken on a fresh Devin
  session (Paperclip forces a new session for reconciled runs, so the lost
  session is not resumed). From a source checkout, run
  `node dist/bin/devin-paperclip-recover.js` instead.

## Package layout

| Export | Contents |
|---|---|
| `devin-cli-adapter` | adapter metadata (`type`, `label`, `models`, `agentConfigurationDoc`) and `createServerAdapter` |
| `devin-cli-adapter/server` | server-side adapter module: `execute`, `testEnvironment`, `sessionCodec`, `listDevinModels` |
| `devin-cli-adapter/ui-parser` | browser-safe transcript parser for `devin.*` event lines |

Every export ships TypeScript declarations (`.d.ts`) generated by `tsc`, so
consumers get full typing under `NodeNext`/`bundler` resolution.

## Development

```bash
npm install
npm run typecheck
npm run build
npm test
```

Iterate locally with `POST /api/adapters/devin_local/reload` after rebuilds.

## Publishing

### npm

Releases are published by GitHub Actions
(`.github/workflows/publish.yml`) via npm **trusted publishing** (OIDC —
no npm token is stored) with **staged publishing**. Publishing a GitHub
release whose tag matches `package.json` `version` (e.g. tag `v1.0.1` for
version `1.0.1`) triggers the workflow; a tag/version mismatch fails the
run.

The workflow runs `npm stage publish`, which uploads the tarball to npm's
staging area without making it public. To ship it, a maintainer reviews
and approves with 2FA — either on npmjs.com (**Staged Packages** tab) or
from the CLI:

```bash
npm stage list                    # find the stage id
npm stage view <stage-id>         # inspect metadata
npm stage download <stage-id>     # inspect the tarball itself
npm stage approve <stage-id>      # publish it (prompts for 2FA)
```

One-time setup on npmjs.com under the package's **Settings → Trusted
Publisher**:

| Field | Value |
|---|---|
| Provider | GitHub Actions |
| Organization or user | `Qoyyuum` |
| Repository | `devin-paperclip-adapter` |
| Workflow filename | `publish.yml` |
| Allowed actions | leave the stage-only default (`npm stage publish`) |

Manual publishing still works as a fallback:

```bash
npm login          # once
npm publish        # prepublishOnly runs clean -> build -> test -> typecheck
```

`prepublishOnly` guarantees the tarball always contains freshly compiled
`dist/` output and generated `.d.ts` stubs — it runs in the workflow too.

### JSR (jsr.io)

Published as **`@paperclip/devin-cli-adapter`**, matching the npm name
`devin-cli-adapter` (JSR's 20-character package-name limit is why the
name isn't `devin-paperclip-adapter`). JSR publishes the TypeScript
source directly, so consumers get types automatically.

The same release workflow (`.github/workflows/publish.yml`) publishes to
JSR via OIDC in a `publish-jsr` job — no token needed, and it produces a
provenance attestation. It verifies the release tag against `jsr.json`
`version` (kept in sync with `package.json`).

One-time setup on jsr.io:

1. Create the `@paperclip` scope at jsr.io/new.
2. Create the `devin-cli-adapter` package in that scope.
3. In the package's **Settings**, link the GitHub repository
   `Qoyyuum/devin-paperclip-adapter` — this is what authorizes the
   workflow's OIDC publishes.

Manual publishing still works as a fallback:

```bash
npx jsr publish          # publishes jsr.json version if not already on JSR
npx jsr publish --dry-run # verify the package meets all JSR rules first
```

npm dependencies are declared in the `imports` map of `jsr.json`.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `devin_not_found` check fails | `devin` not in `PATH` for the Paperclip server's OS user — set `command` to an absolute path |
| `devin_auth_missing` | run `devin auth login` as the same OS user that runs Paperclip |
| Run fails with unknown model | model id isn't available to the account — check `devin models list` |
| Session doesn't resume | `cwd` changed between runs, or the stored session expired — the adapter retries once with a fresh session and reports `clearSession` |
| `provider-retry` events then a failed run (acp engine) | Devin's model backend was unavailable — the adapter already retried in-session up to 3 times; `retryableProviderError: true` in `resultJson` marks it retry-worthy |
| Agent stuck in `verifying` | rerun the environment test; any `error`-level check blocks hiring |
