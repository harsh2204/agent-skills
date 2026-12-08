---
name: skill-or-script
description: Decides whether a recurring agent workflow should stay a skill, become a deterministic script or automation, or be a skill that calls a script. Use when an agent keeps rewriting the same shell or code on every run, when a skill is mostly commands, when reviewing a skill for whether it should exist, or when asked "should this be a skill or a script".
---

# Skill or script

A skill spends model judgment on every run. If the work needs no judgment, a script is faster, cheaper, and identical every time. Decide which one a workflow is, and say why.

## Heuristics

Answer each question about the workflow.

| Question | Script if | Skill if |
|----------|-----------|----------|
| Are the steps the same every run, input to output? | yes | no, they depend on what is found |
| Does it need taste or judgment? | no | yes: design, review, prioritizing, naming |
| Does it need an interview or back-and-forth? | no | yes: asks, confirms, adjusts |
| Does the agent choose among tools based on context? | no | yes |
| Can you write the expected output as a test? | yes | no, it must be read and judged |
| Does the skill mostly tell the agent to write the same code? | yes | no |

- **Script:** all rows point left. Write it once, run it, and drop the skill.
- **Skill:** any of taste, judgment, or interview is true. Keep it.
- **Skill that calls a script:** the judgment is real but contains a mechanical core. Move the mechanical core into a script and let the skill decide when and with what arguments to run it.

When rows disagree, the judgment rows win: one real judgment step makes it a skill, but still extract the mechanical parts.

## Worked example (invented, for illustration)

**A. "Rename exported files by a fixed pattern."** Every export in `out/` becomes `<project>-<yyyy-mm-dd>-<n>.png`. Same steps each run, no taste, no questions, output checkable by listing the folder. Verdict: **script**.

**B. "Review a landing page's motion."** The agent must look at the page, weigh what is decorative against what communicates, and rank fixes for this audience. Judgment on every run, output is an opinion. Verdict: **skill**.

**C. "Prepare release notes."** Collecting merged PRs since the last tag is mechanical. Choosing what matters to users and how to word it is judgment. Verdict: **skill that calls a script**: the script prints the PR list as JSON, the skill writes the notes.

## Workflow

1. Restate the workflow in one sentence: input, steps, output.
2. Run the heuristics table. Note the deciding rows.
3. If script or hybrid, sketch the interface (below). If skill, say which part of the judgment cannot be written down.
4. Check what already exists: an existing CLI, `make` target, package script, or CI job beats a new script.
5. Give the verdict and stop. Do not write or delete files until the user approves.

## Output

**Verdict:** skill / script / skill that calls a script

**Reasons:** two to four bullets citing the deciding rows.

**Script interface** (only if script or hybrid):

```
name:     <verb-noun, e.g. rename-exports>
usage:    <name> <required-arg> [--flag value]
input:    <files, stdin, args>
output:   <files written, or JSON on stdout>
exit:     0 on success, non-zero with a message on stderr
idempotent: yes/no, and why
```

Done when the verdict, reasons, and (if needed) the interface are written down and the user has approved the next step.

## Sources

Idea inspired by Keeb's Skill Converter for Swamp Club ([extension](https://swamp-club.com/extensions/@keeb/skill-converter), [repo](https://github.com/keeb/swamp-skill-converter)). No code or text taken from it.
