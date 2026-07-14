# Rollup Skill — Design

Date: 2026-05-14
Status: Approved pending review

## Purpose

Reduce weekly Opus token burn on long sessions by making it cheap and habitual
to (a) capture a structured handoff before compaction or session end, and (b)
resume work in a fresh session without re-deriving context. The structured
handoff replaces re-exploration with facts; that is where the token saving
comes from.

## Invocation

`/rollup [checkpoint|finalize|load]`

- Bare `/rollup` — prompts for mode
- `checkpoint` — write/update rollup, then offer `/compact` (stay in session)
- `finalize` — write final rollup, recommend ending the session
- `load` — read the most recent open rollup for the current cwd into context
  at the start of a new session

## Storage

Auto-detect on each invocation:

1. Run `bd list --status open >/dev/null 2>&1`. Exit code 0 → beads mode.
2. Else → file mode at `.claude/notes/rollup-<slug>.md` in the project root.

### Beads mode

- One bd issue per task. Created on first `checkpoint`.
- Title: short task slug (e.g. `dc-migrate-haproxy-cutover`)
- Description: the rollup template (overwritten each checkpoint)
- Each checkpoint also `bd comment add`s a one-line dated note — preserves
  history without bloating the description
- `finalize` → `bd close <id>`
- `load` → `bd list --status open` filtered to cwd; picks most recent; reads
  description + last 3 comments

### File mode

- Path: `.claude/notes/rollup-<slug>.md`
- One file per task, updated in place
- Each update prepends a timestamped section to the top
- `finalize` writes `Status: done` and renames to `rollup-<slug>-done.md`
- `load` picks the most recent non-`-done` file in `.claude/notes/`

### Slug derivation

The skill asks Claude (in-session) to propose a short kebab-case slug from
the task at hand. Default if Claude cannot infer: `session-YYYYMMDD-HHMM`.

## Rollup template

```markdown
# Rollup — <YYYY-MM-DD HH:MM> — <slug>

**Goal:** <one sentence>

**Status:** in-progress | blocked | done

**Done:**
- <bullets with file paths>

**Next:**
- <concrete next action>

**Decisions (with why):**
- <decision> — <rationale>

**Avoid:**
- <failed approach or dead end>

**Key paths & commands:**
- <files, scripts, env vars, URLs>

**Open questions:**
- <needs user input / external info>
```

Each field exists to save tokens in the next session by replacing exploration
with a fact. No prose summary; bullets only.

## Triggers (reminders)

Four mechanisms, all enabled:

### 1. Skill description

Frontmatter `description:` says "Use proactively at natural task boundaries,
before `/compact`, or when a session is long". Claude will surface it.

### 2. SessionStart hook

`~/.claude/hooks/rollup-session-start.sh`

- Detects backend in cwd (beads vs file)
- If at least one open rollup exists for cwd:
  emit `additionalContext` suggesting `/rollup load`
- Otherwise no-op (silent exit 0)

### 3. UserPromptSubmit hook

`~/.claude/hooks/rollup-prompt-submit.sh`

- Reads current session JSONL path (from CLAUDE_SESSION_FILE or stdin JSON)
- Computes: file size in KB, count of unique assistant message IDs (turns)
- Threshold: turns > 150 OR size > 2 MB
- Rate limit: only fire if (current_turns - last_fired_turn) >= 50
- State file: `~/.claude/state/rollup-reminders/<session-id>.json`
  containing `{"last_fired_turn": <int>}`
- When firing: emit
  `{"hookSpecificOutput":{"additionalContext":"Session has N turns / M KB. Consider /rollup checkpoint."}}`

### 4. PreCompact hook

`~/.claude/hooks/rollup-pre-compact.sh`

- Always emit `additionalContext` reminding to consider `/rollup checkpoint`
  before compaction
- Non-blocking (does not prevent /compact)

## Settings change

Patch `~/.claude/settings.json` to add a `hooks` block:

```json
"hooks": {
  "SessionStart": [
    {"hooks": [{"type": "command", "command": "/home/michael/.claude/hooks/rollup-session-start.sh"}]}
  ],
  "UserPromptSubmit": [
    {"hooks": [{"type": "command", "command": "/home/michael/.claude/hooks/rollup-prompt-submit.sh"}]}
  ],
  "PreCompact": [
    {"hooks": [{"type": "command", "command": "/home/michael/.claude/hooks/rollup-pre-compact.sh"}]}
  ]
}
```

Existing `permissions` and `env` blocks preserved.

## Non-goals

- No automatic `/compact` execution. Skill *offers* it but never runs it.
- No global memory writes. Per-task notes do not belong in always-loaded
  global memory.
- No automatic invocation of the skill (only the hooks remind; the user
  still invokes `/rollup` manually).
- No status line entry. (Optional follow-up.)

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Hook script slow → laggy prompts | Bash-only, no jq for hot path beyond turn-count; cache results; budget < 50ms |
| Nag fatigue | 50-turn re-fire interval; threshold tuned to skip routine tasks |
| Stale state files accumulate | Hook writes only when firing; `~/.claude/state/` can be wiped any time |
| Beads issue conflicts in shared repo | `bd` already namespace-aware; one issue per task slug; collisions surface naturally |
| File mode litters `.claude/notes/` | `finalize` renames to `-done.md`; user can prune |
| User in a non-git, non-beads dir | File mode falls back to `<cwd>/.claude/notes/`; creates dir as needed |

## Testing checklist

Before declaring built:

1. `/rollup checkpoint` in a beads-init'd project — issue created with full template
2. `/rollup checkpoint` again — description updated, comment appended
3. `/rollup checkpoint` in a non-beads dir — `.claude/notes/rollup-<slug>.md` written
4. `/rollup finalize` — beads issue closed / file renamed to `-done.md`
5. `/rollup load` in a fresh session — most recent rollup loaded as context
6. UserPromptSubmit hook fires at 150 turns and again at 200, not at 175
7. SessionStart hook silent when no open rollup; mentions one when present
8. PreCompact hook fires before `/compact`

## Open implementation questions

None. Proceed to implementation plan.
