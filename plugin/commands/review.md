---
description: Code review of the local git state with Codex (multi-round, stateful findings)
argument-hint: '[--scope auto|working-tree|branch] [--base <ref>] [--path <file-or-dir>]... [focus areas...]'
allowed-tools: mcp__counterpoint__*, Read, Glob, Grep, Bash(git:*)
---

Run a Codex code review via the `mcp__counterpoint__review` MCP tool, following the review protocol in the counterpoint skill.

Argument handling:
- If $ARGUMENTS contains `--scope <value>` or `--base <ref>`, pass them as the `scope` / `base` tool parameters.
- Each `--path <file-or-dir>` goes into the `paths` array parameter — path-based review of the listed files/directories as they exist on disk, independent of git state (use this for already-committed code or whole modules). If the user names files or directories to review without flags, treat those as `paths` too.
- Any remaining text in $ARGUMENTS is the `focus` parameter (optional review focus areas).

Protocol (see the counterpoint skill's "Review mode" section for the full rules):
1. Call `mcp__counterpoint__review` with the parsed parameters.
2. Parse the JSON findings from the response. Summarize them in chat — one line per finding (`id severity file:line — title`), plus the verdict. Mark findings whose `origin` is `pre-existing` (a real bug in the surrounding code that predates this change) — Codex reports these as full findings, and they are real bugs, not dismissable because they were already there. The user cannot see the raw MCP result.
3. **Verify each finding** before accepting it, per the skill's "Verify before accepting" section: (a) Read/Grep the cited locations and confirm the claim holds; (b) check whether the flagged behavior is intentional or already decided — decisions earlier in this conversation, CLAUDE.md / AGENTS.md, project notes (e.g. MEMORY.md), comments, and `git blame` / `git log -S` on the cited lines. Classify: real / false positive / already decided (cite the source) / uncertain — and say so in chat. A `pre-existing` finding is verified the same way; being pre-existing is not grounds to treat it as a false positive, but evidence of intent is. Never silently reopen a settled decision because Codex questioned it.
   Before the first round, if the conversation or project notes contain decisions relevant to the scope, pass them to Codex in `focus` as "settled decisions / intentional behavior — do not re-flag".
4. This command is **review-only**: do NOT fix anything unless the user asks. If there are false positives or you have pushback, send a follow-up round via the `reply` parameter so Codex re-evaluates and updates finding statuses.
5. If the user wants findings fixed automatically, point them to `/counterpoint:review_loop`.

Do NOT delegate to `codex-rescue` or any other Codex agent — the persistent thread is what makes multi-round review work.
