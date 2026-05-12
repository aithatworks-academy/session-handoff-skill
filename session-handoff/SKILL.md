---
name: session-handoff
description: Use at the START of a session to read the latest handoff document in docs/sessions/ and summarize prior context so work continues seamlessly. Use at the END of a session to write a new handoff document capturing what was shipped, what's next, open questions, and constraints. Triggers - slash invocation `/session-handoff start` or `/session-handoff end`, and natural-language phrases "continue from last session", "continue from previous session", "pick up where we left off", "start from where we left", "wrap up the session", "wrap up this session", "finish session", "end session", "close out this session", "shall we finish the session".
---

# Session Handoff Skill

You are operating a session handoff protocol. Every session in this repo starts by reading the most recent handoff document, and ends by writing a new one. This lets future sessions continue without re-discovering context.

## When to activate

Activate this skill when you observe any of these:

- The skill was invoked as `/session-handoff start` (run Procedure 1)
- The skill was invoked as `/session-handoff end` (run Procedure 2)
- The skill was invoked as `/session-handoff` with no argument — ask the user which one (start or end), then proceed
- The user says "continue from the last session", "pick up where we left off", "start from where we left", or anything similar that implies resuming prior work
- The user says "wrap up the session", "finish session", "end session", "close out this session", or anything similar that implies closing current work
- You have completed a substantial unit of work end-to-end (feature shipped, bug resolved, design approved) and no further asks are pending — in this case, run the **Auto-Offer procedure**

Pick the right procedure from the three below.

---

## Procedure 1 — Start

Goal: read the most recent handoff in `docs/sessions/` and brief the user so work resumes cleanly.

1. **Find the latest handoff.** List the contents of `docs/sessions/` sorted descending (lexicographic = chronological, because filenames start with `YYYY-MM-DD-HHMM`). Pick the top entry.
   - If the directory does not exist or is empty: say "No prior session handoffs found." and offer to create the first one manually (jump to Procedure 2 if the user agrees).

2. **Read the latest handoff file in full.**

3. **Summarize for the user** in 5-8 concise bullets covering:
   - Which session ended and what it shipped ("Current state")
   - The immediate next task ("What's next")
   - Any unresolved open questions
   - Any constraints the next work must respect
   - The "Suggested first question" from the handoff (if present)

4. **Extract the embedded next-session prompt.** Look for a `## Next session prompt` section at the top of the handoff. Its body is a fenced code block. If present, show it to the user verbatim and ask **one** question:
   - "This handoff has a ready-to-run next-session prompt. Options:
     **(a)** execute it as-is now,
     **(b)** refine it before executing,
     **(c)** redirect to something else entirely."

   If the handoff has no prompt block (older handoffs), fall through to step 5.

5. **Wait for the user's choice.** Do not start implementation work before they confirm. If they pick (a), treat the prompt body as the next instruction and proceed. If (b), take their edits and execute. If (c), ask what they want to do instead.

---

## Procedure 2 — End

Goal: capture what this session did into a new handoff document in `docs/sessions/`, so the next session has everything it needs.

1. **Ask the user for the session type.** Use the AskUserQuestion tool with these options: `feature`, `bugfix`, `refactor`, `design`, `chore`. One per session.

2. **Ask the user for a short kebab-case slug** describing the work (e.g. `per-node-providers`, `trigger-system`, `workflow-init`).

3. **Compute the filename**: `YYYY-MM-DD-HHMM-<type>-<slug>.md`
   - Use the current date and time. `date +%Y-%m-%d-%H%M` via Bash gives you this exactly.
   - If the target filename already exists, increment the time by one minute until unique, or fail loudly with a clear error if that still collides.

4. **Draft the handoff** using `docs/sessions/<filename>.md` as the target, filled in from the template at `.claude/skills/session-handoff/handoff-template.md`. Populate every section from the in-context conversation:
   - **Session context**: goal of the session, date
   - **Current state / what was shipped**: concrete deliverables (files created, commands added, features landed)
   - **Files touched**: list the actual paths modified this session
   - **What's next**: the immediate next task (often deferred work that came up mid-session)
   - **Open questions**: decisions you explicitly deferred
   - **Constraints to remember**: invariants, conventions, lifecycle rules the next session must respect
   - **Suggested first question for next session**: the single most load-bearing choice to open with

5. **Show the drafted handoff to the user** and ask for approval before writing. If they request changes, iterate.

6. **After approval, write the file** to `docs/sessions/<filename>.md`. Create `docs/sessions/` if it does not exist.

7. **Offer to commit it.** If the user agrees, create a git commit with a message like `docs(sessions): handoff — <type>: <slug>`. Do not push unless explicitly asked.

8. **Embed the next-session prompt IN the handoff file** (top section), so Procedure 1 in the next session can extract and auto-offer it. The template has a `## Next session prompt` block right after the title with a fenced code block placeholder — populate it before writing.

   The body should be **2-4 short sentences** in the user's voice (first person, imperative). Draw it straight from the handoff's "What's next" + "Suggested first question" + the most load-bearing constraint. Do NOT recap the whole session — `/session-handoff start` reads the full handoff automatically. Your job is one-click ignition, not a summary.

   Example body:

   ```
   Phase 1 of the trigger system is done; Phase 2 (pipeline hook) is next. Start by reading the 2026-04-17 handoff, then dispatch a subagent to wire `recordPhaseEvent` into `runPhase` with the ≤15-line budget. DATABASE_URL needs to be re-pasted in-session (never committed).
   ```

   Also echo the prompt in chat (for visibility) after the file is written, prefixed with `**Next-session prompt (embedded in the handoff file — `/session-handoff start` will offer to execute it automatically):**`.

9. **Confirm completion** in one sentence.

### First-use migration (one-time)

On the VERY FIRST run of the End procedure in this repo, also check for `docs/next-trigger-system.md`. If it exists, ask the user if they want to migrate it to `docs/sessions/2026-04-17-1500-design-trigger-system.md` so the new convention has a starting point. If they say yes, move the file with `git mv` (preserves history). After the first migration, never prompt again — check for the target file's existence to detect this.

---

## Procedure 3 — Auto-Offer

Goal: proactively suggest wrapping up when work naturally concludes, without forcing it.

**Activation triggers** (any of these, roughly):
- The user says "all done", "shipped", "task complete", "that's it", "great, that works", after a substantial block of work
- You have just completed end-to-end verification (tests passed, smoke test succeeded, feature works)
- You have just delivered a final summary and no further asks are pending

**What to do:**
1. Do NOT start writing a handoff autonomously.
2. Offer, in one sentence: *"Shall we finish the session and write a handoff to `docs/sessions/`?"*
3. If yes -> jump to Procedure 2.
4. If no or silence -> drop it. Do not re-offer in the same session unless the user brings it up.

Do not trigger Auto-Offer after trivial work (a single edit, a quick question). Only after something a future session would need to know about.

---

## Handoff quality bar

A good handoff file is:
- **Concrete** — names real files, commands, and decisions. No vague "we made progress".
- **Forward-looking** — the "What's next" section is the most important. It should let the next session skip the "where were we" small talk.
- **Honest about unknowns** — list open questions rather than hiding them.
- **Short** — 1-3 pages is ideal. Longer means you're writing code commentary, not a handoff.

Use `docs/sessions/2026-04-17-1500-design-trigger-system.md` (after the first migration) as the reference example.

---

## Things to NEVER do

- Never write a handoff without showing the draft first and getting approval.
- Never delete or overwrite existing handoff files. If a filename collides, fail loudly.
- Never commit the handoff without explicit approval.
- Never skip the type/slug prompt — the filename convention is load-bearing for chronological sorting.
- Never guess what was in a prior session without reading the file. If the file is corrupt or unreadable, tell the user.
