# Provable-Games/.github

Org defaults and **shared CI workflows** for Provable-Games repositories.

> **Reusable workflows can't self-trigger.** Each caller repo keeps a thin
> stub with the real `on:` trigger + a `uses:` line. To run a shared workflow
> across all/new repos with no per-repo file, enforce it via an org
> **Repository Ruleset** ("require workflows to pass before merging") instead.

## Reusable npm publish

[`.github/workflows/publish-npm.yml`](.github/workflows/publish-npm.yml) builds
and publishes an npm package (bun install + typecheck + build + `npm publish`).

Caller `.github/workflows/publish.yml`:

```yaml
name: Publish to npm
on:
  release:
    types: [published]
  workflow_dispatch:
jobs:
  publish:
    uses: Provable-Games/.github/.github/workflows/publish-npm.yml@v1
    secrets: inherit
```

Requires the `NPM_TOKEN` secret. Inputs (all optional): `bun_version`,
`node_version`, `registry_url`, `access` (default `public`), `run_typecheck`.
Only needs the read-only default token, so no caller `permissions` block.

## Reusable code review

[`.github/workflows/code-review.yml`](.github/workflows/code-review.yml) runs
matrixed Claude + Codex reviews on pull requests. All generic logic lives here
(matrix build, prompt assembly, comment publishing, claude transcript
extraction). Each repo supplies only its own
review config and prompts.

### Adopt it in a repo

1. Add a thin caller workflow `.github/workflows/pr-review.yml`:

   ```yaml
   name: PR Review
   on:
     pull_request:
       # edited: re-review a corrected title, body or base.
       types: [opened, synchronize, reopened, ready_for_review, edited]
   # Optional: the shared workflow also cancels its own previous review of the PR. If you
   # keep a group of your own, keep cancel-in-progress: true; a queuing group delays that.
   concurrency:
     group: pr-review-${{ github.event.pull_request.number }}
     cancel-in-progress: true
   jobs:
     review:
       uses: Provable-Games/.github/.github/workflows/code-review.yml@v1
       # A called workflow's job permissions can't exceed the caller's.
       permissions:
         contents: read
         issues: write
         pull-requests: write
         id-token: write
       secrets:
         CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
         CODEX_AUTH_DOT_JSON: ${{ secrets.CODEX_AUTH_DOT_JSON }}
   ```

   The Claude job requests `id-token: write`, and a called workflow's
   permissions can't exceed the caller's, so grant all four. `edited` reruns
   the reviews when the title, body or base changes; closed PRs are skipped.

   Optional inputs: `config_path` (default `.github/review-agents.json`),
   `enable_claude` / `enable_codex` (default `true`),
   `block_on_severity` (default `false`), and `setup_script` (default empty):
   a script in your repo, run after checkout and before each review, that
   installs tools reviewers may need for targeted checks, such as Scarb or
   pnpm. It runs in its own step with a 2-minute limit, so add any install
   directory to the path for the review step with
   `echo "$dir" >> "$GITHUB_PATH"`. The base branch's copy of the script runs
   (from a temporary path, so don't rely on `$0`), from the repository root of
   the PR checkout, so any helper it calls is the PR's version. A PR that
   changes the script is set up with the base branch's version; a PR that adds
   it skips setup with a warning. The
   checkout keeps no git credential, so a script that fetches from a private
   origin must authenticate that fetch itself.

   **`block_on_severity`** turns review into a merge gate: the review job
   fails when a reviewer reports a `### [CRITICAL]` or `### [HIGH]` finding
   heading (outside fenced code; a quoted severity doesn't count). Off by
   default — reviews are advisory unless a repo opts in:

   Add a `with:` block to the caller job above:

   ```yaml
       with:
         block_on_severity: true
   ```

   The review comment is posted either way, so a blocking finding is always
   visible before the job goes red. The gate fails closed: a reply of
   `Review incomplete: <reason>`, an empty or missing reply, a reply with an
   unclosed code fence, or one that is neither exactly `lgtm` nor findings also
   fails the job. Code fences are matched as in CommonMark: a fence closes only
   on the same character, at least as long, and a backtick line with more
   backticks after the run is inline code, not a fence. Advisory callers
   (without `block_on_severity`) are unaffected.

2. Add `.github/review-agents.json` describing what to review:

   ```json
   {
     "agents": [
       {
         "agent_id": "sdk",
         "agent_name": "SDK Reviewer",
         "prompt_file": ".github/prompts/sdk-review.md",
         "diff_paths": ["src/", "tests/", "package.json"]
       }
     ]
   }
   ```

   An agent runs only when the PR touches one of its `diff_paths`. Add more
   agents for different areas (each gets its own scoped prompt + PR comment).
   Every completed reviewer run posts a new comment, titled
   `{model}-{effort} Code Review: [<short SHA>](<reviewed commit URL>)`.

   `diff_paths` and `exclude_paths` are matched as **literal path prefixes,
   not globs**: `"packages/"` matches `packages/foo/bar.cairo`, and
   `"package.json"` matches only that file. Do not write `"src/**"` — `**` is
   not special here, so the entry would match nothing. Use `"."` (or `""`) for
   a repo-root catch-all that matches every changed file.

   Optional **`exclude_paths`** narrows an agent to "matched by `diff_paths`
   but not under these paths" — useful for a catch-all `general` agent that
   reviews everything *except* the app dirs:

   ```json
   {
     "agent_id": "general",
     "agent_name": "General Reviewer",
     "prompt_file": ".github/prompts/general.md",
     "diff_paths": ["."],
     "exclude_paths": ["contracts/", "client/", "indexer/", "api/"]
   }
   ```

3. Add the prompt file(s) referenced above (`.github/prompts/sdk-review.md`),
   containing the review criteria for that scope. `prompt_file` must start
   with `.github/prompts/` (no leading `./`), contain no `.`, `..` or empty
   segment and no control character, and name a regular file, not a symlink.
   Otherwise the review fails with an error naming the agent. Only agents the
   PR selects are checked.

   **The config and prompts are read from the PR's base commit**, not from the
   PR, so a PR cannot rewrite its own reviewer's instructions. A PR that adds
   or changes an agent or a prompt is reviewed with the base branch's versions.
   Once it merges, its changes apply to any review run whose base commit
   includes them, which can include later pushes to PRs that are already open.
   A PR that adds `review-agents.json` for the first time gets a warning and no
   review, or fails under `block_on_severity`, which fails closed. A PR that
   removes it, or turns it into a symlink or directory, warns, or fails under
   `block_on_severity`. Fork PRs are never reviewed, so for them both cases only
   warn. A PR that adds a new agent is different: its scope is unreviewed until
   the agent merges, and if no agent on the base branch matches the PR's files,
   both reviewers skip without a warning, even under `block_on_severity`. Keep a
   catch-all agent if that matters. A config or
   selected prompt that exists on the base branch but is a symlink, directory
   or invalid path fails the whole review, not just that agent.

### Review output format

Every review uses one org-wide format, which this workflow appends after the
repository prompt, so caller prompts hold review criteria only and define no
output format of their own. A clean review is exactly `lgtm`. Otherwise each
finding is:

```
### [SEVERITY] path/to/file.ext:LINE — what is wrong
**Likelihood:** Likely|Possible|Rare · **Effort:** Small|Medium|Large · **Do:** This PR|Follow-up · **Origin:** Introduced|Exposed|Pre-existing · **Evidence:** Verified|Inferred

- **Trigger:** what causes it.
- **Impact:** what breaks, for whom.
- **Fix:** the concrete change.
```

A review with findings ends with `**Complexity:** Low|Medium|High — why`.
`Do` says whether to fix it in this PR or in a follow-up issue or PR. Beyond
the repository's own criteria, every review checks that tests cover edge and
extreme cases, reports only significant simplifications, flags a PR
description that doesn't match the diff, and for smart contracts looks for
significant gas and CASM-size savings. A review
that cannot run because review material is missing replies
`Review incomplete: <reason>`. The full contract, with the severity,
likelihood, effort and `Do` definitions, is
[`.github/prompts/review-instructions.md`](.github/prompts/review-instructions.md),
which both reviewers get after the repository prompt.

### Secrets (org-level)

- `CLAUDE_CODE_OAUTH_TOKEN` — for the Claude reviewer.
- `CODEX_AUTH_DOT_JSON` — `~/.codex/auth.json` contents for the Codex reviewer.

The caller passes these two by name, as in the example above, rather than
`secrets: inherit`.

Reviews are **skipped on fork PRs** (secrets aren't available to forks, so a
review would just fail/post empty). Same-repo and same-org branch PRs run
normally.

### Reviewer access and runners

Reviewers have full tool access so they can investigate: Claude Code runs with
`Bash,Read,Edit,Write,Glob,Grep,Agent` under `--permission-mode dontAsk`, and
Codex runs without its sandbox. They read any file for context, inspect history
and run targeted commands or single tests; CI runs the full checks, so they
don't rerun them. The caller repo's `CLAUDE.md`, settings, hooks and MCP servers
are not loaded. The accepted risk is that a write-access author can reach a
review credential; the response is to revoke and rotate it.

What limits that exposure:

- The agents config, prompts and setup script come from the base commit (see
  above), so a PR can't swap the reviewer's instructions or point a prompt at
  another file.
- The Codex session is written to `~/.codex/auth.json` just before the review
  step and removed after it, whatever the outcome. The secret is in the
  environment of the inject step only.
- Checkouts don't persist a git credential. The Claude action still writes the
  job token into the origin URL for its own use, and strips the OIDC request
  variables from Claude's environment.

What it doesn't stop: the PR's own diff, files and code still reach a reviewer
that holds a credential and can run commands, so prompt injection in the PR,
or a reviewer running the PR's code, can still read the Codex session, or the
Claude token and job token from the Claude process's environment. Claude
Code's subprocess environment scrub would hide those, but it requires
bubblewrap, which slim lacks: with the scrub on, Claude Code refuses to start. And on `pull_request` the caller stub itself comes from the PR,
so a write-access author can edit it to send the secrets anywhere without
involving the reviewer at all.

Both reviewers run on `ubuntu-slim` with a 15-minute job limit: reviews mostly
wait on the model API. Slim's container cannot run Codex's sandbox, which is why
Codex runs without it.

### Reviewer models and effort

Model and effort come from org Actions variables, and both CLIs install at
their latest release, so upgrading every caller's reviewers is one variable
change. The Claude Code Action's moving `v1` tag installs its own current
Claude Code.

| Variable | Required | Purpose |
|---|---|---|
| `CLAUDE_REVIEW_MODEL`, `CLAUDE_REVIEW_EFFORT` | for Claude | `--model` and `--effort` |
| `CODEX_REVIEW_MODEL`, `CODEX_REVIEW_EFFORT` | for Codex | `model` and `model_reasoning_effort` |
| `CODEX_CLI_VERSION` | no | `@openai/codex` version, default `latest` |
| `CODEX_REVIEW_TIMEOUT_SECONDS` | no | Timeout for each Codex review, capped by the 10-minute review step |

A reviewer whose model or effort variable is empty fails with an error rather
than falling back to a stale default. If that happens, give the repository
access to the org variables.

### Versioning

Callers pin to a tag (`@v1`). Cut a new tag when the workflow changes; move
`v1` forward for backward-compatible updates.
