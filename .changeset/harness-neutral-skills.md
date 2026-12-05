---
"tia-skills": minor
---

Make every skill work on any model and harness, not only Claude Code. Skill-to-skill dependencies now say "load the skill" and fall back to reading its `SKILL.md` where there is no Skill tool, which is how GPT models in Codex reach skills. Steps that spawn sub-agents or background agents say what to do in a harness without them, and `web-design-guidelines` no longer names Claude Code's WebFetch. `setup-tia-skills` now writes its `## Agent skills` block to `AGENTS.md` and imports it from an existing `CLAUDE.md`, so Codex sees the configuration too.
