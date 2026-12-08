---
name: design-memory
description: Turns the design and taste corrections a user made during a UI session, including their hand edits, into durable rules with reasons in the project's DESIGN.md, so the next agent does not repeat the mistake. Use when a UI session is ending, when the user says "remember this", "capture my feedback" or "update DESIGN.md", or after the user restyled or hand-edited agent-built UI.
---

# Design memory

The user corrected the agent's taste. Make each correction a rule that outlives the session. Propose first; write only the rules the user signs off on.

## Rules

- **Record the user's choices, not yours.** Never add generic best practices as if the user said them.
- **Give every rule a reason, and flag guesses.** When the user didn't say why, mark the proposed reason `(inferred)` and ask.
- **Generalize to the right level.** Not the one-off ("make the Save button 8px lower"), not the absurdly universal ("make it look good"). A rule should apply to the next screen the agent builds.
- **Skip** functional bugs and one-screen content changes (copy, data, a single image).
- **Check existing rules.** Read DESIGN.md first. Merge duplicates; flag conflicts and ask which wins.
- **Write on approval only**, then show the diff.

## Workflow

### 1. Collect corrections

Gather from the session:

- Messages where the user rejected, restyled, or redirected a design choice.
- Edits the user made by hand: check `git diff` and `git log` for changes to styles, markup, and tokens that the agent did not make.
- Repeated nudges on the same thing, which signal a rule.

Done when each correction is listed with the user's own words or the diff hunk behind it.

### 2. Draft candidate rules

For each correction, write one rule: a bold imperative sentence, a "Why:" line, and the aspect it belongs to.

| Aspect | Examples of what belongs |
|--------|--------------------------|
| Typography | faces, sizes, weights, line length |
| Color | palette, contrast, accents, dark mode |
| Surfaces | radius, borders, shadows, texture |
| Spacing & layout | density, rhythm, alignment, grid |
| Motion | what moves, speed, easing, what stays still |
| Interaction | states, feedback, hit areas, affordances |

Add other sections if a rule fits none.

### 3. Report and stop

Show a table. Do not edit any file yet.

| Source correction | Rule | Why | Goes in |
|-------------------|------|-----|---------|
| "<user's words or diff>" | **Rule sentence.** | reason, or `(inferred) ...` | DESIGN.md > Section (new / merge with existing) |

List skipped corrections with a one-line reason each. Ask the user to approve, edit, or drop each row, and to answer the questions on inferred reasons.

### 4. Write

After approval, add only the approved rules to `DESIGN.md` at the project root (create it if missing). Show the diff.

Entry format:

```markdown
## Typography

**Headlines use the serif display face, never the UI sans.**
Why: the user wants editorial warmth; the sans read as a generic dashboard.
<!-- 2026-12-07: "this looks like every SaaS site" -->
```

The HTML comment (date and the user's words) is optional but useful for later disputes.

### 5. Make sure DESIGN.md is read

Check the project's `CLAUDE.md` and `AGENTS.md`. If neither points to DESIGN.md, propose adding a line:

> Read DESIGN.md before you build or change any UI.

Add it only with approval.

## Done when

- Every approved rule is in DESIGN.md under the right section, with a Why.
- No rule is duplicated or contradicts another.
- DESIGN.md is referenced from CLAUDE.md or AGENTS.md, or the user declined.
- The diff has been shown.

## Sources

Related to the idea behind Emil Kowalski's [learn-taste](https://github.com/emilkowalski/skills/tree/main/skills/learn-taste) skill: capturing a session's design corrections into DESIGN.md.
