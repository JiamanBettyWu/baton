# TODO

Forward-looking state. Session history lives in [SESSIONS.md](SESSIONS.md).

## Current state

**As of 2026-12-22:** Baton 0.6.0 shipped in PR #16 (`20061cd`), and fresh
Claude Code and Codex sessions both reported the new startup version.
Handoff follows project push rules and otherwise asks, while Decide stays
local. Next is issue #17 in a dedicated session (see local `SESSIONS.md`).

## Needs attention

- ⚠️ **Codex truncates the handoff skill.** All three tests at `771b635`
  recovered by reading the rest from disk. The exact limit is unknown.
  The push safeguards are near the end of the file.
- ⚠️ **`docs/baton-learnings-design.md` is still not committed.** This repo
  is public, and the doc names personal projects, a work pattern, and local
  paths. Decide: commit as is, trim the personal parts first, or keep it
  local.
- ⚠️ **The journal has one backup, made 2026-11-14,** in a folder outside
  this repo (named in SESSIONS.md 2026-11-14). Why the journal can be lost
  is in `LEARNINGS.md` under "Git and the journal".
- ⚠️ **Settle the icon before any directory submission.** The validator says
  the listing icon can be set only once, at the first portal submission; the
  docs do not confirm this. The dark outline is faint on dark backgrounds and
  there is no dark variant (Codex has a `logoDark` field). Where Codex shows
  `logo` has not been looked at.
- ⚠️ **Journal rotation is due at the next handoff.** Confirm before moving
  the ignored journal with plain `mv`. Check that the archive stays ignored.
  Still untested live are the learnings split, adding to a pre-existing
  theme, and a deliberate privacy test for committed `TODO.md`.
- ⚠️ **The skill cannot hand off a repo other than the session's own.**
  Cross-repo targeting remains a known edge.
- ⚠️ **Changes made outside this repo on 2026-11-15** are listed in
  SESSIONS.md (the design-session entry): one uncommitted change in another
  repository and one backup folder that can be deleted. Where Codex looks
  for user-level skills is unverified.

## Scratch — not yet promoted

- **why skill — lazy decision archaeology:** answer one "why" question via
  git archaeology, persist the finding to `BECAUSE.md`. Full design in
  [docs/baton-why-design.md](docs/baton-why-design.md).
- **Promotion check, workstream index:** a handoff step that moves
  cross-project material to user level, and a thread index in `TODO.md` so
  old workstreams are found. Parts 2 and 3 of
  `docs/baton-learnings-design.md` (local, see Needs attention). Also not
  built from Part 1: regrouping an existing `LEARNINGS.md` into themes.

## Pick up here

1. In a dedicated session for **#17**, compare Codex truncation on 0.5.0
   and 0.6.0 using clean exports. See `SESSIONS.md` 2026-12-22. Try moving
   initialization templates and journal rotation into references, keeping
   approval and push safeguards visible. Test fresh installs in both hosts.
2. In scratch repos, test the learning approval pause and the final push
   safeguards from `97286e2` with a fork and submodule settings. Also finish
   the Codex Decide tests (park, withdraw, settle) from `SESSIONS.md`
   2026-11-14, the 0.4.1 entry.
3. Pick the next part of the design to build. Part 3 (workstream index) only
   changes `TODO.md` and the hook's wording; Part 2 (promotion check) writes
   outside the repo and needs more care.

**Later —** repeat the git-ignored `TODO.md` handoff in a new scratch repo
and check that it still commits `.gitignore` alone. Earlier plans for wiki
session notes and cross-project trials are in the local journal, 2026-12-22.
Work port: clone on the work laptop, check the company's plugin policy, test, falling
back to the skills-only install from the README if plugins or hooks are
locked down; once proven in daily use, register it on the internal skill
marketplace.
