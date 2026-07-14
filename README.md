# Rollup — a Claude Code skill

**Author & maintainer:** Michael Rauch ([@everythingwebza](https://github.com/everythingwebza))
**License:** [MIT](./LICENSE) — © 2026 Michael Rauch

Durable, structured **session handoffs** for Claude Code. When a session grows
long, `/rollup` captures a compact, structured handoff to a durable location
(beads if initialized, otherwise a local markdown file) so a fresh session
resumes without paying the re-read tax on a giant transcript.

Two commands, that's all:

- `/rollup` — write/update the handoff for the current work. Safe to run
  repeatedly; it upserts. Run it before `/compact` or `/new`, at milestones, or
  when ending a session.
- `/rollup resume` (alias `/rollup load`) — load the newest handoff and continue.

## Install

Copy the skill into your Claude Code skills directory:

```bash
git clone https://github.com/everythingwebza/claude-rollup-skill.git
cp -r claude-rollup-skill ~/.claude/skills/rollup
```

Or symlink it so updates are live:

```bash
ln -sfn "$(pwd)/claude-rollup-skill" ~/.claude/skills/rollup
```

Then invoke `/rollup` from any Claude Code session.

## Contents

| File | What |
|---|---|
| [`SKILL.md`](./SKILL.md) | **The skill itself — authoritative.** How `/rollup` behaves. |
| [`DESIGN.md`](./DESIGN.md) | Original design record (2026-05-14). Historical; where SKILL.md and DESIGN.md differ, SKILL.md wins. |
| [`LICENSE`](./LICENSE) | MIT. |
| [`AUTHORS`](./AUTHORS) | Authorship. |

## Attribution

Authored and maintained by **Michael Rauch**. Under the MIT license you're free
to use, modify, and redistribute this skill, **provided the copyright notice and
license text are retained** in all copies and derivatives (see `LICENSE`).
