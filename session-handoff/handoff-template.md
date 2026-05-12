# Handoff: {{TITLE}}

<!--
Fill in every section. Delete any guidance comments before saving.
Keep it concrete, forward-looking, and short (1-3 pages max).
-->

## Next session prompt

<!--
The one-click resume block. `/session-handoff start` in the next session will
extract this, present it, and offer to execute it directly - no copy-paste needed.

Write 2-4 short sentences in the user's voice (first person, imperative)
that name the context, the concrete first ask, and any load-bearing constraint.
Draw straight from "What's next" + "Suggested first question" + top constraint.
Do NOT recap the whole session - /session-handoff start reads the handoff automatically.
-->

```
{{NEXT_SESSION_PROMPT}}
```

---

## Session context

- **Session date**: {{DATE}}
- **Type**: {{TYPE}}   <!-- feature | bugfix | refactor | design | chore -->
- **Goal**: {{GOAL}}   <!-- one-sentence summary of what this session set out to do -->

---

## Current state (what's shipped / in place)

<!--
What did this session actually land? Be concrete - name features, commands,
files, configs. The next session reads this to understand what already works
so it doesn't re-discover.
-->

{{CURRENT_STATE}}

---

## Files touched

<!--
List the actual paths modified or created this session. One line each, with
a short note on the nature of the change.
-->

{{FILES_TOUCHED}}

---

## What's next

<!--
The immediate next task. The single most important section. If the next
session reads nothing else, this is what they need. Describe the work
concretely, not aspirationally.
-->

{{WHATS_NEXT}}

---

## Open questions

<!--
Decisions that came up but were deferred. Each question should be
answerable (yes/no, A/B/C, or a specific value) — if it's too vague to
answer, refine it before writing the handoff.
-->

{{OPEN_QUESTIONS}}

---

## Constraints to remember

<!--
Invariants and conventions the next session must respect. Things like:
lifecycle rules, naming conventions, backward-compat requirements, existing
files that should not be touched, prior design decisions that are load-bearing.
-->

{{CONSTRAINTS}}

---

## Suggested first question for next session

<!--
The single most load-bearing choice to open the next session with. Usually a
decision that unblocks everything else. One question, one sentence.
-->

{{FIRST_QUESTION}}
