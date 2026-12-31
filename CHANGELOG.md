# Changelog

All notable changes to **claudebox** (formerly `docker-claude-code`).

Format roughly follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [v2.8.12], 2026-12-31: build on aicodebox v0.19.0

- Builds on aicodebox v0.19.0, pinned by tag and digest.
- Fixes a workspace that stayed busy until a restart and answered every request with `409 workspace busy, retry later`. A streamed OpenAI request whose client disconnected before the response started kept the workspace lock. The lock is now released whenever the response ends.
- **Behavior change:** a run whose caller sets no timeout now stops after two hours with exit code 124, in every mode. It used to wait for Claude Code to exit. Set `AICODEBOX_RUN_TIMEOUT_SECONDS` to change the limit, or `0` for none. API mode refuses to start when the value is not a non-negative whole number of seconds.
- `AICODEBOX_LOG_AGENT_OUTPUT=1` logs Claude Code's full text, stdout and stderr at WARNING for each schema attempt whose output did not parse as JSON. It is off by default because the output can contain anything the agent read or wrote.

## [v2.8.11], 2026-12-18: update Claude Code to 2.1.353

- Both image variants install Claude Code 2.1.353 on first start. To update an existing container, run `claudebox --update` or recreate the container with the new image.

## [v2.8.10], 2026-11-27: limit the agent skill to using a running claudebox

- The agent skill now covers only using a claudebox that is already installed and running: the `claudebox` command, the HTTP, OpenAI-compatible and MCP endpoints, Telegram and cron. Installer steps, wrapper internals and server setup are out of the skill and stay in the [documentation](https://psyb0t.github.io/docker-claudebox/) and the README. `references/setup.md` is removed.
- The skill's safety notes are stated once: deleting files or sessions has no undo, which hosts receive data, permission prompts are bypassed so the container is not a sandbox, and an unset API or MCP token means no authentication.
- The ClawHub publish job no longer sets `pin_source_urls`.
- Rule AGT1 now says the skill covers use of the running tool and links the docs for setup. Rule SEC1 leaves the host networking and Docker socket details to the docs.

## [v2.8.9], 2026-11-27: move the docs to Docusaurus and tighten the agent skill

- The documentation site is built with Docusaurus instead of Jekyll, from the same pages at the same addresses. `make docs` builds it in a pinned Node container and fails on a broken link or anchor, and a new `docs.yml` workflow publishes it to GitHub Pages. `docs/_config.yml`, `docs/_sass/` and `docs/llms.txt` are gone, and `llms.txt` now lives in `website/static/`.
- The agent skill now lists the network hosts, shell commands and files it uses. It says the wrapper uses host networking and always mounts the Docker socket, names the hosts your data goes to, and warns that deleting a file or a session has no undo, so it should only touch what the task created and only when you asked. Its install steps download the installer, read it, then run it, instead of piping it into `bash`.
- When a release is tagged, ClawHub publishing rewrites the skill's raw GitHub links to that tag, so the installer the skill links to is the released one.
- The image publish jobs set the Docker Hub repository public and sync its description explicitly.

## [v2.8.8], 2026-11-17: update Claude Code

- Updates Claude Code to 2.1.322. New containers install it on first start. An existing container keeps its installed version until it is replaced or updated with `claudebox --update`.
- Trims the contributor rules in `.agents/rules/` to the ones specific to this repository.

## [v2.8.7], 2026-11-10: fix container reuse and cron stop

- Builds on aicodebox v0.18.4, now pinned by tag and digest instead of following `latest`. That release fixes a 500 on OpenAI messages with null content, checks image-fetch redirects, rejects workspace symlinks that escape the root, makes MCP `run_prompt` take the workspace lock and retry `json_schema` runs, stops the Telegram bot on a malformed `TELEGRAM_CHAT_ID`, and prints cron `{system_datetime}` in UTC.
- A reused programmatic (`-p`) container now runs the new call's prompt and flags. It used to replay the prompt it was created with.
- `CLAUDEBOX_CRON_MODE=1 claudebox stop` stops the cron container instead of the interactive one.
- `./test.sh` builds the image again and loads only the test files that register end-to-end tests. Removes two test files for modules that v2 removed.
- Fixes the CI install-output check on a host without a cached base image. v2.8.6 never published images because that check failed, so its changes ship in this release.

## [v2.8.6], 2026-11-10: publish the documentation site

- Publishes the documentation at https://psyb0t.github.io/docker-claudebox/ and moves the reference material out of the README into it. Adds the full `CLAUDEBOX_*` to `AICODEBOX_*` alias table, the wrapper's cron shortcut and the Telegram `TELEGRAM_CHAT_ID` fallback. Documents `docker stop <name>` for cron containers, because `claudebox stop` stops the interactive container.
- Removes the "isolated" claim from the skill and plugin manifests. Workspace subpaths separate callers but are not a security boundary.
- Runs shellcheck, shfmt, ruff, pyright and the credential-free tests on every branch push, in a development image built from `Dockerfile.dev`. Formats the shell scripts with shfmt.
- Adds Buy Me a Coffee to the funding links, and commits `AGENTS.md` and the project rules in `.agents/rules/` for coding agents.

## [v2.8.5], 2026-10-22: preserve native output and refresh the shared runtime

- Refreshes the Aicodebox runtime to v0.18.2, including workspace and Docker socket identity collision fixes. Both variants continue to follow the shared `latest` and `latest-full` images.
- Silences successful first-start Claude Code installation so programmatic text, JSON, and NDJSON output stays clean. Keeps installation failure diagnostics on stderr.
- Corrects programmatic tests to accept native JSON field names and reject removed `json-verbose` output. Adds credential-free checks for malformed streams, failed commands, and wrapper passthrough to `make test`.

## [v2.8.4], 2026-10-20: fix wrapper installation and Git identity

- Keeps the installer wrapper ref aligned with the release version. Version updates synchronize package, lockfile, plugin manifest, and installer ref without committing or tagging.
- Fixes `CLAUDEBOX_FULL=0` to select minimal and rejects invalid values. Unset runtime selection preserves the installed variant.
- Applies Git name and email settings through the shared Aicodebox startup path. Existing containers need recreation to receive changed launch settings.
- Shortens the README and moves wrapper operations, GitHub Action usage, and agent integration setup into focused guides. Keeps the Docker Hub description below its size limit.
- Corrects init-hook privileges, Claude configuration paths, MCP tool and token names, and buffered OpenAI streaming behavior. Documents container reuse, installer wrapper selection, and the limits of workspace separation.
- Removes stale model-generation and tool-inventory claims; links shared tool definitions to Aicodebox instead.

## [v2.8.3], 2026-10-19: refresh Claude and shared toolchains

- Updates Claude Code to 2.1.296 and the plugin's mcp-remote bridge to 0.14.3. Pins the Python development tools and refreshes their lockfile.
- Both image variants follow Aicodebox `latest` or `latest-full`, bringing Python 3.14.8 and Node 24.21.0. The full variant includes Go 1.27.2.
- Updates the full-image environment template and excludes local environments and release receipts from build contexts.
- Default-branch pushes build both image variants and publish per-commit SHA tags. Release tags wait for that same commit's successful default-branch run, then promote its images without rebuilding and create the GitHub release from the annotated tag notes.
- Spreads scheduled issue polling across repository-specific hours.

## [v2.8.2], 2026-10-17: unpinned action example

- The README's GitHub Action example uses `psyb0t/docker-claudebox@master` instead of `@v2.6.0`, so copying it gets the current action.

## [v2.8.1], 2026-10-16: trim credentials

- The wrapper trims leading and trailing whitespace from `ANTHROPIC_API_KEY` and `CLAUDE_CODE_OAUTH_TOKEN` (and their `CLAUDEBOX_ENV_` forms). A token pasted with a stray space or newline used to break the auth file the container sources, so Claude never started and the run ended with "command not found".

## [v2.8.0], 2026-10-16: action streams Claude's work to the log

- The GitHub Action prints what Claude does while it runs: its messages as `[claude]`, each tool call as `[tool]` with the command or file, and each tool result as `[result]`, cut at 600 characters. It requests `stream-json` from claudebox and rebuilds the `result` output from the final event, so callers get the same outputs. Set `stream: false` for the previous quiet log.

## [v2.7.0], 2026-10-16: action follows the latest image

- The GitHub Action's `image` input defaults to `psyb0t/claudebox:latest`, so callers get each new minimal release without updating the action. The action no longer requires a digest; pin a tag or `name:tag@sha256:...` in `image` to freeze the version.

## [v2.6.0], 2026-10-16: GitHub Action

- Adds a composite GitHub Action at the repo root, used as `uses: psyb0t/docker-claudebox@v2.6.0`. It runs `claudebox -p` one-shot through this repo's `wrapper.sh` on the minimal image pinned by digest. It mounts `context-path` read-only at `/context` and makes `output-path` the writable workspace. It takes `prompt` or `prompt-file`, plus `anthropic-api-key` and/or `claude-code-oauth-token`, and outputs `result` and `output-path`.
- The action prepends a fixed preamble that marks `/context` as untrusted data and forbids sending it or any credential anywhere. It also starts Claude with empty job-local `~/.claude` and SSH directories and no `SSH_AUTH_SOCK`.
- The wrapper mounts the runner's Docker socket, so use the action only on ephemeral runners.
- Documented how to mount an SSH agent into the box explicitly with `CLAUDEBOX_MOUNT_*` and `CLAUDEBOX_ENV_SSH_AUTH_SOCK`. The wrapper does not forward one by default.

## [v2.5.1], 2026-10-10: README names peen

- Documentation only. The README's agent integrations section names [peen](https://github.com/psyb0t/peen) as an example of an agent that reads `.agents/skills/`.

## [v2.5.0], 2026-10-07: User init scripts and bin on PATH, working cron shortcut

- Rebuilds both variants on Aicodebox `v0.17.0`. Executables in `~/.aicodebox/bin` are on `PATH` ahead of everything else, for Claude in every mode, for init scripts, and for `docker exec` shells. `~/.aicodebox/init.d/*.sh` run once per container, after the image's own init scripts, as `aicode` with passwordless sudo. With the `claudebox` wrapper, `~/.aicodebox` is your host `~/.claude`, so these are `~/.claude/bin` and `~/.claude/init.d`. The pre-v2 promise of both is real again.
- The image's init scripts now run in every new container instead of once per mounted `~/.claude`, so each new workspace gets its trust entry and seeded `CLAUDE.md`.
- `CLAUDEBOX_CRON_MODE=1 claudebox` starts a `<name>_cron` container that actually runs cron mode. The wrapper used to pass the v1 `CLAUDEBOX_MODE_CRON` name, which the v2 entrypoint never read, so the container started and cron never turned on. The wrapper now accepts `CLAUDEBOX_CRON_MODE`, `CLAUDEBOX_MODE_CRON` and `CLAUDE_MODE_CRON` (and the matching `_FILE` names) and always passes the canonical names.
- The entrypoint maps the v1 `CLAUDEBOX_MODE_API`, `CLAUDEBOX_MODE_API_PORT`, `CLAUDEBOX_MODE_API_TOKEN`, `CLAUDEBOX_MODE_TELEGRAM`, `CLAUDEBOX_MODE_CRON` and `CLAUDEBOX_MODE_CRON_FILE` names forward, as the v2.0.0 notes promised. A canonical `CLAUDEBOX_*` name still wins.
- Adds `make test-cron-shortcut` and `make test-entrypoint-aliases`.

## [v2.4.7], 2026-09-30: Fix MCP deployment guidance and base pin

- Rebuilds both variants on the immutable, multi-architecture Aicodebox `v0.16.1` images, which include the corrected MCP endpoint behavior.
- Documents standalone MCP at `/`, API-mode MCP at `/mcp/`, the no-redirect `/mcp` compatibility path, and exact reverse-proxy Host and Origin allowlists.
- Forwards `CLAUDEBOX_MCP_MODE_ALLOWED_HOSTS` and `CLAUDEBOX_MCP_MODE_ALLOWED_ORIGINS` to the Aicodebox MCP runtime.
- Corrects wrapper, cron, Telegram, and agent setup guidance to use the canonical Aicodebox state directory and actual generated artifacts.
- Pins the installer download to this matching `v2.4.7` wrapper release instead of stale `v2.4.2` code.

## [v2.4.6], 2026-09-26: Pass reasoning effort to Claude Code

- Passes the requested effort to Claude Code as `--effort`. Telegram `/effort`, cron `effort:`, OpenAI `reasoning_effort`, `/run` `thinking`, and the MCP `run_prompt` tool were accepted before but never reached the CLI.
- `low`, `medium`, `high`, `xhigh`, and `max` pass through. `minimal` maps to `low`. `off`, `none`, or an empty value keeps Claude Code's default effort.
- Rejects any other effort value with an error instead of ignoring it. A client that sent an unsupported `reasoning_effort` value now gets an error and must send one of the accepted values or omit the field.

## [v2.4.5], 2026-09-23: Rebuild on Aicodebox v0.16.0

- Rebuilds both variants on digest-pinned Aicodebox `v0.16.0`.
- Makes the documented `stream_options.include_aicodebox_events` streaming option work. It has been documented since v2.4.2, but images before this release were built on an Aicodebox base that did not support it.

## [v2.4.4], 2026-09-23: Update the Claude Code pin

- Updates the first-run Claude Code pin to `2.1.280` for both image variants.

## [v2.4.3], 2026-09-14: Clarify wrapper and agent use

- Documents the wrapper-first path for interactive, one-shot, full-image, and
  local API or MCP runs.
- Documents nested sibling-box launches and the wrapper-managed host context.
- Makes the bundled agent skill and MCP plugin setup match the actual wrapper
  behavior, including `CLAUDEBOX_ENV_*` server settings.

## [v2.4.2], 2026-09-13: Document the installed wrapper

- Documents the installed `claudebox` command as the normal interactive and
  one-shot entry point, including authentication, session, and maintenance
  commands.
- Updates the first-run Claude Code pin to `2.1.263`.
- Rebuilds both variants on digest-pinned Aicodebox `v0.15.1`.

## [v2.4.1], 2026-09-13: Correct wrapper documentation

- Corrects host-wrapper setup and shared-settings documentation.
- Corrects the documented Node.js and Python runtime versions for the full image.
- Pins the remote installer to the matching `v2.4.1` wrapper.

## [v2.4.0], 2026-09-13: Support nested box launches

- Added managed installation into a caller-selected wrapper directory without
  replacing existing SSH keys.
- Added nested box launches with host-path propagation, sibling wrapper mounts,
  and shared `AICODEBOX_ENV_*` and `AICODEBOX_MOUNT_*` settings.
- The installer now downloads `wrapper.sh` from the matching immutable release tag.

## [v2.3.12], 2026-09-13: Share the Aicodebox full image

- Rebuilt the minimal image on digest-pinned `psyb0t/aicodebox:v0.15.0`.
- `latest-full` now starts directly from digest-pinned `aicodebox:v0.15.0-full`. It adds only the Claudebox adapter, setup, and entrypoint.
- Removed the duplicate generic toolchain build from Claudebox. Both image variants now build independently in CI.

## [v2.3.11], 2026-09-06: Refresh the base image and full toolchain

- Rebuilt on digest-pinned `psyb0t/aicodebox:v0.14.8`, which provides Node.js 24.20.0 and Python 3.14.7.
- Updated the first-run Claude Code pin to 2.1.251.
- Updated the full image to Go 1.26.7, Python 3.14.7, pyenv 2.8.4, and pinned Go development tools.
- Updated the full-image environment template and README so their documented runtimes match the image.

## [v2.3.10], 2026-09-04: Preserve complete native events in API runs

- Bumped the digest-pinned base image to `psyb0t/aicodebox:v0.14.6`, which adds the independent `eventMode` response control and the stable full-event envelope to `POST /run`.
- `eventMode: "full"` now enables Claude's partial-message, subagent-text, and hook-event stream flags. The adapter preserves every native `stream-json` record without collapsing turns or truncating tool results.
- `jsonSchema` now uses Claude Code's native `--json-schema` flag. Structured final output and full event retention can be selected independently.
- Updated API and programmatic-mode documentation and added adapter regression tests for native schema arguments, full-event arguments, reasoning and tool records, and large tool results.
- Fixed `make test-unit` to run through the locked `uv` environment so the inherited aicodebox package is available during test collection.
- Added `make pkg-lock` and refreshed the lockfile against aicodebox v0.14.6.

## [v2.3.9] — 2026-08-13 — Rebuilt on the current aicodebox base; one-command version bumping

Base image refresh plus release-tooling. No claudebox behaviour changed.

- Base image bumped to `psyb0t/aicodebox:v0.14.5`, which fixes the API-mode container restart-looping while an agent request runs — the agent subprocess is now spawned in its own session/process group, so a signal it (or a tool it spawned) delivers no longer reaches the uvicorn PID 1. The fix is inherited from the base; claudebox itself is unchanged.
- Added `make version V=X.Y.Z`, which sets the version in every place it lives (`claudebox/pyproject.toml`, `claudebox/uv.lock`, `.agents/.codex-plugin/plugin.json`), commits, and tags in one command. `make version` with no argument still prints the current version.
- Realigned the packaged version metadata with the release tag: `claudebox/pyproject.toml` and `claudebox/uv.lock` had drifted behind the tagged releases (they were still on `2.0.x`) because the published image is tagged from the git tag, not from `pyproject.toml`. `make version` brings them back in step, and future releases keep them in step by construction.

## [v2.3.8] — 2026-08-09 — MCP mode was shipped but never documented

Documentation only. No image, wrapper, or entrypoint behaviour changed.

- Every other mode had a page under `docs/modes/`; MCP had none. The README mentioned MCP only as an endpoint reachable *inside* API mode, so the standalone mode — the one that coexists with telegram, cron or interactive — was undocumented, along with its own port and its own token. `docs/modes/mcp.md` now covers it, and the README's mode list links to it.
- The page states two things the entrypoint does that are easy to assume wrong: `CLAUDEBOX_MCP_MODE_TOKEN` has **no** fallback to `CLAUDEBOX_API_MODE_TOKEN`, and an **empty token disables auth entirely** rather than denying access — on a surface whose `run_prompt` tool executes code. Both are read off `aicodebox/modes/api/mcp_server.py`.
- Documents the five tools (`run_prompt`, `list_files`, `read_file`, `write_file`, `delete_file`), that the four file tools resolve under the workspace root and reject paths escaping it, and that this confinement does not extend to `run_prompt`.
- The Table of Contents listed `Modes` as a single entry, leaving all six mode pages invisible from it. It now lists each one.
- Three variables the entrypoint forwards were documented nowhere: `CLAUDEBOX_TELEGRAM_MODE_OVERRIDES` (the per-chat override store — mount it or `/model` and `/effort` reset on restart), `CLAUDEBOX_AVAILABLE_MODELS` and `CLAUDEBOX_AVAILABLE_EFFORTS` (optional here, since the adapter supplies its own lists). All three are now in the telegram page's table.
- `CLAUDEBOX_CRON_MODE_HISTORY_DIR` is now documented, and documented for what it does: the scheduler's history root is built from `$HOME` and is **not** configurable, so this variable only tells the telegram bot where to read the cron→telegram inbox (`telegram_messages.json`). Relocating run history means mounting a volume at `$HOME/.aicodebox/cron`.
- `.agents/.codex-plugin/plugin.json` was left at `2.3.5` across two releases. Nothing rewrites this file — the ClawHub workflow only rewrites `.agents/plugins/*/package.json` — so it is bumped by hand and is now back in step with the tag.

## [v2.3.7] — 2026-08-01 — CI infrastructure: mirroring, archiving, issue pull-back

Infrastructure only. Nothing in the images or the wrapper changed — every
commit in this release touches `.github/workflows/`.

- The pipeline was split: building and publishing stay in `pipeline.yml`, and
  everything that leaves the host now lives beside it in `mirror-and-archive.yml`.
- The repository is mirrored to Codeberg as well as GitLab.
- It is archived to the Wayback Machine, Software Heritage, and archive.org.
- Issues opened on either mirror are copied back to GitHub every six hours, and the GitHub copy is closed when the original closes.
- Pull requests are switched off on both mirrors. They are force-pushed from GitHub, so anything merged on a mirror would be destroyed by the next sync. Issues and forking stay enabled.

## [v2.3.6] — 2026-07-27 — Fix the `-full` image failing to build on an unused apt source

- `Dockerfile.full` now removes the NodeSource apt source before its `apt-get update`. The base image installs Node from NodeSource and leaves that source configured, so every `apt-get update` here also contacted `deb.nodesource.com` — despite nothing in this file installing a package from it. That host began returning `403 Forbidden` to CI runner address ranges, which failed the update and with it the whole `-full` build, so no `-full` image published for v2.3.4 or v2.3.5. Node is already installed in the base and is untouched; only the now-purposeless package source is dropped, which additionally reduces what a later `apt-get install` trusts.

## [v2.3.5] — 2026-07-27 — Fix missing Codex install command in the README

- The `## Agent integrations` → Codex subsection told readers to run `codex plugin marketplace add psyb0t/agents` and stopped there, never showing the actual install command. Added the missing line: `codex plugin add claudebox@psyb0t`.
- Clarified the invocation prose: installed via the marketplace, the skill invokes as `$claudebox:claudebox`; picked up automatically (no install) from a repo's own `.agents/skills/`, it invokes as plain `$claudebox`.

## [v2.3.4] — 2026-07-27 — Claude Code and Codex plugin manifests

- Added `.agents/.claude-plugin/plugin.json` and `.agents/.codex-plugin/plugin.json`, making the existing `.agents/skills/claudebox` skill installable as a native plugin in Claude Code (`claude plugin install claudebox@psyb0t`) and Codex (`codex plugin marketplace add psyb0t/agents`). The Claude Code manifest declares `userConfig` for the claudebox server URL and MCP bearer token so the client prompts for and stores them instead of requiring manual env exports.
- Added an `## Agent integrations` section to the README (linked from the Table of Contents) documenting the install commands for Claude Code, Codex, and OpenClaw, including the existing `.agents/plugins/claudebox` MCP-bridge plugin.

## [v2.3.3] — 2026-07-27 — README CI badge

- Added a GitHub Actions CI status badge to the README.

## [v2.3.2] — 2026-07-27 — README status badges

- Added self-hosted version and license badges plus a Docker Hub pulls badge; wired a badges job into pipeline.yml.

## [v2.3.1] — 2026-07-26 — List on the official MCP Registry

- Added `server.json` — published to the official Model Context Protocol Registry (`registry.modelcontextprotocol.io`) as `io.github.psyb0t/claudebox`, pointing at the `psyb0t/claudebox` Docker image. Ownership is proven by an `io.modelcontextprotocol.server.name` LABEL on the image; publishing runs on tag pushes via GitHub OIDC (secretless). Also added a `glama.json` maintainer claim.

## [v2.3.0] — 2026-07-26 — Install Claude Code at first run instead of baking it into the image

**Behavior change.** Claude Code is no longer installed at build time. Anthropic's Claude Code CLI is proprietary ("© Anthropic PBC, all rights reserved", Anthropic Commercial Terms) with no redistribution grant, so the published images must not ship it.

- **Dockerfile**: removed `RUN npm install -g @anthropic-ai/claude-code@${CLAUDE_VERSION}`. The version is still pinned (`ARG CLAUDE_VERSION`, default `2.1.220`) and is now persisted into the image as `ENV CLAUDEBOX_CLAUDE_VERSION` so the entrypoint knows which version to install.
- **`claudebox-entrypoint.sh`**: on container start, if the `claude` binary isn't present, it runs the same install as before — `npm install -g --no-audit --no-fund @anthropic-ai/claude-code@${CLAUDEBOX_CLAUDE_VERSION}` — while still root, landing on the same shared PATH, before the base entrypoint drops privileges. A fresh container installs once; a warm restart finds it and skips. Override the version with `CLAUDEBOX_CLAUDE_VERSION` at `docker run`.
- **Net effect**: each user's own container fetches Claude Code straight from npm; the published `psyb0t/claudebox` images redistribute none of Anthropic's software. First container start needs network + a few extra seconds. Added `THIRD_PARTY.md` documenting this and the other image-bundled tools; `.agents/plugins/claudebox` stays MIT and the repo's own code stays WTFPL.

## [v2.2.3] — 2026-07-26 — De-duplicate the claudebox skill security docs

Documentation only, no behavior change.

- Consolidated the repeated no-auth and file-deletion notes in `.agents/skills/claudebox/` to one clear mention each in its natural section, and simplified the install docs to the download-inspect-run flow (dropped the redundant piped one-liner variants). Same guidance, less repetition.

## [v2.2.2] — 2026-07-26 — Harden the claudebox skill docs with explicit security guardrails

### Security

- **`.agents/skills/claudebox/SKILL.md`** and **`references/setup.md`**: added a "Security & safety" section up top plus inline warnings at the relevant spots — unauthenticated API/MCP access when `CLAUDEBOX_API_MODE_TOKEN` / `CLAUDEBOX_MCP_MODE_TOKEN` are unset, destructive-operation guardrails on the file-delete endpoint and MCP `delete_file` tool, a download-inspect-run alternative to piping `install.sh` straight into bash, and a note that mounting `/var/run/docker.sock` grants host-level container control. Tightened the skill `description` frontmatter to activate for claudebox-specific tasks instead of any general coding task. Documentation only — no behavior change.

## [v2.2.1] — 2026-07-25 — Make `make build` actually use the pinned base + bumped claude version

v2.1.2 pinned the aicodebox base by digest and bumped `CLAUDE_VERSION` to `2.1.220` in the `Dockerfile`, but the `Makefile` — the canonical build entry point — passes its own `BASE_IMAGE` and `CLAUDE_VERSION` defaults as `--build-arg`, which override the `Dockerfile` `ARG` defaults. Those Makefile defaults still read `psyb0t/aicodebox:latest` and `2.1.197`, so `make build` silently ignored the v2.1.2 pin: it pulled the mutable base tag and installed the old claude-code. This syncs them.

### Fixed

- **Makefile**: sync `BASE_IMAGE` to the digest-pinned `psyb0t/aicodebox:v0.14.0@sha256:…` and `CLAUDE_VERSION` to `2.1.220`, matching the `Dockerfile` `ARG` defaults. `make build` now bakes in the pinned base and the claude-code version v2.1.2 intended, instead of overriding them back to the mutable tag and the old version.

## [v2.2.0] — 2026-07-25 — ClawHub skill + plugin

### Added

- **`claudebox` agent skill** (`.agents/skills/claudebox/`) documenting every mode the box exposes — interactive shell, one-shot exec, the REST API, the OpenAI-compatible chat/completions endpoint, the streamable-HTTP MCP server, the Telegram bot, and the cron scheduler.
- **`@psyb0t/claudebox` code plugin** (`.agents/plugins/claudebox/`) — a stdio↔HTTP MCP bridge (`mcp-remote`) so an OpenClaw/MCP agent can drive a running box's `/mcp` endpoint. MIT-licensed.
- CI publishes the skill + plugin to ClawHub on tag pushes via the reusable `clawhub-publish.yml`.

### Changed

- README: dropped the stale `/bash` command from the Telegram-mode command list (no longer supported).

## [v2.1.2] — 2026-07-25 — Bump the baked-in toolchains and harden the image supply chain

Refreshes the language/tool versions installed into the images and closes two supply-chain gaps: the base image is now pinned by digest, and the Go toolchain tarball is SHA256-verified before it's unpacked.

### Changed

- **Dockerfile**: `CLAUDE_VERSION` bumped `2.1.197` → `2.1.220`.
- **Dockerfile.full**: Go `1.26.1` → `1.26.5`, kubectl apt channel `v1.31` → `v1.36`, pyenv-managed Python `3.12.11` → `3.12.13`.
- **README.md** and **claudebox/templates/CLAUDE.md.full**: documented toolchain versions synced to match.

### Security

- **Dockerfile**: `BASE_IMAGE` now pins `psyb0t/aicodebox:v0.14.0` by `@sha256:` digest rather than the tag alone. Tags are mutable; a digest is content-addressed, so a rebuild can't silently pull different base-image bytes.
- **Dockerfile.full**: the Go tarball is downloaded to disk and checked against a per-arch (amd64/arm64) SHA256 via `sha256sum -c` before extraction, replacing the previous unverified `curl … | tar` pipe. A tampered or truncated download now fails the build instead of landing in the image.

## [v2.1.1] — 2026-07-25 — Fix `claudebox --update` permission-denied on the global claude install

`claudebox --update` writes a `.<container>-update` marker that the agent launcher (`claudebox-agent.sh`) acts on by running `claude update`. That update rewrites the npm global install under `/usr/lib/node_modules`, which is root-owned (the image installs claude-code via `npm install -g` as root), but the launcher runs as the `aicode` user (UID 1000). The bare `claude update` therefore failed with "Insufficient permissions to install update — Try running with sudo or fix npm permissions" and the update never applied.

### Fixed

- **claudebox-agent.sh**: run the marker-triggered update as `sudo claude update`. The `aicode` user has passwordless sudo, so the update can write the root-owned global install directory and complete. `--update` now actually updates instead of erroring out.

## [v2.1.0] — 2026-07-21 — Make container memory limit configurable

### Added

- **wrapper.sh**: `CLAUDEBOX_MAX_MEM` environment variable (with legacy `CLAUDE_MAX_MEM` fallback) to override the per-container memory limit. Defaults to `10g`. Set at launch time: `CLAUDEBOX_MAX_MEM=16g claudebox`.

## [v2.0.13] — 2026-07-20 — Bump the aicodebox base image to v0.14.0

### Changed

- **Dockerfile**: `BASE_IMAGE` now defaults to `psyb0t/aicodebox:v0.14.0` (was `v0.13.0`). See [psyb0t/docker-aicodebox](https://github.com/psyb0t/docker-aicodebox)'s own CHANGELOG for what changed in that release.

## [v2.0.12] — 2026-07-18 — Pin the aicodebox base image to a version tag

`Dockerfile` built on `psyb0t/aicodebox:latest` — a floating tag that resolves to whatever the base image maintainer most recently pushed, so a rebuild could silently pull in an unreviewed base-image change.

### Changed

- **Dockerfile**: `BASE_IMAGE` now defaults to `psyb0t/aicodebox:v0.13.0` (the current latest release) instead of `:latest`, so builds are reproducible until the pin is deliberately bumped.

## [v2.0.11] — 2026-07-18 — Stop leaking a root-owned GOPATH into the full image's runtime

`Dockerfile.full` set `GOPATH=/root/go` via `ENV` while installing Go dev tools (`gopls`, `dlv`, `staticcheck`, …) as root. Docker `ENV` isn't build-scoped — it persists into the running container for every user, so the non-root runtime user (`aicode`) also inherited `GOPATH=/root/go`: a directory it doesn't own and that the same build step `rm -rf`s once the tools are installed. Any `go install` / `go get` / `go mod` run as `aicode` (e.g. installing a project's own Go tooling) failed with a permission-denied error against that path.

### Fixed

- **Dockerfile.full**: `GOPATH=/root/go` is now exported inline within the single `RUN` step that needs it, instead of via `ENV`. At runtime `GOPATH` is unset, so Go falls back to its own per-user default (`$HOME/go`), which each user actually owns.

## [v2.0.10] — 2026-07-08 — Fix the false "claude missing or broken" startup warning

`claudebox/init.d/10-claude-json-patch.sh` was writing `installMethod: "native"` into `.claude.json` on every fresh container, even though the image installs Claude Code via `npm install -g` (npm-global, not a native binary install). Claude Code's interactive startup health-check trusted that field, looked for a native install at `~/.local/bin/claude`, didn't find one (the container is npm-global), and printed "claude command at /home/aicode/.local/bin/claude missing or broken — run claude install to repair" on every launch. Claude itself worked fine — the warning was a false alarm caused by a wrong recorded install method.

### Fixed

- **`claudebox/init.d/10-claude-json-patch.sh`**: patch `.claude.json` with `installMethod: "global"` instead of `"native"`, matching how the image actually installs Claude Code. This script runs on every freshly created container (its completion marker lives in the container's own filesystem, not on a bind mount), so the fix self-applies going forward without requiring any config migration.

## [v2.0.9] — 2026-07-06 — Put `go` on PATH in the full image's non-login shells

The full image installs Go 1.26.1, but bare `go` didn't resolve in the non-login shell the agent runs in — only in login shells. Go's binary lives in `/usr/local/go/bin`, added via `ENV PATH`, but the base image entrypoint reconstructs a fixed runtime PATH (`/home/aicode/.local/bin:/usr/local/bin:/usr/bin:/bin`) that omits it. The Go dev tools (`dlv`, `gofumpt`, `staticcheck`, …) still worked because the build moves them into `/usr/local/bin`; `go`/`gofmt` were never moved, so they fell off PATH.

### Fixed

- **Dockerfile.full**: symlink `/usr/local/go/bin/go` and `gofmt` into `/usr/local/bin` (which is on the entrypoint's fixed PATH), so `go` resolves in every shell, not just login shells. Symlinked rather than moved so `go` still finds `GOROOT` from its real location under `/usr/local/go`.

## [v2.0.8] — 2026-07-06 — Persist the CLAUDEBOX_FULL image-variant choice into the installed wrapper

Installing with `CLAUDEBOX_FULL=1` pulled `:latest-full`, but the wrapper picked the image from `CLAUDEBOX_FULL` in the environment at launch time — so unless the var was also exported in the shell that ran `claudebox`, every session launched `:latest` (minimal) and the toolchain (Go, kubectl, terraform, …) was missing. Install-time and run-time selection were decoupled.

### Fixed

- **install.sh + wrapper.sh**: the installer now bakes the selected variant into the installed wrapper (rewrites the `CLAUDEBOX_INSTALLED_VARIANT` line to `full`/`minimal` based on `CLAUDEBOX_FULL`), and the wrapper falls back to that baked variant when no `CLAUDEBOX_FULL` / `CLAUDE_FULL` env var is set. Installing with `CLAUDEBOX_FULL=1` now sticks for every run without re-exporting the var; setting the env var at runtime still overrides the baked default per-run. Existing containers keep their original image until removed with `docker rm -f <container>`.

## [v2.0.7] — 2026-07-05 — Make Dockerfile.full npm install resilient to transient registry failures

The `latest-full` CI build intermittently died when the large global `npm install -g` step hit a transient `ECONNRESET` from the registry mid-download — a single dropped connection killed the whole layer, so `:latest-full` stalled while `:latest` advanced. It surfaces mainly under arm64 emulation, where the install runs for minutes.

### Fixed

- **Dockerfile.full**: hardened the Node.js global-tools install against flaky network. Set npm's fetch resilience (`fetch-retries=5`, `fetch-retry-factor=2`, `fetch-retry-mintimeout=20000`, `fetch-retry-maxtimeout=120000`, `fetch-timeout=600000`) and wrapped `npm install -g` in a 5-attempt retry loop with a 15s backoff, so a transient `ECONNRESET` self-heals instead of failing the build. Only a genuine, repeated failure (all 5 attempts) fails the layer.

## [v2.0.6] — 2026-07-05 — Restore interactive/one-shot defaults (auto-resume, permission bypass, system-hint)

The v2.0.0 aicodebox rebase made the base agent-agnostic: its passthrough runs a
bare `exec claude "$@"` for interactive (`claudebox`) and one-shot (`claudebox -p`)
sessions. That dropped every Claude-specific default the pre-v2 entrypoint applied
— most visibly `--continue`, so `claudebox` no longer resumed a workspace's last
session and started fresh every open. The `--continue`/`--no-continue`/`--resume`
"session continuity" the README documents (and the `.<container>-no-continue`
marker the wrapper still writes) had no effect in interactive mode.

### Fixed

- **New `claudebox-agent.sh` launcher**, wired via `AICODEBOX_AGENT_BINARY` (Dockerfile). The base's passthrough now execs the launcher, which re-adds the defaults for interactive and `-p` sessions:
  - `--continue` — resume the workspace's last session, with a graceful fallback to a fresh session when there's nothing to resume. Honors the `.<container>-no-continue` marker and `--no-continue` / `--resume` in args.
  - `--permission-mode bypassPermissions` — no per-tool prompts (the adapter's existing default, applied to the passthrough too).
  - `--append-system-prompt` = system-hint + always-skills, matching the adapter's `_compose_append_system_prompt` order.
  - `claude update` when the wrapper's `--update` wrote the `.<container>-update` marker.
  - `setup-token` / `--version` / `doctor` / `auth` / `mcp` pass through verbatim.
- Server modes (API / telegram / cron) build argv through the adapter (which spawns the hardcoded `claude`), so they never reach the launcher and are unchanged.

### Tests

- **`tests/test_agent_launcher.sh`** (hermetic, fake `claude`): asserts the launcher adds `--continue` + `--permission-mode bypassPermissions` for interactive and `-p`, passes `--version` through verbatim, honors the no-continue marker and `--no-continue` / `--resume` opt-outs, and falls back to a fresh session when resume fails. `make test-agent-launcher`.

## [v2.0.5] — 2026-07-05 — Wrapper honors CLAUDEBOX_FULL so the pulled image is the one that runs

`CLAUDEBOX_FULL=1` was honored by `install.sh` (which pulls `psyb0t/claudebox:latest-full`) but IGNORED by the wrapper, which always launched `psyb0t/claudebox:latest` (the minimal image). So `CLAUDEBOX_FULL=1 claudebox` ran a different image than was pulled — commonly a stale, pre-`CLAUDE_CONFIG_DIR` `latest` — which wrote Claude Code's config to an ephemeral path in the container and re-prompted for theme + login on every run. The full image you pulled was never actually used.

### Fixed

- **`wrapper.sh`**: honors `CLAUDEBOX_FULL` (and the `CLAUDE_FULL` alias) → launches `latest-full`, mirroring `install.sh`'s tag resolution so the wrapper runs the image that was pulled. `CLAUDEBOX_MINIMAL` is now a no-op (resolves to `latest`), matching `install.sh` and the README (in v2, `latest` IS the minimal image); the old `latest-minimal` branch resolved a tag that isn't published. `CLAUDEBOX_IMAGE` still overrides everything.
- **`wrapper.sh`**: quoted `$CLAUDE_IMAGE` at every `docker run` site and replaced a `sed` pipeline with parameter expansion (shellcheck clean).

### Tests

- **`tests/test_image_select.sh`**: hermetic (fake `docker`, no image build) — asserts the wrapper resolves the correct tag for each flag AND that `install.sh`'s pulled tag equals the wrapper's launched tag (the pull/run consistency the bug violated).
- **`tests/test_persist.sh`**: boots the image through the real entrypoint and asserts Claude Code reads/writes `.claude.json` on the bind-mounted `~/.claude` (so theme/login/onboarding persist) instead of the ephemeral `$HOME/.claude.json`.
- **`Makefile`**: `make test-persist` and `make test-image-select` targets.

## [v2.0.4] — 2026-07-04 — Build latest-full after the base so it inherits base env

The v2.0.3 `CLAUDE_CONFIG_DIR` fix landed only in `Dockerfile` (the `:latest` base). `Dockerfile.full` does `FROM psyb0t/claudebox:latest` and inherits that env — but CI built both images in parallel from the same commit, so `latest-full` layered on the *previously published* base (v2.0.0) and never picked up the fix. Running `claudebox` with `CLAUDEBOX_FULL=1` therefore still re-prompted for theme + login even after v2.0.3 shipped.

### Fixed

- **`.github/workflows/pipeline.yml`**: marked the `Dockerfile.full` build target `"stage": 1` so it builds only after the stage-0 base (`Dockerfile` → `:latest`) has built **and pushed**. `latest-full` now inherits the current base — including `CLAUDE_CONFIG_DIR` and any future base env/config changes — instead of the last published one. Relies on the ordered-build (`stage`) support in the reusable docker-image workflow.

## [v2.0.3] — 2026-07-04 — Restore CLAUDE_CONFIG_DIR so login + theme persist

Regression from v2.0.0. Running `claudebox` in a fresh directory prompted for theme selection and login every time, instead of opening already logged-in. Claude Code keeps its onboarding state — the selected theme, the onboarding-complete flag, and the `oauthAccount` — in `.claude.json`. Pre-v2 the entrypoint set `CLAUDE_CONFIG_DIR=/home/claude/.claude` (the bind-mounted config dir) so `.claude.json` lived on the mount and persisted across container recreates. The v2.0.0 aicodebox rebase moved the interactive init into `claudebox/init.d/10-claude-json-patch.sh`, which hardcoded `${HOME}/.claude.json` (an unmounted path), and nothing re-set `CLAUDE_CONFIG_DIR`. So every run wrote config to a throwaway path and re-onboarded. `CLAUDE_CONFIG_DIR` is Claude-Code-specific, so only claudebox can set it — the aicodebox base is agent-agnostic.

### Fixed

- **`Dockerfile`**: added `CLAUDE_CONFIG_DIR=/home/aicode/.claude` to the `ENV` block. Claude Code now reads/writes `.claude.json` + credentials inside the bind-mounted `~/.claude` (the wrapper's `-v "$CLAUDE_DIR:/home/aicode/.claude"`), so theme, onboarding, and account persist and a fresh container opens logged-in.
- **`claudebox/init.d/10-claude-json-patch.sh`**: patch target is now `"${CLAUDE_CONFIG_DIR:-$HOME}/.claude.json"` (falls back to `$HOME` when the var is unset), matching where Claude Code actually reads config.
- **`claudebox/claudebox/adapter.py`**: `ClaudecodeAdapter.auth_paths()` now resolves `.claude.json` under `CLAUDE_CONFIG_DIR` when set (falling back to `$HOME/.claude.json`), so the headless modes' auth-readiness check points at the file Claude Code actually uses.

### Tests

- `claudebox/tests/test_adapter.py`: added `test_auth_paths_honors_config_dir` covering the `CLAUDE_CONFIG_DIR`-set case; the existing `test_auth_paths_uses_home` now clears `CLAUDE_CONFIG_DIR` to assert the fallback.
- `tests/test_smoke.sh`: Test 4 now reads the patched config from `/home/aicode/.claude/.claude.json` (its new persisted location).

## [v2.0.2] — 2026-07-04 — Fix Dockerfile.full BuildKit gpg failure

The v2.0.1 CI push exposed a BuildKit-only failure: `gpg --dearmor` in the terraform + kubectl keyring steps of `Dockerfile.full` failed with `cannot open '/dev/tty': No such device or address`. gpg tries to open the (non-existent) tty for its unused pinentry prompt when running under BuildKit. Local `docker build` didn't hit this because it was falling back to the classic builder.

### Fixed

- **Dockerfile.full**: added `--batch --no-tty --yes` to both `gpg --dearmor` invocations (terraform + kubectl apt keyrings) so gpg doesn't try to open the tty. Verified with a local `docker build -f Dockerfile.full` — both keyring steps complete cleanly.

## [v2.0.1] — 2026-07-04 — CI fix + doc sync + uv/lint hardening

Follow-up to v2.0.0. Fixes the CI pipeline broken by the two-Dockerfile split, brings every user-facing doc in sync with the v2 env-var / path / variant naming, and formalizes the Python dev toolchain around `uv` + `ruff` + `pyright` with a committed lockfile. Runtime behavior is identical to v2.0.0 — no adapter code change.

### Fixed

- **CI**: `.github/workflows/pipeline.yml` was invoking the reusable docker-image-workflow in `target: full/minimal` mode, expecting the pre-v2 multi-stage single Dockerfile. v2.0.0 split the image into `Dockerfile` (minimal) + `Dockerfile.full` (toolchain). Switched the matrix to `file:` mode — `Dockerfile` → `:latest`, `Dockerfile.full` → `:latest-full`.

### Changed — docs

- Env-var renames throughout the docs: `CLAUDEBOX_MODE_API` → `CLAUDEBOX_API_MODE`, `CLAUDEBOX_MODE_TELEGRAM` → `CLAUDEBOX_TELEGRAM_MODE`, `CLAUDEBOX_MODE_CRON` → `CLAUDEBOX_CRON_MODE`, plus the matching `_TOKEN` / `_PORT` / `_FILE` / `_CONFIG` suffixes. Legacy `CLAUDE_MODE_*` names still work — the entrypoint aliases them forward — but the canonical names in the docs are now the v2 shape.
- Path renames throughout the docs and example YAML comments: `/home/claude/.claude/...` → `/home/aicode/.claude/...` (the entrypoint's compat symlink keeps pre-v2 bind mounts working), `/workspaces` (plural) → `/workspace` (singular).
- Image variant naming section rewritten. `latest` is now the minimal image (was the full image pre-v2); `latest-full` is the toolchain-loaded variant (was `latest` pre-v2). The `CLAUDEBOX_MINIMAL=1` opt-in is now a no-op; opt into the toolchain with `CLAUDEBOX_FULL=1`.
- Permission flag reference updated: `--dangerously-skip-permissions` (v1) → `--permission-mode bypassPermissions` (v2, same effect) in the Gotchas section.
- `CLAUDEBOX_MINIMAL` → `CLAUDEBOX_FULL` in the environment variables table (`docs/environment-variables.md`).

### Changed — Python dev toolchain (uv + ruff + pyright)

- `claudebox/pyproject.toml` — added `[dependency-groups] dev` (PEP 735) declaring `pytest` / `ruff` / `pyright` / `aicodebox` for local dev. `[tool.uv.sources]` points `aicodebox` at the sibling `docker-aicodebox` repo in editable mode so `uv sync --group dev` works without a registry. Docker builds don't touch this group — the image installs the adapter with `--no-deps` against the base's already-present aicodebox.
- Expanded ruff lint rules from the default set to `E / F / W / I / B / UP / SIM / C4 / ARG` (basics + import sort + bugbear + pyupgrade + simplify + comprehension idioms + unused args). All checks pass.
- Added `[tool.pytest.ini_options]` for consistent test discovery + output formatting.
- New `claudebox/uv.lock` committed — every runtime + dev dep pinned by version + hash for reproducibility.

### Changed — shell

- `claudebox-entrypoint.sh` upgraded from `set -e` to `set -euo pipefail` (strict-mode discipline). Every v2-authored shell script (entrypoint + 3 init.d + 2 smoke tests) now passes `shellcheck` clean.

## [v2.0.0] — 2026-07-04 — REBASED ON `psyb0t/aicodebox`

**Full architectural rebase.** The image is now a thin child of `psyb0t/aicodebox` (same pattern as `psyb0t/pibox`). Every mode (API, Telegram, Cron, MCP) is inherited from the base — future base fixes reach claudebox for free.

### Migration for existing users

- **Endpoint shape**: `POST /run/cancel?runId=…` → `DELETE /run/{run_id}`. `GET /health` → `GET /healthz`. Update client scripts.
- **MCP tool rename**: `claude_run` → `run_prompt`. Update MCP client configs.
- **Env vars**: `CLAUDEBOX_MODE_API` → `CLAUDEBOX_API_MODE`, `CLAUDEBOX_MODE_API_TOKEN` → `CLAUDEBOX_API_MODE_TOKEN`, `CLAUDEBOX_MODE_CRON_FILE` → `CLAUDEBOX_CRON_MODE_FILE`, etc. Entrypoint aliases the legacy names forward, so existing configs keep working; the canonical names going forward are the new ones. See `.env.example` for the full list.
- **Paths**: workspace root `/workspaces` (plural) → `/workspace` (singular). Home dir `/home/claude/.claude` → `/home/aicode/.aicodebox`. The entrypoint installs compat symlinks so existing bind mounts still resolve.
- **Init.d dir**: `~/.claude/init.d/*.sh` → `/aicodebox-init.d/*.sh`. Move custom scripts.
- **Cron schedules**: 6-field croniter only. Pre-v2 configs using 5-field entries need `0 ` prepended.
- **Removed**: Telegram `/bash <cmd>` command (reimplement client-side if needed); `--max-budget-usd` support pending an adapter-level knob.
- **Full variant**: `make build-full` now layers on top of the minimal image (was a multi-stage build target).

### Added

- `claudebox/adapter.py` — `ClaudecodeAdapter` implementing the aicodebox `AgentAdapter` contract. Ports the pre-v2 `jsonpipe.py` stream-json reassembly (turns + tool_result truncation @ 2000 chars + sha256) into `parse_output` / `parse_events` / `parse_stream_event`.
- `.always-skills` `SKILL.md` injection every call — the adapter scans `~/.claude/.always-skills` on every invocation and appends every file's contents (with `[Skill file: <path>]` headers) to `--append-system-prompt`. Matches the pre-v2 `entrypoint.sh` behavior.
- `--permission-mode bypassPermissions` in every default argv (modern equivalent of `--dangerously-skip-permissions`). Callers override via `RunRequest.extra_args`.
- Init.d scripts: `10-claude-json-patch.sh` (trust dialog + autoUpdater off), `20-workspace-claude-md.sh` (seed workspace CLAUDE.md from image template), `30-always-skills-seed.sh` (ensure the skills dir + system-hint file exist).
- `claudebox-entrypoint.sh` — aliases `CLAUDEBOX_*` and legacy `CLAUDE_MODE_*` env vars to their `AICODEBOX_*` equivalents, installs compat symlinks, then execs the base entrypoint.
- 29 pytest unit tests for the adapter (`claudebox/tests/test_adapter.py`).
- `tests/test_smoke.sh` — 9 containerized smoke tests using a mock claude binary: /healthz, /openai/v1/models, init.d markers, compat symlinks, env aliasing, `.always-skills` injection, `extra_args`, `--permission-mode` default.
- `.env.example` — canonical `CLAUDEBOX_*` env template.
- `Dockerfile.full` — toolchain layer (Go, kubectl, terraform, helm, pyenv, Node globals, DB clients, editors) FROM the minimal claudebox image.

### Removed

- `api_server.py`, `telegram_bot.py`, `telegram_utils.py`, `cron.py`, `jsonpipe.py`, `entrypoint.sh` — all replaced by aicodebox's mode dispatchers + the adapter.
- Pre-v2 monolithic `Dockerfile` with `AS base` / `AS minimal` / `AS full` stages — split into `Dockerfile` (child of aicodebox) + `Dockerfile.full` (layered variant).

### Retained

- `wrapper.sh` + `install.sh` (host-side CLI + installer) — updated for the new env-var namespace and `/workspace` path. Every wrapper subcommand (`setup-token`, `stop`, `clear-session`, `--update`, `--no-continue`, arg whitelist) still works.

## [v1.14.1] — 2026-07-01

### Changed
- Bump the pinned Claude CLI to `2.1.197` (was `2.1.123`) via the Dockerfile `CLAUDE_VERSION` build arg.
- `.gitignore`: ignore `.telemetry/`.

## [v1.14.0] — 2026-05-08

### Added
- 24 unit tests + 3 integration tests for the OpenAI-compat wrapper.

### Security
- SSRF guard on the OpenAI-compat wrapper.

### Fixed
- `finish_reason` mapping, multi-turn workspace handling, and a `400` response on unsupported request fields in the OpenAI-compat wrapper.

## [v1.13.1] — 2026-05-07

### Fixed
- Installer always pulls, removing the `SKIP_PULL`/`FORCE_PULL` pipeline-scoping footgun.

### Changed
- README/docs use the export-before-pipe pattern so env-var examples actually work.

## [v1.13.0] — 2026-05-02

### Added
- Cron jobs automatically see paths to prior runs (`history_dir` + glob pattern), enabling trend/regression jobs without per-job wiring.

### Changed
- pyright clean over the Python entrypoints.

## [v1.12.7] — 2026-05-01

### Added
- Full end-to-end Telegram test suite via telethon-plus.

### Fixed
- cron+telegram `HOME` propagation (the bot read `/root/.claude/` and missed every cron-reply context).
- Iterative placeholder restore for nested stashes.

## [v1.12.6] — 2026-05-01

### Fixed
- Telegram placeholder leak: NUL-byte delimiters were stripped in transport, leaking `CB0`, `CB1`, … as visible text. Switched to Unicode PUA delimiters.

## [v1.12.5] — 2026-04-30

### Changed
- markdown → Telegram-HTML converter; formatting hint flipped to markdown. (Re-tag of v1.12.4 — the v1.12.4 Docker tag was poisoned by an earlier incomplete commit.)

## [v1.12.4] — 2026-04-30

### Added
- markdown → Telegram-HTML converter + canonical formatting hint.

## [v1.12.3] — 2026-04-30

### Added
- Telegram-aware cron output.

### Fixed
- Raw HTML fallback.

## [v1.12.1] — 2026-04-30

### Fixed
- Permission-error reply in cron+telegram mode (path resolution + `Path.exists()` wrapped in try/except).

## [v1.12.0] — 2026-04-30

### Added
- Cron `effort` field (root-level default + per-job override).

## [v1.11.0] — 2026-04-30

### Added
- **Telegram per-chat overrides** stored in `~/.claude/telegram_overrides.json`, persisting across bot restarts and trumping the YAML config:
  - `/model` — inline keyboard or `/model <name>`; choices: `haiku`, `sonnet`, `opus`, `opusplan`, `reset`.
  - `/effort` — same UX; choices: `low`, `medium`, `high`, `xhigh`, `max`, `reset` (verified against the official Claude CLI docs).
  - `/system_prompt [text|reset]` — show/set/clear system-prompt override per chat.
  - `/append_system_prompt [text|reset]` — same for the appended system prompt.
- `opusplan` model alias surfaced everywhere: telegram bot, OpenAI `/openai/v1/models`, MCP tool docstring, docs.
- `tests/test_cron_telegram.sh` — unit + integration tests for the cron/telegram bridge: round-trip message tracking, prune to 200 entries, no-`--continue` on cron replies, `CRON_SYSTEM_HINT` content, combined-entrypoint smoke test.
- `run-e2e-cron-telegram.sh` — end-to-end script (sources `tests/.env` for credentials) for the cron+telegram reply-context flow.

### Changed
- `get_chat_config()` merges in-memory + on-disk overrides on top of YAML defaults.
- `_apply_choice` / `_send_choice_keyboard` / `_BUTTON_HANDLERS` shared plumbing for keyboard-driven overrides.

### Security
- `run-e2e-cron-telegram.sh` now sources `tests/.env` instead of carrying hardcoded OAuth/bot tokens. (A previously-committed token in `v1.10.0`'s `run-test.sh` was auto-revoked by Anthropic's secret scanning; new token issued and stored only in gitignored `tests/.env`.)

## [v1.10.0] — 2026-04-29

### Added
- **Combined cron + telegram mode**: when both `CLAUDEBOX_MODE_CRON=1` and `CLAUDEBOX_MODE_TELEGRAM=1` are set, the entrypoint runs the cron scheduler in the background and the telegram bot in the foreground (trap kills cron when the bot exits).
- Cron yaml supports `telegram_chat_id` (root-level default + per-job override) — finished jobs post their result to Telegram.
- **Cron-reply context injection**: when a user replies to a cron notification in Telegram, the bot looks up the original job (name, fired_at, instruction, result) in `~/.claude/cron/telegram_messages.json` and prepends it to the prompt. Cron replies always run in a fresh session (no `--continue`); regular messages keep `--continue`.
- Chat-wide cron awareness: the most recent 10 cron runs are injected into every prompt's `--append-system-prompt` so Claude can answer questions about them without an explicit reply.
- `telegram_utils.py` shared module (`BOT_TOKEN`, `make_bot()`, `send_long()`); `send_long()` now returns the list of sent `Message` objects so the caller can capture `message_id`.
- `wrapper.sh` gained a named `_cron` container with start/stop/restart parity to `_prog`, plus an auth file.

## [v1.9.0] — 2026-04-29

### Added
- Cron jobs support `system_prompt` / `append_system_prompt` (root-level + per-job override).
- Template variables expanded at fire time: `{system_datetime}`, `{job_name}`.

## [v1.8.0] — 2026-04-29

### Added
- `claudebox mcp ...` wrapper passthrough (`list`, `add`, `remove`, …) so MCP server management works the same as bare `claude mcp`.
- Documentation covering MCP server scopes (project `.mcp.json`, user, local) with CLI examples.

## [v1.7.0] — 2026-04-29

### Added
- **Cron mode** (`CLAUDEBOX_MODE_CRON=1`): yaml-scheduled Claude jobs with sub-minute resolution, per-job history under `~/.claude/cron/history/<workspace-slug>/<ts>-<job>/`, overlap protection, and foreground logging.

### Changed
- Environment variable namespace renamed `CLAUDE_*` → `CLAUDEBOX_*`. Legacy `CLAUDE_*` names are still accepted as fallbacks for backwards compatibility.

## [v1.6.0] — 2026-04-29

### Added
- Proper standalone installer (`install.sh`) that drops in a working setup with one command.

## [v1.5.0] — 2026-04-29

### Fixed
- Misc release-blocking bugs.

## [v1.4.1] — 2026-04-29

### Fixed
- Installer script regressions; bumped pinned Claude CLI version.

## [v1.4.0] — 2026-04-16

### Changed
- Base image upgraded to **Ubuntu 24.04** (CVE reduction).
- Adopted DEB822 apt sources; dropped `apt-transport-https` (no longer needed).
- `pip3 --break-system-packages --ignore-installed` to work around PEP 668 + PyJWT conflict.
- `userdel ubuntu` before `useradd claude` to free UID 1000.
- `exa` → `eza` (exa is unmaintained); `mysql-client` → `default-mysql-client`.
- Dropped `python3-venv`.

## [v1.3.0] — 2026-04-16

### Added
- **Async run mode** in API: `POST /run` with `async: true`, `GET /run/result` for polling. Run IDs included on every response. Read-once result cache with 6-hour TTL. Cancel by `runId`. `/status` now lists active runs.

### Changed
- All API responses include `workspace`.
- Switched build apt mirror to Cloudflare for faster Docker builds.
- README updated with full response schemas.

### Fixed
- `asyncio.Lock` around run state to eliminate races.

## [v1.2.0] — 2026-04-11

### Security
- Telegram **path traversal** fix on file operations.
- Auth file mode hardened to `chmod 600`.
- Entrypoint **command-injection** fix via `printf %q` quoting.
- `jq` failure protection.
- Port number validation.
- Install script fail-safe.

### Changed
- `/status` response normalized to camelCase.
- Test isolation via `mktemp`.

## [v1.1.0] — 2026-04-11

### Added
- `make test` target.
- `.dockerignore` (faster, smaller build context).
- Test for entrypoint always-skills wiring.

### Changed
- Tests refactored to a table-driven layout with workspace-relative test dirs.
- README revamp.

## [v1.0.0] — 2026-04-11

### BREAKING
Project renamed from `docker-claude-code` → **`claudebox`**:
- Docker image: `psyb0t/docker-claude-code` → `psyb0t/claudebox`.
- Binary: `claude-code` → `claudebox`.
- SSH dir: `~/.ssh/claude-code` → `~/.ssh/claudebox`.
- GitHub repo: `psyb0t/docker-claudebox`.

## [v0.39.0] — 2026-04-11

### Added
- **Always-skills**: scan `~/.claude/.always-skills` for `SKILL.md` files and inject them (with file-path prefix) into every Claude invocation across interactive, programmatic, API, and OpenAI modes.

## [v0.38.0] — 2026-04-10

### Added
- Structured JSON logging (`ts`, `level`, `logger`, `func`, `line`, `file`, `msg`) across auth, `/run`, OpenAI, MCP, and image handling. `DEBUG=1` enables debug level.

## [v0.37.0] — 2026-04-10

### Added
- **OpenAI multimodal**: base64 + URL images saved to the workspace and forwarded to Claude.
- Real usage-token reporting on OpenAI responses.
- Multi-turn via conversation JSON file.
- `X-Claude-Append-System-Prompt` request header.

### Changed
- Extra/unknown OpenAI fields silently ignored.

## [v0.36.0] — 2026-04-10

### Changed
- All 24 tests in `ALL_TESTS`; every assertion now checks the response body, not just status codes.

## [v0.35.0] — 2026-04-10

### Fixed
- `streamable_http_app` for MCP.
- MCP lifespan registered via FastAPI.
- `stream-json` assistant-event parsing.
- `--continue` flag logic.
- MCP tests with proper session init.

## [v0.34.0] — 2026-04-10

### Changed
- OpenAI `/v1/models` returns bare aliases (`haiku`, `sonnet`, `opus`).
- Provider prefix (`openai/`, `claudebox/`) stripped from inbound model names.
- Tests use `$TEST_MODEL` instead of hardcoded values.

## [v0.33.0] — 2026-04-10

### Added
- **OpenAI-compatible adapter** at `/openai/v1` (streaming, custom headers, `reasoning_effort`).
- **MCP server** at `/mcp` exposing `claude_run`, file operations, and auth tools.
- Shared `_run_claude_text` helper.

## [v0.32.0] — 2026-04-07

### Changed
- camelCase response normalization across the board: `jsonpipe.py` normalizes `json` / `stream-json` / `json-verbose`, wrapper pipes all formats. Tests assert recursively against snake_case.

## [v0.31.0] — 2026-04-07

### Fixed
- `asyncio.StreamReader` 64KB-line crash in API.
- Truncate `json-verbose` tool results > 2K with sha256 hash.

## [v0.30.0 – v0.29.0] — 2026-04-07

### Added
- `outputFormat: json-verbose` — assembles `stream-json` into a single JSON document with a `turns` array showing all tool calls.

## [v0.28.0] — 2026-04-03

### Added
- `clear-session` wrapper command.

### Fixed
- `--no-continue` without prompt.

### Changed
- README env-var section restructured.

## [v0.27.0] — 2026-04-03

### Changed
- camelCase normalization rolled out further.

## [v0.26.0] — 2026-04-03

### Removed
- Claude Code Router (CCR) integration.

### Changed
- Bumped Claude CLI to 2.1.90.

## [v0.25.0] — 2026-04-03

### Changed
- API moved to camelCase.
- Auto-updates now opt-in.
- Bumped CLI to 2.1.89.

## [v0.24.0] — 2026-04-01

### Added
- `claudebox stop` wrapper command.

## [v0.23.1 – v0.23.0] — 2026-03-31

### Added
- Wrapper passthrough for utility commands: `--version`, `doctor`, `auth`.

### Changed
- Go bumped 1.25.5 → 1.26.1.

## [v0.22.0] — 2026-03-31

### Added
- System hint appended to all modes — informs Claude about container info, image variant, sudo access, bin path, and host-path mapping.

## [v0.21.x] — 2026-03-30/31

### Added
- `CLAUDE.md` template seeded into all workspaces (telegram, API, interactive).
- Makefile build targets.

### Fixed
- Telegram cancel-retry bug; better logging.
- API kills the Claude process on client disconnect (opt out via `fire_and_forget`).

## [v0.20.x] — 2026-03-30

### Added
- **Telegram bot mode** (`CLAUDE_MODE_TELEGRAM=1`): per-chat workspaces, file/photo/video/voice handling, command menu, HTML formatting with plain-text fallback.

### Fixed
- Empty-file crash; httpx polling-spam silenced; proper logging.
- Filters, media handlers, command menu wiring.

## [v0.19.0] — 2026-03-30

### Added
- `--no-continue` and `--resume` wrapper flags.

### Changed
- Bumped Claude CLI to 2.1.87.

## [v0.18.x] — 2026-03-28

### Changed
- Hardcoded `/workspaces` as the API root; removed `CLAUDE_MODE_API_ROOT_WORKSPACE` env var.

### Fixed
- Workspace permissions.

## [v0.17.0] — 2026-03-28

### Added
- `--effort` (reasoning effort) flag in wrapper and API.

### Removed
- `claude-code-router` support.

## [v0.16.x] — 2026-03-28

### Added
- API expansion: `/files` with path params (`GET`/`PUT`/`DELETE`), `/health`, `/status`, `/run/cancel`.
- `--system-prompt`, `--append-system-prompt`, `--json-schema` flags in wrapper + API.
- Graceful API shutdown.
- `--continue` automatic fallback when no prior session.

### Changed
- API output is now JSON-only.

## [v0.15.0] — 2026-03-28

### Added
- **API mode** (`CLAUDE_MODE_API=1`) — FastAPI server.
- Multi-stage Dockerfile: `minimal` and `full` variants; `CLAUDE_MINIMAL` runtime flag.
- `CLAUDE_MOUNT_*` extra volume mounts.
- Per-workspace `409` locking.

### Changed
- `wrapper.sh` extracted from `install.sh` for clarity.

## [v0.14.x] — 2026-03-09/19

### Added
- `CLAUDE_MOUNT_*` extra volume mounts (same-path default, or explicit `src:dest`).
- Container env notes + overwrite warning baked into `CLAUDE.md`.

### Fixed
- Permissions / `chown` cleanup.

## [v0.13.x] — 2026-03-01/03

### Added
- `~/.claude/bin` in `PATH` for custom user scripts.
- `~/.claude/init.d/` hooks fired on first container creation.
- `CLAUDE_ENV_*` passthrough.
- `CLAUDE_INSTALL_DIR`, `CLAUDE_SSH_DIR`, `DEBUG` env-var docs.

### Removed
- Ephemeral mode (programmatic uses its own container — ephemeral was redundant).

## [v0.12.0] — 2026-02-27

### Added
- `--model` flag for programmatic / ephemeral runs.
- All available models documented.

## [v0.11.x – v0.10.x] — 2026-02-27

### Added
- **Programmatic** and **ephemeral** modes.
- `--no-update` flag (file-signal based).
- Argument whitelist + container lock.
- `--continue` automatic fallback.

### Changed
- Background auto-updates disabled by default.
- Restart instead of attach to existing containers.
- Trust pre-accept on first run.
- Bumped Claude CLI to 2.1.62.

### Fixed
- Silenced output for programmatic / ephemeral runs.

## [v0.9.x] — 2026-01-08 → 2026-02-03

### Added
- Native Claude installer (no more npm).

### Fixed
- Runtime permission fixes.
- Misc bug fixes; README updates.

## [v0.8.0] — 2025-12-10

### Added
- pyenv with Python 3.12.
- Auto-generated `CLAUDE.md` so Claude knows what tools are available in the container.

## [v0.7.x – v0.6.0] — 2025-11-23 → 2025-12-08

### Added
- Pinned Claude CLI version for reproducible builds.

## [v0.5.x] — 2025-10-10/13

### Fixed
- DNS resolution issue.

### Changed
- Image rebuild.

## [v0.4.0 – v0.1.0] — 2025-06-14 → 2025-08-25

Initial development: base image, more bundled tooling, project bootstrap.

[v1.11.0]: https://github.com/psyb0t/docker-claudebox/releases/tag/v1.11.0
[v1.10.0]: https://github.com/psyb0t/docker-claudebox/releases/tag/v1.10.0
[v1.9.0]: https://github.com/psyb0t/docker-claudebox/releases/tag/v1.9.0
[v1.8.0]: https://github.com/psyb0t/docker-claudebox/releases/tag/v1.8.0
[v1.7.0]: https://github.com/psyb0t/docker-claudebox/releases/tag/v1.7.0
[v1.6.0]: https://github.com/psyb0t/docker-claudebox/releases/tag/v1.6.0
[v1.5.0]: https://github.com/psyb0t/docker-claudebox/releases/tag/v1.5.0
[v1.4.1]: https://github.com/psyb0t/docker-claudebox/releases/tag/v1.4.1
[v1.4.0]: https://github.com/psyb0t/docker-claudebox/releases/tag/v1.4.0
[v1.3.0]: https://github.com/psyb0t/docker-claudebox/releases/tag/v1.3.0
[v1.2.0]: https://github.com/psyb0t/docker-claudebox/releases/tag/v1.2.0
[v1.1.0]: https://github.com/psyb0t/docker-claudebox/releases/tag/v1.1.0
[v1.0.0]: https://github.com/psyb0t/docker-claudebox/releases/tag/v1.0.0
