# agent-skills

Agent Skills for [harsh2204/agent-skills](https://github.com/harsh2204/agent-skills).

## Skills

| Skill | Description | Install |
|-------|-------------|---------|
| **Picasso** | The Distinctive UI Agent. Creates creative, distinctive frontends that surprise and delight, avoiding AI slop aesthetics. Unique typography, bold color themes, atmospheric backgrounds, high-impact animations. | `npx skills add https://github.com/harsh2204/agent-skills/tree/main/picasso` |
| **Archimedes** | The Full-Stack Architect. Scaffolds production-ready Next.js projects with Bun, shadcn/ui, better-auth, Drizzle ORM, and SQLite. From zero to authenticated app in one pass. | `npx skills add https://github.com/harsh2204/agent-skills/tree/main/archimedes` |
| **Instrument UI** | The Hardware-Grade UI Agent. Builds premium instrument interfaces — VST plugin panels, DJ decks, mixers, studio and set pages, pro-audio cockpits. Machined dark surfaces, LED glows, engineering typography, lit-stage composition. | `npx skills add https://github.com/harsh2204/agent-skills/tree/main/instrument-ui` |
| **Procedural Lettering** | The Illuminated Type Engine. Generates seeded, animated ornamental drop caps and headlines in dependency-free SVG — vines that grow around the letter, porcelain, woodcut, contour lines, knotwork, mosaic, halftone, stained glass and more, with 21 ready recipes. Inspired by [Azlen](https://x.com/azlenelza)'s procedural lettering. | `npx skills add https://github.com/harsh2204/agent-skills/tree/main/procedural-lettering` |
| **Skill Hygiene** | The Skill Auditor. Audits installed skills and MCP servers, finds overlaps, vendor auto-installs and project-specific leakage, then proposes what to keep global, move to a project, load on demand, convert to a script or remove. Never deletes without approval. | `npx skills add https://github.com/harsh2204/agent-skills/tree/main/skill-hygiene` |
| **Skill or Script** | The Automation Judge. Decides whether a recurring agent workflow should stay a skill, become a deterministic script, or be a skill that calls a script. | `npx skills add https://github.com/harsh2204/agent-skills/tree/main/skill-or-script` |
| **Design Memory** | The Taste Recorder. Turns the design corrections a user made in a UI session, including hand edits, into durable rules with reasons in the project's DESIGN.md. | `npx skills add https://github.com/harsh2204/agent-skills/tree/main/design-memory` |

## Companion skills (install upstream, per project)

- **Emil Kowalski's skills**: [emilkowalski/skills](https://github.com/emilkowalski/skills). Install with `npx skills@latest add emilkowalski/skills`.
- **Matt Pocock's `grill-with-docs`** (optional): [grill-with-docs](https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs). A user-invoked interview that sharpens a plan or design while writing a glossary and ADRs.

### Picasso vs Emil

Picasso is about authored identity (typography, palette, texture, anti-slop, finished craft) plus a motion *budget*: loud once, quiet often.

Emil's pack goes deep on animation and UI craft: curves, durations, reviewing and improving animations, gestures, performance.

They complement each other. This repo does not vendor Emil's skills.

## Use skills per project, not globally

Install skills into the project so teammates share the same set. Keep global only what is truly global. Overlapping tools confuse agents, so prune periodically. The [skill-hygiene](skill-hygiene/SKILL.md) skill runs that audit.

## License

MIT License. See [LICENSE](LICENSE).
