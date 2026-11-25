# Local Customizations (this fork)

This install (`Bartunek/nanoclaw`) carries local edits on top of upstream
(`qwibitai/nanoclaw`) **and** on top of the channel code shipped on the
`channels` branch. This file is the ledger so an update never silently drops
them.

**Golden rules**
- After every `/update-nanoclaw` merge: `pnpm run build && pnpm test`, then skim
  `git diff --name-only upstream/main..HEAD` and confirm the files below still
  carry their edits. Auto-merge can drop a local line without reporting a conflict.
- **`/update-nanoclaw` always resets the customized adapters — plan to reapply.**
  As of 2.2.0 the update controller calls `refreshInstalledSkills()`
  unconditionally during `validate`, and copy directives are always-apply in
  refresh mode, so `src/channels/{github,whatsapp}.ts` are overwritten from the
  `channels` branch on every update. There is no opt-out flag. Reapply the delta
  afterwards with the patches in
  [docs/local-patches/](local-patches/README.md) — that directory is the
  authoritative recovery path. (The old rule here was "never blind-run
  `/add-github` or `/add-whatsapp`"; that is no longer sufficient, because the
  update path now runs the equivalent for you.) `/add-discord` has no local
  delta and is safe.
- Channel/provider **npm pins** (`chat`, `@chat-adapter/*`) come from
  `package.json` + `pnpm install`, **not** from re-copying adapter source. You can
  bump the pin without touching the customized `.ts`.

## Trunk/shared files with local edits (must survive `/update-nanoclaw` merges)

| File | What / why | Provenance |
|------|------------|------------|
| `src/channels/chat-sdk-bridge.ts` | Inbound attachments: when the adapter exposes only `url` and no `fetchData()` (e.g. `@chat-adapter/discord@4.29.0`), fetch the bytes host-side so `data`→inbox→`localPath` still works. Without it, Discord/GitHub/Slack image attachments reach the container as metadata only and the agent can't read them. | `4980951` |
| `src/channels/adapter.ts`, `channel-registry.ts`, `src/delivery.ts` | Per-agent `senderName` prefix threaded from delivery through the adapter registry into outbound sends. (`src/index.ts` no longer carries any of this — upstream refactored it out before 2.2.0; the row used to list it.) | `b126569` + merge-resolution commits |
| `container/Dockerfile` | Adds `gh` CLI (pinned `ARG GH_VERSION`) and the Gmail MCP server to the agent image. **Also installs `python3` (added 2026-10-06)** — upstream's image has none, and Clawie's reMarkable bridge (`groups/dm-with-honza/paper.py`, libs vendored in `paper/pylib`) needs only the interpreter. It used to work only because Clawie's per-group image sat on an older base that happened to include Python; when that image was lost in a Docker upgrade (2026-10-05) and rebuilt on the current base, the morning briefing's reMarkable upload broke. Keep this line through merges. | `c146add` + gh-CLI commit |
| `container/cli-tools.json`, `container/agent-runner/package.json` + `bun.lock` | **Claude Code 2.1.287 + Agent SDK 0.3.287, ahead of upstream (2.1.280 / ^0.3.280) as of 2026-10-06.** 2.1.257 predated Claude Opus 5.5 (added in 2.1.280) and Sonnet 5.5 (2.1.284); on it the `opus` alias resolved to Opus 4.8. The SDK is pinned **exact**, not caret: the agent-runner tree has no release-age gate, and a caret would pull a release from the day before. All four agent groups use `model: sonnet` (→ claude-sonnet-5-5) and the advisor subagents `model: opus` (→ claude-opus-5-5) — aliases, so a future Claude Code bump moves them forward. **On the next `/update-nanoclaw`, keep whichever pin is newer**; never let a merge downgrade these. Regenerate `bun.lock` with the image's Bun (`docker run … --entrypoint bun <image> install --lockfile-only`) — Bun is not on the host. | this commit |
| `container/skills/whatsapp-formatting/` | Restored from `upstream/channels` after 2.1.54 moved it off trunk. WhatsApp is installed and Clawie + family reference it. Copy from `upstream/channels`, **do not** re-run `/add-whatsapp`. `vercel-cli` was intentionally **not** restored (no group uses it; `vercel` is opt-in via `/add-vercel`). | `9b21b17e` |
| ~~`container/agent-runner/src/db/session-state.ts`, `mcp-tools/core.ts`, `poll-loop.ts`~~ | **RETIRED 2026-08-18 — subsumed upstream, no longer carried.** The local same-turn duplicate-delivery guard (a fingerprint ledger in outbound.db) was dropped in the 2.2.0 merge. Upstream's `pr-series/stan-midturn-delivery` solves the whole class: a provider declaring `emitsMidTurnText` (claude does) delivers only through the mid-turn door and the result door never sends content, and its `turnDelivered` check reads `chatRowWrittenSince(turnStartSeq)` so it already sees MCP `send_message` rows. Keeping the local guard on top would have swallowed upstream's nudge-and-resend path. Nothing to re-check on future updates. | retired in `2919c652` |

## Upgrade-marker post-commit hook

`.husky/post-commit` (local addition, tracked) re-stamps `data/upgrade-state.json`
after every ordinary local commit.

The startup tripwire compares `HEAD` + `HEAD^{tree}` against that marker and
exits if they differ, so **any local commit stops the host at its next restart** —
not at commit time. In practice that means a power cut days later, a crash loop
into the 15-minute circuit-breaker backoff, and `systemctl is-active` reporting
`active` throughout while nothing is served. It happened twice (2026-08-26 after
the Falco ledger commit, 2026-09-07 after the attachment-fix commits: ~2h of
downtime, on top of an outage that had already eaten three morning digests).

Merge commits are deliberately **not** stamped — an unvalidated upstream merge is
the case the tripwire exists to catch, and `/update-nanoclaw` stamps those itself
after validating. The hook stamps `via: local-commit`, which is honest about what
happened: the commit was not put through build/tests by the hook itself.

Note hooks run from `.husky/` (`core.hooksPath=.husky/_`), so anything dropped in
`.git/hooks/` is silently ignored here.

## Memory model (post-2.1.54)

2.1.54 introduced provider-agnostic memory (`groups/<folder>/memory/` OKF tree +
`instructions.prepend.md`). Two facts that de-risk future updates:
- The Claude provider still sets `settingSources: ['project','user','local']`
  (`container/agent-runner/src/providers/claude.ts`), so **`CLAUDE.local.md` is
  still auto-loaded** — groups relying on it did **not** lose knowledge on the
  update. Our groups' integration runbooks still live in `CLAUDE.local.md`.
- What the update **disables** is Claude's *native* auto-memory
  (`CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`). Clawie had 3 native-memory files
  (`user_honza`, `feedback_github_pr`, `MEMORY`); these were migrated into
  `groups/dm-with-honza/memory/` (gitignored) to preserve them. Family/Pontee had
  no native memory. A full `/migrate-memory` reorg of `CLAUDE.local.md` remains
  optional cleanup.

## Per-group additions (gitignored, but easy to lose)

`groups/*` is gitignored, so these live only on this host — a fresh clone or a
group re-scaffold will not have them.

| Path | What / why |
|------|------------|
| `groups/sokol-web/CLAUDE.local.md` + `~/nanoclaw-wikis/sokol-web/` | **Falco** (`ag-41f7c641-8a9c-452f-9cd8-8c6ecc4aa696`) — stakeholder-facing agent for the sokolpisek.cz committee, built 2026-08-19. Deliberately isolated: OneCLI agent **pre-created** as `secretMode: selective` with only the secrets assigned to it — Anthropic, plus the GitHub token below (pre-creation is the point — `ensureAgent` would otherwise create it at first spawn with `all`, which injects Gmail send+modify, Drive, Tasks and GitHub; verified 200-vs-401 against Clawie on all three). `cli_scope: disabled`, no MCP servers, no destinations, `model: sonnet`, and an **explicit** skills list `["wiki","agent-browser","whatsapp-formatting","reactions"]` — not `all`, because `self-customize` must not be reachable by an agent talking to people outside the household. The skills list has no `ncl` verb; it was written straight to `container_configs.skills`. Its wiki (`~/nanoclaw-wikis/sokol-web/`) is mounted with `--container wiki` (→ `/workspace/extra/wiki`, which its instructions assume) and is a **curated** root, separate from Clawie's `projects/sokol` tree, which keeps the sensitive material (finances, security posture, notes about the stakeholders). The boundary is the mount, not the prompt. **Wiring** (two rows, both to this agent group; replay with `ncl wirings create`, then `ncl wirings update` — create is idempotent and returns an existing row unchanged, so the update is what corrects a pre-existing one): (1) WhatsApp group "Sokol Web" (look up its `messaging_group_id` with `ncl messaging-groups list`; the group itself needs `--unknown-sender-policy public` so committee members are not held for approval) — `engage_mode: pattern`, `ignored_message_policy: accumulate` (ncl defaults to `drop`, which would hide the conversation from Falco and from the control channel), `session_mode: agent-shared`, and the pattern `\b[Ff][Aa][Ll][Cc](?:[Oo]|[Aa]\b|[Uu]\b|[Ee][Mm]\b|[Ůů][Vv])|@[Cc][Ll][Aa][Ww]\b|@<bot phone digits>\b`. `mention` mode was wrong: it honours only a platform @-mention and silently ignores the stored pattern, so for three months nobody could address Falco by name (fixed 2026-11-18). The pattern covers the Czech forms (Falco, Falca, Falcu, Falcem, Falcův, Falcovi) and the native @-mention pill: the adapter rewrites a tag of the bot's LID to `@<ASSISTANT_NAME>` (install-wide, `Claw`), and a phone-addressed tag stays `@<bot phone digits>`. `@Claw` is safe here only because Falco is the sole agent wired to this group. Known over-match: "falcon". (2) Discord control channel — `pattern` `.`, `agent-shared`, so it shares Falco's session and sees the group conversation. Both rows must be `agent-shared`: live, the WhatsApp row is still `shared` and the two only share a session because WhatsApp spoke first; on a rebuild with mixed modes, whichever channel speaks first decides whether they split. Destinations come from the wirings, not from `ncl destinations`. **GitHub:** OneCLI secret "GitHub (Falco)" — fine-grained PAT on `Bartunek/sokol-v2` only (contents/PRs read, issues read+write, expires 2027-11-14). Order matters on a rebuild: first move Clawie from `all` to `selective` (every secret except Falco's + all app connections via `PUT /api/agents/<id>/connections`), then create the secret and assign it to Falco alone — with two `api.github.com` secrets, any agent in `all` mode gets an arbitrary one of them. New secrets and connections must then be assigned to Clawie explicitly. The token acts as Honza, so issues Falco files appear under his name; its instructions limit it to creating issues and comments, and require a dedupe search, a "Zapsal Falco podle…" footer, and never mentioning `@jbs-clawie`. |
| `groups/dm-with-honza/paper.py` + `paper/` (`rmapi`, `pylib/`, `upload.mjs`) | reMarkable 2 bridge for Clawie. **Read:** Go `rmapi` v0.0.34 (static binary, runs in the image as-is — no Dockerfile change) downloads the raw notebook; vendored `rmc` 0.3.0 + `rmscene` 0.6.1 (pure-Python, `pip --target`) render `.rm` v6 → SVG → chromium → PNG, which the agent reads with vision. **Write:** `rmapi-js` 14 via `paper/upload.mjs`, **not** Go rmapi — every rmapi write (`put`/`mkdir`/`rm`) fails `400 invalid root schema` against the current cloud; fixed on rmapi master 2026-08-18 (PR #77, commit `74a8e2ec`) but unreleased, so switch back to one binary once a release lands after that. `upload.mjs` does the device→session token exchange itself rather than calling rmapi-js's `remarkable()`: that helper authenticates with a **bodyless POST**, and the OneCLI gateway forwards it without a `Content-Length` (it strips the header even when set explicitly), so the auth host answers `411 Length Required`. A `{}` body passes proxied or not; the client is then built with `session(token)`. Symptom if this regresses: reads work, uploads fail with `auth`, and only inside a real spawn — a hand-launched `docker run` has no proxy env and cannot reproduce it. `upload.mjs` also forces `dns.setDefaultResultOrder('ipv4first')` — the cloud's AAAA record is unreachable from the container and Node otherwise stalls 10s per request and hangs. Cloud token: `~/.rmapi-nanoclaw/rmapi.conf` (mode 600, host-only, mounted at `/workspace/extra/.rmapi`) — a device token from a one-time pairing code, re-pairing is operator-only. Group deps (`marked`, `rmapi-js`) **must** be installed with `pnpm install --ignore-workspace` in the group folder: a plain `pnpm add` relinks `node_modules/*` to the repo-root store, which is not mounted into the container, silently breaking `imapflow` and the IMAP helper too. |
| `groups/*/.claude/agents/advisor.md` (all three groups) | Advisor subagent (Opus) for second opinions. Loaded as a **project**-scope agent because the container's cwd is `/workspace/agent` and the Claude provider sets `settingSources: ['project','user','local']`. Verified that `claude@2.1.197` reads `.claude/agents` and exposes `subagent_type`. Calling instructions live in each group's `CLAUDE.local.md` (created for `pontee`, which had none). Per-group deltas: the calling agent's name, and a final review bullet — GitHub PR house rule for `dm-with-honza`, blast-radius-on-people for `family`/`pontee`. Subagents do **not** inherit the parent's transcript — the caller must pass context in the Task prompt. |

## Installed channel files customized beyond their `channels`-branch baseline

Re-copying these from `channels` destroys the diff shown — and as of 2.2.0
`/update-nanoclaw` does exactly that on every run (see the golden rules).
Reapply afterwards from [docs/local-patches/](local-patches/README.md).

| File | Local delta vs `channels` | Summary — see `git log -- <file>` |
|------|---------------------------|-----------------------------------|
| `src/channels/github.ts` | ~90 lines ([patch](local-patches/github-adapter-customizations.patch)) | GitHub **App** auth (not PAT), explicit `botUserId` self-filter (or bot loops on its own comments), PR-context enrichment wrapper, `gh` CLI. `GITHUB_BOT_USERNAME` must be the **bare app slug** (no `[bot]`) and tracks the app's display-name slug — update it if the app is renamed. Reapplied on top of the branch's `GITHUB_DEFAULTS` declaration in 2.2.0. |
| `src/channels/whatsapp.ts` | ~25 lines ([patch](local-patches/whatsapp-adapter-customizations.patch)) | **One delta remains as of 2.3.0 (2026-09-14):** inbound media handed to the host as inline base64 so it stages into the session inbox. The branch writes to a global `DATA_DIR/attachments` and reports `localPath: attachments/<file>`, which renders to the agent as `/workspace/attachments/<file>` — a path **nothing mounts**, so media downloads fine and is then silently unreadable. Mounting the global dir is the wrong fix: it is shared by every agent group and would hand Falco every chat's attachments. Per-session staging is the isolation boundary. **Absorbed upstream during the 2.3.0 update and no longer carried locally:** the per-agent `senderName` prefix inside the adapter, and inbound emoji-reaction forwarding (`messages.reaction`) — both verified present on `upstream/channels` by diffing the refreshed file. Previously upstreamed: `sentMessageCache` echo-dedup, `state.creds.me` pairing gate, true-logout-only creds clearing, shared/dedicated-number mode. See [local-patches/README](local-patches/README.md#history). |
| `src/channels/whatsapp.test.ts` | synced from branch | Not in the `add-whatsapp` copy list even though `whatsapp.ts` is, so a refresh updates the adapter and strands the test — broke `pnpm run build` (TS2554) during the 2.2.0 update. Re-take it from `upstream/channels` whenever the adapter is refreshed. |

## Related

- Deeper per-topic notes live in the assistant's memory (`chat-sdk-bridge-attachment-fix`,
  `github-channel-app-auth`, `whatsapp-adapter-customization`).
- `docs/BRANCH-FORK-MAINTENANCE.md` documents upstream's own branch/fork layout
  (a different concern from this fork's local drift).
