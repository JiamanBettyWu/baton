---
name: handoff
description: Create a decision-aware end-of-session handoff when the user explicitly asks to pause or hand off work. Sweep loose ends, update the project's current-state and journal files, propose lasting non-obvious facts for LEARNINGS.md, and commit only the handoff records.
disable-model-invocation: true
---

# Handoff

Run this workflow only when the user explicitly requests a handoff. Weave any
extra context or notes from the user's request into the record.
If these instructions are truncated, read the rest of this file through
"Report back" before acting. Never push without checking "Push policy" below.

## Where to write

1. If the project documents its own session-notes convention, check the active
   project instruction files (for example, `AGENTS.md` and `CLAUDE.md`) for
   rules about session logs, current-state pointers, or post-session sweeps.
   **Follow that convention exactly** — same files, same format, same length
   rules. If multiple active files define conflicting conventions, ask which
   one is canonical instead of combining them. User-level instructions count
   only when they explicitly define a convention for all projects.
2. Otherwise, use the default convention: **`TODO.md`** (forward-looking,
   kept current) and **`SESSIONS.md`** (append-only dated journal), both at
   the project root.
   - If they don't exist, initialize them from the templates below. **Both
     files are mandatory after a handoff — never skip TODO.md because there
     are no pending tasks.** The session-start hook injects TODO.md and reads
     the journal for its latest entry, and TODO.md's load-bearing section is
     "Current state" (which always has content), not the task list. With
     nothing pending, write the current-state pointer and put "(nothing
     pending)" under "Pick up here".
   - **The journal is local-only by default.** Session narratives collect
     private detail (local paths, names, dead ends), so they should not reach
     a shared or public remote unless the owner chooses that. When this
     handoff *creates* the journal in a Git repository, add the journal file
     and its archive directory to `.gitignore` — `SESSIONS.md` and
     `sessions/` by default, or the project's own names if its convention
     renames them — and say so in the report-back. `TODO.md` stays committed.
     Skip this step only when the user asks for the journal to be committed.
   - **Never change a journal that is already tracked.** The project
     committed it on purpose, and untracking it deletes the file from every
     other clone on their next pull. Untrack one only when the user asks, and
     warn them first that past entries stay in the Git history.
   - If a `TODO.md` already exists with a different structure, do not
     overwrite it — graft the missing sections (Current state, Open
     decisions) into it and say so.
   - **`LEARNINGS.md`** (what is true here that is not obvious) is a third,
     optional file at the project root. It is committed, like `TODO.md`. A
     handoff creates it only when the user confirms a first entry; see
     "Maintain LEARNINGS.md" below.

## Before writing: sweep the session

Take a proactive pass over the session's loose ends first, so nothing silently
drops. Fold what you find into the files below — don't just mention it in chat:

- **Loose ends → TODO.md "Pick up here":** uncommitted or stashed changes, new
  `TODO`/`FIXME` markers added this session, failing or skipped tests left
  behind, unmerged branches, half-finished threads.
- **Attention items → TODO.md "Needs attention":** anything blocked on the repo
  owner — *you, or whoever runs this on their own project* — a decision to make,
  a risky assumption baked into the code, a breaking change, or a
  secret/credential that was touched. This is a flag, not a fork — distinct from
  "Open decisions", which is option-and-recommendation shaped.
  - **Trivially-safe hygiene fixes** (a missing `.gitignore` line, a typo'd
    doc link — one-liners with no behavior change) may be *offered inline* in
    the report-back instead of parked as a flag: state the fix, ask, apply on
    approval in a separate commit. Anything with judgment in it stays a flag.
- **Documentation drift → update when traceable, else flag:** if the session
  changed behavior, flags, or APIs, check whether README / CHANGELOG / other
  docs went stale.
  - **When the drift is caused by *this session's own changes* and the fix is
    unambiguous, update the doc** — you have the context and it's traceable to
    what you just did. Change only what drifted (don't rewrite surrounding
    prose), and add the file to the handoff commit by path.
  - **Otherwise — drift you can't trace to this session, or a fix that's
    ambiguous — flag, don't edit.** List it under "Needs attention" and offer
    to update; editing here would mean guessing at intent or history you don't
    have.
- **Oversized Scratch items → flag for extraction:** TODO.md is injected whole
  at every session start, so it must stay lean. If a "Scratch" item has grown
  past ~10 lines or sprouted internal structure (sub-sections, multiple bold
  headers), it's a document wearing a bullet point's clothes. Flag it under
  "Needs attention" and offer to extract it to its own file (e.g.
  `docs/<idea>.md`), leaving a one-liner in Scratch: title, one-sentence hook,
  link. Flag, don't auto-move — whether an idea deserves promotion is the
  owner's call, and a silent relocation is easy to lose.
- **Learning candidates → ask now, before any file is written:** look for
  facts from this session that pass the test in "Maintain LEARNINGS.md"
  below. If there are any, **stop here, list them, and wait for the user's
  answer.** Do not write the journal, `TODO.md`, or the commit first and
  offer the candidates in the report-back: by then the handoff commit is
  made and the learning is left out of it.

## What a handoff does

**Append to `SESSIONS.md`** (new dated entry at the top, below the header —
but first check whether the journal needs rotating; see "Rotate SESSIONS.md
when it grows" below):
a narrative of what happened this session — what shipped (with PR/commit
refs), what was tried and abandoned (and why), and every decision **with its
reasoning**. Write it to be readable months later by someone mining it for a
blog post or resuming a parked thread. This file is history: never edit or
delete old entries.

**Refresh `TODO.md`** — this file is current state, overwritten each time:

- **Current state:** ~3 sentences max — what just happened, any open manual
  follow-ups, then a link to SESSIONS.md for detail.
- **Open decisions:** for each, the question, options with trade-offs, your
  recommendation, what/who it's blocked on, and outcome-dependent next steps
  ("If A: … / If B: …, including what gets reverted"). Number decisions
  sequentially for the life of the project (D1, D2, …). Write them so the
  user can paste the section into a message to their team.
  - **What qualifies.** An open decision is a question whose answer changes
    what gets built and that **cannot be settled yet** — missing evidence, or
    someone else's call. If it already has costed options, a recommendation and
    a definition of done, it is **work**, not a decision: put it wherever the
    project tracks work (issue tracker, backlog, task list) and leave a pointer.
    A decisions section that collects tasks is the most common reason TODO.md
    outgrows its length budget, and TODO.md is injected whole at every session
    start.
  - Omit the section entirely when nothing is genuinely unsettled — an empty
    heading invites the next handoff to refill it.
- **Parked decisions:** one line per decision the user chose to set aside,
  written by the decide workflow:
  `- **D<n>: <question>** — revisit when <trigger>. See PARKED.md.`
  The full record of each lives in `PARKED.md` (or the file the project's
  convention names). Carry these lines over unchanged; a refresh must not drop
  them, expand them back into full blocks, or fold them into "Open
  decisions". Parking or withdrawing a decision is the user's call and goes
  through the decide workflow — never do it yourself because a decision looks
  stale; flag it under "Needs attention" instead. If this session shows a
  revisit trigger has fired, flag that under "Needs attention" and offer to
  reopen the decision: move its section from `PARKED.md` back under "Open
  decisions" with the same number, remove its line here, and add `PARKED.md`
  to the handoff commit by path. Omit the section entirely when nothing is
  parked.
  - **Decisions already marked as parked.** If `TODO.md` carries parked
    decisions in another shape — a "parked", "on hold", "backlog", or "later"
    label, or a note on a block still sitting under "Open decisions" — bring
    them into this layout during the refresh. Tell the user which ones you
    found, move each block into its own section of `PARKED.md` (create the
    file with a `# Parked decisions` heading if it is missing), add
    `- **Parked:** <date> — <reason>` and `- **Revisit when:** <trigger>`
    lines to it, and leave the one-line pointer here. This is a change of
    format, not a new decision: keep the wording and the number (give it the
    next number if it has none), and write "not recorded" for a missing date,
    reason, or trigger instead of inventing one. Note the move in the journal
    entry with the numbers, and add `PARKED.md` to the handoff commit by path.
- **Needs attention:** flags for the repo owner surfaced by the sweep above.
  Omit the section entirely when there's nothing to flag.
- **Pick up here:** the next 2–3 concrete actions. Not a backlog.
- Remove lines that referenced now-finished work. Resolved decisions leave
  TODO.md entirely — their record is the journal entry that resolved them.
  A parked decision is not resolved: it keeps its one line, and its full
  record stays in `PARKED.md`.

## Maintain LEARNINGS.md

`LEARNINGS.md` holds what is true in this project that is not obvious:
environment quirks, tooling behavior, setup steps that were hard to work out.
The journal answers "what happened, and when"; this file answers "what do I
need to know before I work in this area". In a fresh clone the local-only
journal is absent, so this file is the only accumulated knowledge a new
checkout gets.

**Test for an entry:** would a new session waste time rediscovering this? A
fact that is obvious from the code, or that matters only to this session, does
not belong.

**Propose, wait, then write.** This is a question to the user in the middle
of the handoff, like the confirmation before a journal rotation. Ask it
before writing any handoff file, and continue only after the answer:

1. Collect candidates from the session. On the handoff that would create the
   file, also look at `TODO.md` "Needs attention" for items that are lasting
   facts, not only pending actions. If the file already exists, also read
   the themes this session worked in and check their entries against what
   the session showed: an entry the session disproved is a candidate for an
   `Outdated as of` line, and one the session re-checked is a candidate for
   a `Verified` line. Propose these with the new entries.
2. **Screen each candidate for private detail.** The file is committed while
   the journal is local-only, so an entry must hold no person's name, no
   path outside the repository, no secret, and nothing about another project.
   Reword the candidate so the fact survives without the detail; if it
   cannot, leave it in the journal and do not propose it.
3. Show the user the candidates, each with the theme it would go under, and
   wait. Write the ones they confirm, in the same handoff, so that
   `LEARNINGS.md` is in the handoff commit and the journal entry can cite
   it. If they decline all of them, go on without the file. With no
   candidates, ask nothing and write nothing; never create an empty file.
4. A fact copied from "Needs attention" stays there too, for as long as it
   still needs the owner's action. Copy, do not move.

**Adding an entry.** Read the index first. Put the entry under the theme
whose scope phrase fits, as `- **<YYYY-MM-DD>** — <fact>`, newest last. Start
a new theme only when no scope phrase fits, and add its index line: the theme
name plus a short phrase saying what belongs there. That phrase is what stops
near-duplicate themes, so write it for the next reader. Update the index
whenever a theme is added, renamed, or removed.

**Nothing is deleted.** A stale gotcha is worse than none, but the file is
also a record of what was hard:

- When this session shows an entry is no longer true, add a line under it:
  `Outdated as of <YYYY-MM-DD>: <what is true now>`. The entry stays.
- When this session re-checks an entry and it still holds, add
  `Verified <YYYY-MM-DD>` under it.
- Entries may move between themes. Wording and dates stay unchanged.

**A `LEARNINGS.md` that already exists in another shape.** Projects keep
dated logs, findings reports, and other files under this name.

- Never restructure, regroup, or prune it without asking.
- If its header declares rules (for example "append-only"), follow them: add
  new entries in the file's own format, and correct a wrong entry by
  appending a dated correction, as in the journal.
- If the project's instruction files name a different file for lessons or
  gotchas, use that file and its format instead.

**When it grows.** Before adding entries, check the length
(`wc -l LEARNINGS.md`, or the theme file's length after a split). Past ~500
lines, a file in the theme-first shape above is split into
`learnings/<theme-slug>.md` files, with `LEARNINGS.md` kept as the index. A
file in any other shape is not split: mention its length and leave it alone.
**Announce the split and confirm first**, as with journal rotation, then
**read [references/learnings-split.md](references/learnings-split.md) and
follow it exactly.** Do not split from memory: the procedure includes a check
that no line was lost. Nothing is deleted to make room.

**Journal and learnings do not repeat each other.** The journal entry tells
the story and cites the learning ("recorded in LEARNINGS.md under <theme>");
it does not restate the fact.

## Rules

- **Be specific.** `path/to/file.py:123`, branch names, ticket IDs, exact
  commands. "Fixed the bug" is useless three weeks later.
- **Write identifiers out in full, as they exist.** Table, column, file,
  branch, and ticket names appear verbatim — `analytics_prod.daily_events_v3`,
  not "the analytics table" — so the journal stays greppable. When an entry
  records a selection ("the three slowest queries", "the flaky tests"), also
  name the inputs behind it: the query, command, or criteria that produced
  that list. A selection without its criteria can't be re-derived or audited
  later.
- **Tag unverified claims.** When a claim records a *reading* of data or code
  rather than a tested or observed result, mark that claim `(unverified)` —
  ideally with the source: "falls back to the Git root `(unverified — read
  from hooks/session-start.sh, not exercised)`". Tag the specific claim, not
  the whole entry; entries usually mix tested results and readings. Don't tag
  defensively — the tag marks the read-vs-tested distinction, not general
  uncertainty.
- **Keep private detail out of committed files.** With the default
  local-only journal, `TODO.md` is committed and the journal is not, so the
  two are not equally private. Before writing `TODO.md`, check
  `git check-ignore -q TODO.md`; when it is not ignored, `TODO.md` holds no
  secret, no path outside the repository (a home-directory or
  machine-specific path), and no person's name unless the reader needs to
  know who a decision or flag is waiting on. Put the detail in the journal
  entry and point at it: "the export path is in SESSIONS.md 2026-07-10". If
  the existing `TODO.md` already carries such detail, do not rewrite it
  silently; flag it under "Needs attention". `LEARNINGS.md` has its own,
  stricter screen (see "Maintain LEARNINGS.md").
- **Correct, never edit.** When this session disproves an earlier journal
  entry, the new entry says so explicitly — "corrects 2026-07-10: the hook
  does not fall back to the Git root; …" — citing the entry by date. The old
  entry stays unchanged as history, but the correction stops the error from
  propagating. Also check whether the corrected claim leaked into TODO.md's
  current state, and fix it there. If it is an entry in `LEARNINGS.md`,
  propose an `Outdated as of` line under that entry.
- **Point to history, don't inline it.** Work is not linear — when a next
  step resumes an older thread, cite the journal entry by date ("see
  SESSIONS.md 2026-07-10") instead of re-summarizing it.
- **Capture the non-obvious** in the journal entry: environment quirks, dead
  ends explored, assumptions baked into the code. The ones a later session
  would have to rediscover are also learning candidates (see "Maintain
  LEARNINGS.md"); once one is confirmed and written there, the journal cites
  it.
- **Don't duplicate the project's own knowledge files.** If the repo keeps a
  decisions/lessons/ADR doc and this session already recorded something there,
  the journal cites it ("principles recorded in docs/lessons_learned.md §13–16")
  and keeps only the *narrative* — what happened and in what order. Two prose
  copies of the same decision will drift.
- **D-numbers are project-lifetime and never reused.** Next number = highest
  D-number ever used + 1 — resolved decisions leave TODO.md, and parked ones
  keep their number, so check the journal
  (`find . -maxdepth 2 -type f \( -path './SESSIONS.md' -o -path './sessions/*.md' -o -path './TODO.md' -o -path './PARKED.md' \) -exec grep -hEo 'D[0-9]+' {} + | sort -u`)
  before numbering a new one. This avoids unmatched shell globs when no
  archive directory exists and requires at least one digit after `D`. A
  local-only journal is missing from a fresh clone, so also check the commit
  subjects there: `git log --format=%s | grep -Eo 'Decision D[0-9]+' | sort -u`.
- Keep TODO.md under ~100 lines; the narrative lives in SESSIONS.md. **If it
  exceeds that, the overflow is usually concrete work masquerading as state** —
  move the work out (see "What qualifies" above) rather than compressing the
  prose. Compression buys a handful of lines; moving three tasks out buys
  thirty, and leaves what remains readable.

## Templates (for initializing a project)

`SESSIONS.md`:

```markdown
# Session log

Reverse-chronological journal — one dated entry per working session: what got
done, what was decided and why. History only; for what to do next see
[TODO.md](TODO.md).

---

## <YYYY-MM-DD> (<one-line session title>)

<What shipped this session, with commit/PR refs.> <What was tried and
abandoned, and why.> <Each decision with its reasoning.>

<For a multi-thread session, break the narrative with bold sub-labels —
e.g. **The redesign (the real decision):** … — one per distinct phase or
decision.>
```

Keep entries as flowing narrative, not form fields — the journal is written
to be mined months later (blog posts, resuming parked threads), and prose
with occasional bold sub-labels reads better than bulleted fields. Full
identifiers, `(unverified)` tags, and "corrects <date>: …" lines (see Rules)
belong in that narrative.

`TODO.md`:

```markdown
# TODO

Forward-looking state. Session history lives in [SESSIONS.md](SESSIONS.md).

## Current state

**As of <YYYY-MM-DD> (latest session):** <~3 sentences + open manual
follow-ups. Detail in [SESSIONS.md](SESSIONS.md).>

## Open decisions

### D1: <one-line question>
- **Options:** A) <option — trade-off> B) <option — trade-off>
- **Recommendation:** <which and why>
- **Blocked on:** <who/what, since when>
- **If A:** <next steps> · **If B:** <next steps, incl. what gets reverted>

## Parked decisions

<Omit this whole section when nothing is parked.>
- **D2: <one-line question>** — revisit when <trigger>. See PARKED.md.

## Needs attention

<Omit this whole section when nothing needs flagging.>
- ⚠️ <thing blocked on the repo owner — a risky assumption, a breaking change,
  a secret that was touched, a doc that went stale>

## Pick up here

1. <first concrete action next session>
2. <second>
```

`LEARNINGS.md` (created only with a confirmed first entry):

```markdown
# Learnings

What is true in this project that is not obvious. Test for an entry: would a
new session waste time rediscovering this? This file is committed, so entries
hold nothing private: no names, no paths outside the repository, no secrets.

How to keep this file:

- Find the theme in the index and add the entry under it as
  `- **<YYYY-MM-DD>** — <fact>`. Start a new theme only when no scope phrase
  fits, and add its index line.
- Never delete an entry. When one stops being true, add a line under it:
  `Outdated as of <YYYY-MM-DD>: <what is true now>`. When one is re-checked
  and still holds, add `Verified <YYYY-MM-DD>`.
- Entries may move between themes; wording and dates stay unchanged.

## Index

- **<Theme>** — <short scope phrase: what belongs under this theme>

## <Theme>

- **<YYYY-MM-DD>** — <the fact, with full identifiers>
```

The header carries the upkeep rules on purpose. An agent asked mid-session to
"add that to learnings" has not loaded this skill, and the header is the only
instruction it sees. Keep the header when editing the file.

## Rotate SESSIONS.md when it grows

**Before** appending this session's entry, check the journal's length
(`wc -l SESSIONS.md`). If it already exceeds ~500 lines, rotate — but
**announce it and confirm first; never move files silently:**

1. Tell the user: "SESSIONS.md is <N> lines — archiving it to `sessions/` and
   starting a fresh journal." Proceed once they're on board.
2. `mkdir -p sessions` and
   `git mv SESSIONS.md sessions/<oldest-date>--<newest-date>.md` — the date
   range of the archived entries, so history stays greppable by date. If
   `git check-ignore -q SESSIONS.md` exits 0, the journal is local-only: use
   plain `mv` instead, since `git mv` would fail or stage an ignored file,
   and confirm `git check-ignore -q` also exits 0 for the archived file. If it
   does not, add the archive directory to `.gitignore` before going on, or
   the commit step would publish the archive.
3. Start a fresh `SESSIONS.md` from the template, with a pointer line under the
   header: "Older entries archived in [`sessions/`](sessions/)."
4. Write this session's entry as the first entry of the fresh file.

Rotate the whole file in one move rather than splitting entries by hand — that
can't drop content. History stays greppable with
`grep -rn . sessions SESSIONS.md`. Rotation is a navigability/git-hygiene step,
not a context-cost one: the SessionStart hook never loads the journal body, only
its latest entry's date.

## Commit the handoff

After writing, commit the handoff so the record is durable — **even on a
repo's first handoff, when the files are new and untracked.** With the default
local-only journal, this commit carries `TODO.md` and the journal stays on
disk only:

- **Before staging, check whether the project keeps these notes local-only.**
  Run `git check-ignore -q <path>` on each file this handoff wrote. Exit 0
  means the path is ignored; exit 1 means it is not; any other exit code is an
  error, not "ignored".
  - An ignored file is one the project keeps local-only: **leave it out** of
    both `git add` and the commit pathspec below, and report it as skipped.
    Commit the remaining files as usual. If every file is ignored, skip the
    commit entirely — unless this handoff added the journal lines to
    `.gitignore`, in which case commit `.gitignore` alone (see below).
  - **Never force it:** no `git add -f`, and no `--no-index` on the check.
    Without `--no-index`, an already-tracked file reports as not ignored even
    if it matches a pattern, which is correct here — the project committed it
    on purpose.
- Stage **only** the files this handoff wrote or updated (`TODO.md`,
  `SESSIONS.md`, `LEARNINGS.md` and any `learnings/` files if entries were
  added or the file was split, plus any doc the sweep updated under the
  traceable-drift rule above). `git add` them by path — this is what picks up new, untracked files
  the first time. **Never `git add -A`**: a handoff must not sweep unrelated
  working-tree changes into the commit.
- If this handoff added the journal lines to `.gitignore`, add `.gitignore`
  to the commit by path — unless `.gitignore` already had other uncommitted
  changes, in which case leave it out of the commit and say so, because
  `--only` would sweep those changes in.
- If you rotated the journal, the `git mv` already staged the rename; also
  `git add` the fresh `SESSIONS.md` so both the archive and the new file land in
  the commit.
- Commit with an explicit pathspec containing every non-ignored file this
  handoff wrote:
  `git commit --only -m "Handoff: <session title>" -- <TODO-path> <journal-path> [<other-written-paths>...]`.
  The message uses the same title as the new SESSIONS.md entry. `--only`
  prevents files staged before the handoff from leaking into its commit;
  never use a plain `git commit` for this workflow.
- If the user also wants substantive changes committed, commit them
  **separately and first**. Keep the handoff commit docs-only.
- If the project isn't a git repository, skip this silently.

## Push policy

Skip pushing and asking if there's no handoff commit, no remote, or a
user or project instruction against pushing.

1. Resolve Git's push target separately from the upstream. On the current
   branch, run `git for-each-ref --format='%(push:remotename) %(push) %(upstream:remotename) %(upstream)' "$(git symbolic-ref HEAD)"`.
   Use the push remote, which can be a fork. If the push ref is blank,
   check `remote.<remote>.push` and `push.default`. With the default
   `simple` policy and no explicit refspec, propose the local branch name
   on the fork or, without an upstream, on the configured or sole remote.
   If detached, pushing is disabled, the target is ambiguous, or you can't
   verify the range, stop and report why.
2. Verify a single push URL (`git remote get-url --push --all <remote>`)
   and check its live heads (`git ls-remote --heads <push-url>`). **Before pushing
   or asking, show the remote and branch and list each outgoing commit** with
   `git log --oneline <live-tip>..<handoff-sha>`. For a new branch, list
   `git log --oneline <handoff-sha> --not <live-tips...>` (all if none).
3. Push automatically **only** when active project instructions say to push
   handoffs and the handoff is the sole commit going to an existing upstream
   with matching remote, branch and fetch URL (`git remote get-url <upstream-remote>`).
   Otherwise end the report by asking whether to push and **wait for a yes**.
   Explain any destination difference without displaying URL credentials.
   Name any extra commits, even under an automatic rule. Mention a missing
   upstream or new remote branch in the question.
4. Recheck after approval and ask again if the destination or range changed.
   Use `git push --no-follow-tags --recurse-submodules=no <remote> <handoff-sha>:refs/heads/<branch>`.
   Never force-push. Report rejection and leave the local commit intact.
   Confirm success only if `git ls-remote --heads <push-url> refs/heads/<branch>`
   returns the exact handoff SHA. Report a mismatch or failed check without retrying.

## Report back

- The "Open decisions" section verbatim (if any) so they can copy it for their team.
- Anything the sweep surfaced for their action — the "Needs attention" items,
  any docs you auto-updated under the traceable-drift rule, and any stale docs
  you flagged but left for them to confirm.
- Which learnings you added, marked outdated, or verified, and under which
  theme; and which candidates you held back because they could not be
  written without private detail.
- Which files you touched, whether you rotated the journal or split
  `LEARNINGS.md`, the commit SHA (if any), and which git-ignored paths were
  left out of the commit. Include the push result or finish with the
  pending push question, if applicable.
