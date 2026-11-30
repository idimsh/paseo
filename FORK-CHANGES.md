# Fork changes — idimsh/paseo

This fork of [getpaseo/paseo](https://github.com/getpaseo/paseo) carries a small patch queue for a private,
self-hosted engineering setup that runs Paseo daemons on WSL2 and drives agents from a director agent. Everything
else is upstream Paseo, unchanged.

## Base

| Field        | Value                                                                                                                                                                                       |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Upstream     | `getpaseo/paseo`                                                                                                                                                                            |
| Base commit  | release `v0.18.1` = `57bdc689c` (2026-11-27). Earlier base: `a4f69662` (tags `a4f69662-director.1`, `.2`)                                                                                   |
| Branches     | `main` mirrors upstream `main` (kept locally; never pushed); `director` = base + the patch queue below                                                                                      |
| Release tags | `<base short SHA>-director.<N>`, for example `57bdc689-director.1`                                                                                                                          |
| Licence      | Apache-2.0, as upstream. Every modified file carries the notice `Modified in idimsh/paseo: PC-n` (§4(b)); in Markdown with YAML frontmatter it goes after the closing `---`, never above it |

## Patch queue

One commit per patch, each with its tests. Listed in application order.

| ID    | Patch                                                                                                                                                                                                                                                                                                                                                       | Commit                                                     | Status  |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- | ------- |
| PC-3  | `kill_agent`, `cancel_agent`, `archive_agent` take `serverId`; a stop on another host archives the agent; an agent neither live nor stored is an error. `cancel_agent_response` gains an optional `cancelled` field (`DaemonClient.cancelAgentRun`)                                                                                                         | subject `PC-3: …`                                          | patched |
| PC-2  | On Linux, identify a process by its start ticks (`/proc/<pid>/stat` field 22) plus the boot ID, so WSL2 clock drift no longer reaps live terminals                                                                                                                                                                                                          | subject `PC-2: …`                                          | patched |
| PC-1  | Note running agents synchronously at the start of daemon shutdown and keep their resume mark, so Claude Code and Pi agents resume too                                                                                                                                                                                                                       | subject `PC-1: …` (fix squashed at the `v0.18.1` rebase)   | patched |
| PC-8  | "Allow, don't ask again" action on Claude tool requests; for an agent whose provider has a permission policy, the daemon (client sessions only) moves the rule from `ask` to `allow` in the config; running sessions answer requests the new policy allows until their query next launches with it; otherwise Claude's own suggestion for the tool is saved | subject `PC-8: …` (fixes squashed at the `v0.18.1` rebase) | patched |
| PC-12 | `PluginServerContext.paseo`: a server plugin reaches its Paseo API from the moment `contribute()` runs, the same object hooks and handlers get, so it can reconcile at start                                                                                                                                                                                | subject `PC-12: …`                                         | patched |

## Upkeep

Dependency fixes that upstream has not made yet. One commit each, after the patches; drop one when upstream
catches up.

| ID   | Change                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Commit            | Why                                                                                                                             |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| UP-1 | Daemon runtime dependency fixes. `packages/server`: `@modelcontextprotocol/sdk` 1.32.2, `undici` ^7.30.2, `ws` ^8.23.1, `zod` ^4.6.7, `markdown-it` ^15.0.3, `express` ^4.22.3; `ws` ^8.23.1 in the root, `client` and `relay`. Root `overrides`: `body-parser@1` 1.20.9, `body-parser@2` 2.4.0, `fast-uri@3` 3.1.9, `hono` 4.13.23, `ip-address@10` 10.7.7, `proxy-addr` 2.0.8. Lockfile: `@hono/node-server` 1.19.14 → 2.1.11 (a major version, allowed by the new MCP SDK's range); in-range updates of `qs`, `fast-copy`, `i18next`. `protocol/messages.ts`: `.optional()` dropped before `.prefault({})` (same parse; zod 4.6 typing) | subject `UP-1: …` | `npm audit --omit=dev --workspace packages/server`: 2 critical and 14 high at `v0.18.1`, none left in the daemon's runtime tree |

On a rebase, re-apply UP-1 by hand rather than resolving its lockfile: reset the lockfile to the new base, apply the
`package.json` changes still needed, then `npm install` and, for an override npm leaves unapplied on an existing
lock entry, `npm update <package>`. Never delete lock entries by hand: npm then drops the package instead of
re-resolving it.

## Rebase onto a new upstream commit

1. Stop the daemons; back up their homes. Keep the current tag as the rollback build.
2. `git fetch upstream`; `git switch main && git merge --ff-only upstream/main` (local only: `main` is not pushed).
3. `git switch -c director-<new base short SHA> director && git rebase --onto <new base> <old base>`
   (or cherry-pick each patch onto the new base). `director` stays untouched until step 8.
4. Resolve conflicts one patch at a time; keep each patch a single commit (squash fixes with `--fixup` and
   `rebase --autosquash`). Before re-building, the pre-commit hook's typecheck sees the old build output: commit with
   `LEFTHOOK=0` during the rebase and run the checks of step 5 afterwards.
5. `npm ci`, `npm run build:server`, `npm run build:daemon-web-ui`; then `npm run typecheck`, `npm run lint`,
   `npm run format:check`, and each patch's tests from its package (`npx vitest run <file> --maxWorkers=4`).
6. Check each patch is still needed at the new base: run its tests with its code reverted; drop it only if they
   pass without it.
7. Tag `<new base short SHA>-director.1`.
8. Publish after the live checks: `git branch -f director director-<new base short SHA>`, then
   `git push --force-with-lease=director:<old director SHA> origin director` and push the tag.

Never push to `upstream`.

## Notes for the `v0.18.1` base

- Startup resume is opt-in at `v0.18.1`: set `agents.resumeOnStartup: true` in each daemon's `config.json`. PC-1
  still matters: without it, an agent whose turn fails while shutdown tears it down is not resumed (its e2e test fails
  with the PC-1 code reverted).
- Terminal workers are identified by their socket since `v0.18.1`; PC-2 still gives terminal programs a
  drift-proof Linux birth time.
- PC-3: `kill_agent` at `v0.18.1` still takes only `agentId`.
