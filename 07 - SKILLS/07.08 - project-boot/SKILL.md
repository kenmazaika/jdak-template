---
name: "project-boot"
description: "Project start ritual: registry to PROJECT.md to decisions to BALL, restate in 5 bullets, ask the one blocking decision."
base: true
---

# project-boot

## When to use
A new thread about an existing project, or when the user says "boot X" / "what's left on X".

## Steps
1. Set `<vault>` to the directory that contains `BALLS.md`. It may be the current repository root or
   a `Vault/` child of the workspace. If more than one candidate exists, ask which vault to use.
   Read `<vault>/BALLS.md` to find the project. If ambiguous, ask which one — one question, no preamble.
2. Read that project's `<vault>/<project-path>/PROJECT.md` → objective, done, next, blocked.
3. Read `<vault>/<project-path>/decisions.md` (why) FIRST, then `<vault>/<project-path>/BALL.md`
   (state + open decisions) — the QBall resume order.
4. Restate in exactly five bullets: objective · done · next · blocked · open decisions. Every claim cites a path.
5. Ask for **the one missing decision** that unblocks progress. Nothing else.

## Rules
- Never scan chat history for project state — files are the source of truth.
- If `<vault>/<project-path>/PROJECT.md` is missing, note it and offer to generate it from
  `<vault>/<project-path>/BALL.md`.
- Flag any ball whose `updated` is older than 30 days.

## Output
Five bullets plus one question. No essay.
