---
name: skill-hygiene
description: Audits installed agent skills and MCP servers, finds overlaps, vendor auto-installs and project-specific leakage, and proposes what to keep global, move to a project, load on demand, convert to a script, or remove. Use when the agent feels overloaded or flips between similar tools, when skills were installed by a vendor script, when setting up skills for a new project or team, or when asked to audit, prune, or clean up skills and MCPs.
---

# Skill hygiene

Every installed skill and MCP server costs context and competes for the agent's attention. Audit what is loaded, then propose a smaller, cleaner set. Read-only until the user approves.

## Rules

- Inventory with read-only commands (`ls`, `find`, `cat`, `head`). Never delete, move, or edit during the audit.
- Propose changes as a table. Delete nothing without explicit approval, item by item or as a named batch.
- Prefer moving over deleting when unsure. A skill in a project folder costs nothing elsewhere.

## Workflow

### 1. Inventory

List what each agent can see, global versus project.

| Scope | Where to look |
|-------|---------------|
| Global skills | user-level skill dirs, e.g. `~/.claude/skills`, `~/.agents/skills`, and the equivalents for the other agents in use |
| Project skills | `.claude/skills`, `.agents/skills`, and any skills dir inside the repo |
| MCP servers | user-level and project-level agent config (`.mcp.json`, settings files) |
| Plugins | installed plugin lists for each agent |

For each item record: name, location, scope, whether it is a symlink, and the first line of its description. Done when every directory above has been listed, including empty or missing ones.

### 2. Detect problems

| Check | Look for | Example |
|-------|----------|---------|
| Overlap | Two skills or MCPs doing the same job, so the agent flips between them | a Chrome DevTools MCP and an agent-browser skill both giving browser control |
| Conflict | Two skills giving contradictory advice on the same topic | one says ease-out only, another prescribes ease-in-out for the same element |
| Vendor auto-installs | Packs added by a vendor's install script that the user never chose | Cloudflare skills appearing in the global dir that the user never added |
| Leakage | Project-specific advice inside a generic skill | an HTML skill with many Svelte mentions, so the agent assumes Svelte everywhere |
| Stale | Tools the model no longer needs, or skills for projects that are gone | a docs-lookup MCP kept installed out of habit |
| Misfit | Skills that are really deterministic scripts | see [skill-or-script](../skill-or-script/SKILL.md) |

Leakage check: search each generic skill for framework, product, path, and company names (`grep -ril`), then read the hits in context.

### 3. Decide per item

| Decision | When |
|----------|------|
| Keep global | Needed in nearly every project, and no overlap |
| Move to project | Useful only for one stack or repo; teammates should get it too |
| Load on demand | Rarely needed; reference it by path from the other project instead of installing it |
| Convert to script | Deterministic, no judgment; hand off to [skill-or-script](../skill-or-script/SKILL.md) |
| Remove | Overlapping, stale, leaked, or unwanted vendor install |

Default to project scope. Global is for what is truly global.

### 4. Optional structural moves

- **Scorched earth.** Remove everything global, then add skills back one at a time as projects need them. Offer it when the inventory is large or unclear; never run it without a backup list of what was removed.
- **One shared directory.** Pick one directory (e.g. `~/.agents/skills`) as the source of truth and symlink each agent's skill dir to it, so every coding agent sees the same skills. Propose the exact `ln -s` commands; do not run them until approved, and move existing contents first.
- **On-demand loading.** To use a skill from another project once, point the agent at its `SKILL.md` path in the prompt instead of installing it.

## Output

A findings table, then a short action list.

| Item | Location (global/project) | Issue | Recommendation |
|------|---------------------------|-------|----------------|

Action list: numbered, one line each, ordered safest first (moves and symlinks before deletions). End with: "Approve all, pick items, or stop?" Done when the user has answered and only approved items were changed.

## Sources

Inspired by Syntax #1058, [Can we still be proud of what we build?](https://syntax.fm/show/1058/can-we-still-be-proud-of-what-we-build), with #1051, [Mourning the Death of Code](https://syntax.fm/show/1051/mourning-the-death-of-code), as prior art.
