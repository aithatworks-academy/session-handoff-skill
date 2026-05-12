# Session Handoff Skill

A Claude Code skill that gives every coding session a clean start and a clean end.

- **Start** of a session: reads the most recent handoff in `docs/sessions/`, summarizes prior context, and offers a one-click "next session prompt" so you resume work without retyping the goal.
- **End** of a session: writes a new handoff document capturing what shipped, what's next, open questions, and constraints. The next session picks up exactly where this one left off.
- **Auto-offer**: when work naturally concludes (tests passed, feature shipped, no further asks), the skill politely asks if you want to wrap up - never forces it.

Stop losing context between Claude Code sessions. Stop re-explaining what you were doing yesterday.

---

## Author

Built by **[AI That Works Academy](https://aithatworks.academy/)**.

Source repo: [github.com/aithatworks-academy/session-handoff-skill](https://github.com/aithatworks-academy/session-handoff-skill)

---

## Install

Clone this repo into your Claude Code skills directory:

```bash
git clone https://github.com/aithatworks-academy/session-handoff-skill.git ~/.claude/skills/session-handoff-skill
```

Then move (or symlink) the inner `session-handoff/` folder so Claude Code can find it:

```bash
mv ~/.claude/skills/session-handoff-skill/session-handoff ~/.claude/skills/session-handoff
```

That's it. Claude Code auto-discovers skills under `~/.claude/skills/`.

To verify, start a new Claude Code session and ask:

> "What skills do you have available?"

You should see `session-handoff` in the list.

---

## Usage

There are three ways to invoke this skill. Pick whichever feels natural.

### 1. Explicit slash invocation

```
/session-handoff start
/session-handoff end
```

- `start` reads the latest handoff in `docs/sessions/` and briefs you.
- `end` writes a new handoff for today's session.
- `/session-handoff` with no argument asks you which one.

### 2. Natural language

Just say what you mean. Any of these will trigger the skill:

**Start phrases:**
- "continue from last session"
- "pick up where we left off"
- "start from where we left"

**End phrases:**
- "wrap up the session"
- "finish session"
- "end session"
- "close out this session"
- "shall we finish the session"

### 3. Auto-offer

When you complete a substantial unit of work (feature shipped, bug resolved, tests green) and have no further asks pending, the skill will proactively ask:

> "Shall we finish the session and write a handoff to `docs/sessions/`?"

Say yes to wrap up, or ignore it - the skill will not nag.

---

## What a handoff looks like

Handoffs live in `docs/sessions/` with the filename pattern:

```
YYYY-MM-DD-HHMM-<type>-<slug>.md
```

For example: `2026-05-06-1830-feature-trigger-system.md`.

Each handoff contains:

- **Next session prompt** - a 2-4 sentence ignition block in your voice that the next session can execute directly.
- **Session context** - date, type (feature, bugfix, refactor, design, chore), goal.
- **Current state** - what shipped, concretely.
- **Files touched** - actual paths modified.
- **What's next** - the immediate next task. The most important section.
- **Open questions** - decisions you deferred.
- **Constraints to remember** - invariants the next session must respect.
- **Suggested first question** - the single most load-bearing decision to open with.

The full template is in `session-handoff/handoff-template.md`.

---

## Why this matters

Most coding sessions end with you closing the laptop and the entire context evaporating. The next day you spend 20 minutes re-discovering "where was I?". This skill turns that into a 30-second briefing.

Built-in guardrails:

- Never overwrites an existing handoff (filename collisions fail loudly).
- Never commits without your approval.
- Always shows you the draft before writing.
- Never guesses prior session content - always reads the file.

---

## License

MIT. Use it, fork it, share it. Attribution to [AI That Works Academy](https://aithatworks.academy/) appreciated but not required.
