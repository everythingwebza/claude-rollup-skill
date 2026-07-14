---
name: rollup
description: Use when a Claude Code session has grown long (>150 turns or >2MB transcript), before /compact or /new, at task milestones, or when ending a session you intend to resume later. Captures a durable structured handoff so a fresh session can resume without re-deriving context from a giant transcript.
---

# Rollup

Capture a structured handoff for the current task to a durable location (beads if
initialized, else a local markdown file), so a future session resumes without
paying the re-read tax on a giant transcript.

## Two commands — that's all

- `/rollup` — **write/update** the handoff for the current work. Run it before
  `/compact` or `/new`, at milestones, or when ending a session. Always safe to
  run repeatedly; it upserts.
- `/rollup resume` (alias `/rollup load`) — **load** the newest handoff and continue.

There is no `checkpoint` / `finalise` / `seal` mode. `/rollup` always upserts.
Whether the **work** is done is recorded in the `Status:` field — never by which
command you ran. Running `/rollup` does not mean the work is finished, and the
session ending does not change `Status:`.

## Anchor to the project root FIRST (before any other step)

Every command below — backend detection, the `.claude/notes/` globs, `bd list` —
resolves **relative to the current directory**. The bash cwd drifts into subdirs
during a session, and a subdir is often its own git repo with its own (or no)
`.claude/`. If you run rollup commands from a subdir you get silent wrong
answers: on **resume** the `.claude/notes/` glob finds nothing → "no rollup
found" (false negative); on **write** you create a stray `.claude/notes/` in the
subdir → handoffs fragment and the next session at the root never sees them.

**So before doing anything else, `cd` to the Claude project root and run every
rollup command from there.** Determine the root in this priority order:

1. `$CLAUDE_PROJECT_DIR` if set and non-empty.
2. Else the **primary working directory** shown in your environment context at
   session start (this is the canonical root — it does NOT change when bash cwd
   drifts).
3. Else walk **up** from `$PWD` to the nearest ancestor that contains a
   `.claude/` directory:
   ```bash
   d="$PWD"; while [ "$d" != "/" ] && [ ! -d "$d/.claude" ]; do d="$(dirname "$d")"; done
   echo "$d"   # project root (has .claude/), or / if none found
   ```

**Do NOT use the git root** to find the project root — a subdir can be its own
repo while the actual Claude project root is not a git repo at all (they
routinely differ). Once resolved, `cd "<root>"` and keep all rollup file paths
absolute under `<root>/.claude/notes/`.

## Determine storage backend

After anchoring at the root (above), run `bd list --status open >/dev/null 2>&1`.
Exit 0 → **beads mode**. Else → **file mode**. Do this once per invocation.

---

## `/rollup` — write

### Step 1 — slug + prev

In a monorepo or any project with parallel workstreams, the most recent rollup
may belong to a different stream than the work you just did. **Always confirm
the slug with the user before writing** — never silently reuse the previous
slug, never silently fork a new one.

Procedure:

1. **List recent rollup slugs.** Pull open + closed rollup beads (or recent
   files in file mode), sorted by updated_at desc, top ~8:
   ```bash
   { bd list --status open -n 0 --json; bd list --status closed -n 0 --json; } 2>/dev/null \
     | jq -rs 'add | map(select(.labels//[]|any(.=="rollup")))
               | sort_by(.updated_at//.updated//"") | reverse
               | .[0:8] | .[] | [.id, .status, .title, (.updated_at//.updated//"")] | @tsv'
   ```
2. **Derive a candidate slug** from THIS conversation's subject matter — short,
   kebab-case, ≤30 chars. In a monorepo, prefix with the dominant module
   (`db-…`, `group-api-…`, `branch-site-…`, `iso8583-…`) so streams are
   self-labelling.
3. **Ask the user once** via a single AskUserQuestion call. Frame it as:
   "Best fit looks like `<candidate>`. Use it, pick one of the recent slugs
   (list), or supply a different one." Include the top 3-4 recent slugs with
   one-line context (their `Goal:` or first heading) so the user can recognise
   them.
4. Skip the ask ONLY if the user has already named the slug verbatim in the
   current turn ("rollup the db work", "make this the `group-api-iso8583`
   rollup"). Inferring intent is not enough — they must have said the slug
   or unambiguously named the stream.

Then:

- **Same slug as an existing rollup bead** (open or closed) → UPDATE that bead
  in place. If closed, reopen it so it becomes the single active open rollup.
- **New slug** → write a new bead. Set `Prev:` to the previously-newest rollup
  whose slug differs from this one.

Fallback if the user defers entirely: `session-YYYYMMDD-HHMM`. Only stamped into
`Prev:` when *creating a new-slug* record (an update keeps its existing `Prev:`).

### Step 2 — fill the template

**Bullets only, no prose.** Drop empty headings rather than write "N/A".

```markdown
# Rollup — <YYYY-MM-DD HH:MM> — <slug>

**Goal:** <one sentence>
**Status:** in-progress | blocked | done   <!-- the WORK's status, independent of running /rollup -->
**Prev:** <id/filename of the rollup this continues, or `none`>
**Worktree:** <worktree path — only for a git-worktree feature stream; omit otherwise>
**Branch:** <git branch for this stream — only for a worktree stream; omit otherwise>

**Done:**
- <completed items, with file paths where relevant>

**Next:**
- <concrete next action for the resuming session>

**Decisions (with why):**
- <decision> — <rationale>

**Avoid:**
- <failed approach / dead end>

**Key paths & commands:**
- <files, scripts, env vars, URLs the next session needs>

**Open questions:**
- <items needing user input or external info>
```

Every entry exists to replace future exploration with a fact.

### Step 3 — promote durable decisions (so batons don't die in the rollup)

A rollup is **transient**: `/rollup resume` is the *only* thing that ever loads
it. Any fact that outlives THIS task must live where a fresh session sees it
**automatically**.

There are two promotion targets, with different shapes:

**(a) `bd remember` — for facts/gotchas/decisions that should be in context every
session.** In a beads project the `bd prime` SessionStart hook auto-injects every
memory's full text, so memories need no pointer to be seen.

Scan the `Decisions` / `Avoid` sections. For each item durable beyond this task
(architecture, a hard-won gotcha, a user decision):

- Search first (`bd memories <keyword>`), then `bd remember "<insight>"` — or
  `bd remember --key <key> "<...>"` to **update in place** when it supersedes an
  existing memory. Don't duplicate.
- Keep each memory **tight** — every memory loads every session, so context cost
  scales with count. `bd forget <key>` stale ones.
- Replace the rollup line with a one-line pointer to the memory/spec.

**(b) CLAUDE.md — for project-level conventions, build/test commands, module
layout, and "how to work in this repo" guidance.** Memories are for *facts you'd
look up*; CLAUDE.md is for *the operating manual any agent needs on arrival*.

Every `/rollup` invocation must do a quick CLAUDE.md skim:

1. Read the project-root CLAUDE.md (and the nearest subdir CLAUDE.md if cwd is
   inside a module that has its own). Bound the read — top-level headings + any
   section the session touched. Do NOT exhaustively read everything.
2. Ask once whether anything from this session belongs in CLAUDE.md. Trigger
   updates for:
   - A build/test/lint command you discovered or had to figure out.
   - A new module/subdir entry point or a renamed module.
   - A convention the user explicitly endorsed in this session (commit style,
     branch naming, code patterns).
   - A repo-wide gotcha that would burn the next agent (env var, hidden config,
     non-obvious dependency).
   - A section that is demonstrably stale (file paths that no longer exist,
     commands that no longer work).
3. If yes: propose the diff inline via AskUserQuestion (or a brief patch), wait
   for confirmation, then edit CLAUDE.md. If no: state "CLAUDE.md skim — no
   updates needed" in one line and move on.

Skip the skim only when the rollup is *purely* a status update with no new
conventions, commands, or repo-shape changes (e.g. "I ran the verify, it passed,
closing the bead"). When in doubt, skim.

(Non-beads project: same `bd remember` / CLAUDE.md split applies — facts go in
the always-loaded CLAUDE.md (since there are no memories), conventions go in
CLAUDE.md; never only in the rollup.)

### Step 4 — write to storage

**Beads.** Find the existing bead for this slug, across **open and closed** (match
BOTH title AND the `rollup` label, so a colliding non-rollup title is never hit):

```bash
{ bd list --status open -n 0 --json; bd list --status closed -n 0 --json; } 2>/dev/null \
  | jq -rs 'add | map(select(.title=="<slug>" and (.labels//[]|any(.=="rollup"))))
            | sort_by(.updated_at//.updated//"") | reverse | (.[0].id // empty)'
```

> **`-n 0` is mandatory.** `bd list` defaults to `-n 50`; past 50 issues of a
> status the newest rollup silently falls outside the window and a stale one gets
> loaded (this bit us once). Every `bd list … --json` in this skill MUST pass `-n 0`.
> **bd flag gotcha:** `-t` is `--type`, NOT `--title`. A long multi-line `-d` is
> fragile under shell quoting — write the markdown to a temp file and pass
> `--body-file`. Verify afterwards (a silent failure prints no id).

- **Found** → `bd update <id> --body-file <tmpfile>`, then
  `bd comment <id> "<YYYY-MM-DD HH:MM>: <one-line summary>"` (the command is
  `bd comment <id> "text"` — there is NO `add` subcommand and NO `-m` flag;
  for a long/multi-line comment use `bd comment <id> --file <tmpfile>`). If it
  was closed, reopen it so it is the single active open rollup (`bd reopen <id>`
  or `bd update <id> --status open`).
- **New slug** → write markdown to a temp file, then
  `bd create --title "<slug>" --type task -p 2 -l rollup --body-file <tmpfile>`.

Then **supersede within this slug only** — keep exactly one open rollup *per
stream*, never one globally. The update-in-place / reopen above already collapses
same-slug duplicates, so there is normally nothing left to close.

**Do NOT close rollups belonging to other slugs.** The beads backend is a single
shared Dolt server that every worktree of every project writes into, so a global
"one open rollup" sweep closes concurrent worktree streams' live handoffs — a real
bug (see `worktree-parallel-features-design.md`). Multiple open rollups across
different slugs is expected and fine; the `/rollup resume` picker already
disambiguates them.

Only if you need to clean up genuine same-slug duplicates (e.g. a stray from
before this fix), scope the close strictly to this slug and keep the bead you just
wrote (`<id>`):

```bash
bd list --status open -n 0 --json \
  | jq -r --arg slug "<slug>" --arg keep "<id>" \
      '.[] | select((.labels//[]|any(.=="rollup")) and .title==$slug and .id!=$keep) | .id' \
  | xargs -r -n1 bd close
```

A superseded rollup stays loadable (resume reads closed too) and is reachable via
the new rollup's `Prev:`.

**File mode.** Path `<root>/.claude/notes/rollup-<slug>.md` — `<root>` from the
anchoring step, NOT the bash cwd (create the dir if needed).

- **Exists** → prepend a new `## <YYYY-MM-DD HH:MM>` section above existing content
  (preserve history).
- **New** → write the full template; set `Prev:` to the previously-newest
  `rollup-*.md` filename.

(No `-done.md` rename — `/rollup` no longer finalises; resume just loads the
newest file.)

### Step 5 — post-action

Show the user the rollup. Remind them: "Run `/compact` or `/new` when ready;
`/rollup resume` next session to pick this back up." Do **not** run `/compact` or
`/new` yourself. Do **not** set `Status: done` unless the underlying work is
actually complete.

---

## `/rollup resume` — load

**Beads.** Load the newest rollup, **open or closed** (resuming in a new session
must see superseded/closed ones). `-n 0` required:

```bash
{ bd list --status open -n 0 --json; bd list --status closed -n 0 --json; } 2>/dev/null \
  | jq -s 'add | map(select(.labels//[]|any(.=="rollup"))) | sort_by(.updated_at//.updated//"") | reverse
           | .[] | [.id,.status,.title,(.updated_at//.updated//"")] | @tsv'
```

Prefer the most recent **open** rollup (the active one); else the most recent
closed. This `-n 0` query, sorted by `updated_at`, is **authoritative**.
Cross-check git only as a **weak** signal:

```bash
git log --oneline -20 | grep -i 'rollup): '
```

Beads commits lag the parent-repo git (Dolt / staged `.beads/issues.jsonl`), so
git naming the **same or older** slug is expected — proceed with the bd result.
Only investigate if git names a slug **newer** than the bd query returned. Never
let git override a more-recent `-n 0` bd result.

**File mode.** `ls -t "<root>/.claude/notes/"rollup-*.md 2>/dev/null` → newest
(`<root>` from the anchoring step — a relative glob from a subdir silently finds
nothing and reports "no rollup found").

Then:

- **0 results** → tell the user no rollup was found for this cwd.
- **1 candidate total in the listing** → load it without asking (description +
  last 3 comments in beads; full file in file mode), state concisely what's
  resumed, and continue.
- **2+ candidates updated within the last ~14 days** (regardless of status) →
  **ask which to resume**, even when the newest is unambiguous by timestamp.
  Different slugs are different workstreams in a monorepo; the most recently
  touched stream is not necessarily the one the user is sitting down to
  continue. Show id / slug / status / updated_at + the first heading or
  `Goal:` line so each is recognisable. The user can pre-empt the picker by
  saying "/rollup resume <slug>" or "resume the db rollup" — match verbatim
  against the slug list, no question needed.

A closed/superseded rollup is the **normal, intended** way for a dormant stream
to be resumed — do NOT frame picking one as "confirming you want to resume
sealed work"; it is not an anomaly.

Follow the loaded rollup's `Prev:` **only on demand** — when you hit a "why did we
decide X?" gap, `bd show <prev-id>` that one record. Do not bulk-reload history.

## Common mistakes

- Running rollup commands from a subdir instead of the anchored project root —
  the bash cwd drifts; a subdir's relative `.claude/notes/` glob silently finds
  nothing (false "no rollup found" on resume) or creates a stray fragmented
  notes dir on write. Resolve `<root>` first; never trust `pwd` or the git root.
- Prose instead of bullets — the template is tight on purpose.
- "N/A" in empty sections — drop the heading.
- Running `/compact` or `/new` yourself — only the user does that.
- Silently reusing the previous rollup's slug, or silently forking a new one —
  Step 1 mandates a single user-facing slug confirmation in monorepos.
- Skipping the CLAUDE.md skim (Step 3b) — repo-level conventions discovered
  this session quietly rot if not promoted.
- Auto-loading on resume when 2+ recent rollups exist across different slugs —
  show the picker; "newest by timestamp" is not the same as "the stream the
  user came here to continue."
- Leaving durable decisions only in the rollup — promote them to `bd remember`
  or CLAUDE.md (Step 3). Resume is the only thing that ever loads a rollup.
- Setting `Status: done` just because you ran `/rollup` — that field tracks the
  WORK, not the command.
- Omitting `-n 0` on any `bd list … --json` — the silent 50-row cap loads a
  stale/wrong rollup.
- Bulk-reloading old rollups "for context" — follow `Prev:` one hop only, and only
  when a specific gap demands it.
