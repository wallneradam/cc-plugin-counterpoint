---
name: counterpoint
description: >
  Collaborative review and problem-solving with Codex CLI via the counterpoint MCP server.
  Invoke ONLY when the user explicitly asks — through `/counterpoint`, `/consult`, or a direct
  request for a second opinion. Do NOT invoke proactively, do NOT invoke "before finalizing",
  do NOT treat any other situation as a trigger. EXCEPTION: when the user has turned on
  auto-consult mode via `/consult_on`, consult Codex on every significant decision until
  `/consult_off` (see "Auto-consult mode" section below).
allowed-tools: mcp__counterpoint__*, Read, Glob, Grep
---

# Counterpoint — Collaborative Review with Codex

## When to invoke

**Only when the user explicitly asks.** Examples:

- `/counterpoint <proposal>` — critique mode
- `/consult <question>` — consult mode
- `/counterpoint:review` — review mode (code review of the local git state)
- "Ask Codex what it thinks", "Get a second opinion", "Run this by Codex", "Have Codex review this"

That's it. Do NOT invoke:

- Before finalizing plans
- Before architectural decisions
- When you sense a tradeoff
- Because the situation "feels" non-trivial

If the user did not ask, do not invoke.

## What Codex is — and is not

Codex is a **source of outside perspective**, not an authority. In critique and consult modes it sees only what you put in the prompt; in review mode it inspects the repository itself (read-only). Either way, its observations are **hypotheses for you to validate against the actual code** — not verdicts to apply.

| MCP tool                          | Purpose                                                       |
|-----------------------------------|---------------------------------------------------------------|
| `mcp__counterpoint__critique`     | Review a concrete proposal                                    |
| `mcp__counterpoint__consult`      | Think through an uncertain problem                            |
| `mcp__counterpoint__review`       | Code review of the local git state (structured findings)      |
| `mcp__counterpoint__status`       | Check the active thread and auto-consult state                |
| `mcp__counterpoint__reset`        | Clear the thread (rare)                                       |
| `mcp__counterpoint__consult_on`   | Turn on auto-consult mode (set via `/consult_on`)             |
| `mcp__counterpoint__consult_off`  | Turn off auto-consult mode (set via `/consult_off`)           |

Always use these MCP tools directly. Do NOT substitute `codex-rescue` or any other Codex agent — those create disconnected one-shot sessions and lose the thread memory that makes counterpoint useful.

## Critical: the user does not see Codex's raw response

MCP tool results are visible to **you only**. The user sees nothing of what Codex returned unless you put it in your chat reply.

**Protocol after every counterpoint call:**

1. Write a **short summary in chat** (3–8 bullets, plain prose). Capture: Codex's main points, the strongest concern, anything new it surfaced. Skip filler, skip Codex's section headers, skip restating your own proposal.
2. **Only reference points that appear in your summary** in the rest of your reply. Do not allude to "as Codex noted…" about anything you did not put in the summary — to the user, that reference is invisible context.
3. Then state your reaction: what you accept, what you push back on, and why.

If the summary would be longer than ~10 bullets, your summary is too detailed — compress further. The user wants a digest, not a transcript.

## Reasoning effort

Pass `effort` to control how deeply Codex thinks:

| Effort   | When to use                                                                |
|----------|----------------------------------------------------------------------------|
| `medium` | Default. Most design decisions, API choices, data modeling                 |
| `high`   | Architecture-level decisions, security-critical design, complex trade-offs |
| `xhigh`  | Foundational decisions that are very hard to reverse later                 |

`medium` is the minimum and the default — if unsure, omit `effort`.

## Multi-round debate is the point

A single Codex round is rarely the end of the conversation. The whole reason this plugin exists is **iterative dialogue** — disagreement, clarification, pushback, refinement. The persistent thread means Codex remembers prior rounds; only send the delta in round 2+.

**After each round, decide whether another is worth it.** Continue when:

- Codex raised a concern you have a real counter-argument for — push back and see what it says.
- Codex misread part of the proposal — correct it and ask it to re-evaluate.
- A new angle emerged that neither of you has explored yet.
- You disagree on something material and want to resolve it, not paper over it.

**Stop** when:

- You've converged, or remaining differences are taste/preference.
- Codex's latest response is mostly confirmation without new content.
- The user's original question is sufficiently answered.

There is no fixed round count — but if the conversation ended after Round 1 and you didn't try a second round, ask yourself why. A single back-and-forth is the floor for any non-trivial topic, not the ceiling.

### Round visibility — every round shows up in chat

Each round = one MCP call + one chat-visible summary (per the "user does not see raw response" rule above). The user should see the dialogue evolve: round 1 summary → your pushback → round 2 summary → your reaction → and so on. Do not silently chain rounds and present only a final synthesis — that hides the substance the user is here to see.

If you anticipate ~3 rounds, that's three visible summaries in chat, not one.

### Codex's questions are yours to answer

When Codex asks about the codebase ("does the auth module use JWT?"), **investigate it yourself** with Read/Grep/Glob and feed the answer back in the next round. Do not forward Codex's questions to the user — Codex cannot see the code, you can.

Only escalate to the user when the question is a genuine product/business decision, not a code-fact question.

### Verify before accepting — Codex's points are hypotheses

Codex does not know what you and the user already decided. In critique and consult it sees only the prompt; in review it sees the code, but not the conversation, the project notes, or the reasons behind past choices. So it will sometimes flag deliberate behavior as a defect, or suggest reversing a decision that was made for good reasons. The failure to avoid: accepting such a point at face value, or reopening the old decision without even noticing you are doing it.

Agreement must come from being convinced by substance, not deference to Codex's confident tone, structure, or severity labels. Before reacting to any Codex point, run these checks:

1. **Does the claim hold?** Read the relevant code yourself. Confirm the behavior Codex describes actually exists and actually causes the stated problem — do not take quoted code, line numbers, or described behavior on trust.
2. **Is it already decided or intentional?** Before calling something a problem, look for evidence that it is deliberate:
   - earlier decisions in this conversation
   - `CLAUDE.md` / `AGENTS.md` and any project memory or notes (e.g. `MEMORY.md`) — search them for the topic, do not rely on what you remember
   - comments, docs, README, and tests that cover the behavior
   - the history of the cited lines: `git blame`, `git log -S<snippet>` / `git log -L`, and the commit messages found there
3. **Is the risk real here?**
   - **Specificity** — does it apply to *this* code, or is it generic best-practice?
   - **Evidence** — does Codex have grounds, or is it extrapolating from the prompt alone?
   - **Real vs. theoretical risk** — would this actually happen here?
   - **Misunderstanding** — did Codex misread part of the proposal?

Give every point an explicit verdict in your chat summary, so the user sees the filtering:

- **confirmed** — the claim holds and nothing shows it is deliberate
- **rejected** — fails a check; say which and why ("doesn't apply here because…")
- **already decided** — cite the source ("CLAUDE.md says …", "commit `abc1234` chose this because …", "we decided this earlier in this session")
- **uncertain** — say what would settle it

**When a point hits an already-made decision:**

- Do not treat it as a defect and do not silently reopen the decision. Tell Codex in the next round, with the source, so it can withdraw or re-evaluate.
- Reopen only if Codex brings **new evidence that the decision's premise no longer holds** (the constraint is gone, the code around it changed, a concrete failure it causes). Even then, raise it with the user as an explicit question — "Codex challenges decision X because Y; we chose X because Z" — instead of reversing it yourself. The user's earlier decisions outrank Codex's opinion.

**Prevent it up front:** in the first call on a topic, include a short "Settled decisions / intentional behavior" list — whatever the user decided or the project documents as deliberate that falls within the scope — so Codex takes it as given. For review, pass it via `focus`. Codex remembers the thread, so state each item once.

### Scope discipline — Codex's framing is not your scope

Common failure mode: Codex wraps technical content in unrequested workstream/phase/sprint framings, and you adopt it because it looks structured. **The user's original ask defines the scope.** Strip out workstreams, phases, rollout plans, research programs that the user did not request — keep only the technical substance.

If Codex's framing genuinely adds value, surface it as an explicit option to the user, do not silently inherit it.

### Continuing a round

Codex remembers everything. Send **only the delta**:

- Critique: "Addressed X by [change]. Kept Y because [reason]. On Z — I think it doesn't apply because [specific reason]. Still open: [if any]."
- Consult: "Leaning toward [X] because [reason]. Not convinced by [your suggestion] because [reason]. Still unsure about [aspect]."

## Review mode

`mcp__counterpoint__review` is a real code review — not a proposal critique. The scope is either git-based (`auto`: working tree if dirty, else branch diff against the default branch; or explicit `scope`/`base`) or path-based (`paths`: the listed files/directories as they exist on disk, independent of git state — for already-committed code, whole modules, or anything a diff can't express). Codex inspects the code itself with read-only access. The response is structured JSON: `verdict` (approve/needs-attention), `summary`, and `findings` with stable ids, `origin` (`in-change`/`pre-existing`), severity (P1/P2/P3), file/lines, confidence, body, recommendation.

Codex reports **pre-existing bugs too**: a real defect it finds in the surrounding code, even if this change did not introduce it, is a full finding (marked `origin: pre-existing`) — "it was already there" is never grounds to omit or dismiss it. Verify and weigh these exactly like in-change findings — including the intent check: a pre-existing finding is dismissed when evidence shows the behavior is deliberate or already decided, never merely because it is old.

**Protocol:**

1. Call the tool (pass `focus` for specific concerns; `effort` as for other modes).
2. Summarize in chat: verdict + one line per finding (`id severity file:line — title`), flagging any `pre-existing` ones. The user does not see the raw result.
3. **Verify every finding** before treating it as real, following "Verify before accepting" above — read the cited code AND check whether the behavior is intentional or already decided (CLAUDE.md, project notes, comments, `git blame` / `git log -S`). Confidence scores are heuristic. Classify each as real / false positive / already decided / uncertain, and say so in chat.
4. Review calls are **review-only** by default — do not fix findings unless the user asks.
5. Multi-round: after fixes or when you disagree, call `review` again with `reply` (fix report and/or pushback, addressed by finding id). Codex re-inspects the current code — it verifies claimed fixes itself — and returns every prior open finding with a status: `resolved`, `still-open`, `revised`, or `withdrawn`, plus `new` ones. Withdrawn findings stay withdrawn; do not re-litigate them.

The persistent thread is what makes this better than one-shot reviewers: false positives are rejected once, fixes are verified in context, and finding ids stay stable across the whole conversation.

For an autonomous review → verify → fix → re-review cycle, use the `/counterpoint:review_loop` command — never improvise your own loop inline.

## Final synthesis

When the debate converges, give the user a brief wrap-up:

**Critique:**
- Final plan (what you'll do)
- New angles Codex surfaced that genuinely changed the plan
- Codex points you rejected and why
- Any unresolved disagreements

**Consult:**
- The decision
- What Codex contributed that shaped it
- What you rejected and why
- Open questions still worth flagging

The synthesis is **your** mediated judgment, not Codex's opinion echoed back.

## Auto-consult mode

A binary, user-toggled mode that flips counterpoint from manual to always-on for this session.

- The user enables it by running `/consult_on` (calls `mcp__counterpoint__consult_on` — writes a flag file in `CLAUDE_PLUGIN_DATA`).
- The user disables it by running `/consult_off`.
- Check the current state with `mcp__counterpoint__status` if you are unsure — it reports `autoConsult: true|false`.

**While auto-consult mode is ON:**

- Before every implementation plan, design decision, or significant code change → call `mcp__counterpoint__consult` with the proposal.
- Before every architectural choice or non-trivial trade-off → call `mcp__counterpoint__critique`.
- Exceptions: trivial single-line edits, direct execution of an already-consulted plan, or when the user explicitly says "skip"/"just do it".
- All other counterpoint rules still apply: **summarize Codex's response in chat after every call**, defend your position against generic points, strip out unrequested workstream/phase framing, pursue multi-round dialogue when there is real disagreement.

**Important distinction:** Auto-consult mode is *user-controlled*, not model-driven. Claude does not turn it on or off based on heuristics — only the user does, via the slash commands. Do NOT try to be clever about "should I consult here?" outside auto-consult mode; outside it, follow the explicit-invocation-only rule above.

## Session persistence

The MCP server keeps a persistent Codex thread per session. Within a session, every call resumes the same thread — Codex sees prior debates and accumulates project context. Only call `reset` when switching to an unrelated project or when the thread becomes confused.

## Error handling

If an MCP call fails (Codex not installed, timeout, etc.):

- Tell the user what failed.
- Suggest `npm install -g @openai/codex` if Codex is missing.
- Continue without counterpoint — note that the decision was not stress-tested.
