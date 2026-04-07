# Agent Skills

Agent Skills are folders of instructions, scripts, and resources that AI agents can discover and
load on demand to perform specialized tasks more accurately and reliably.

- Originally developed by [Anthropic](https://www.anthropic.com/), the format is now an
  [open standard](https://agentskills.io) adopted by a wide range of AI tools including GitHub
  Copilot, Claude Code, VS Code, OpenAI Codex, and many others.
- Skills give agents procedural knowledge and project-specific context they would otherwise
  lack — enabling repeatable workflows, domain expertise, and new capabilities without modifying
  the agent itself.
- Because skills are version-controlled alongside the codebase, they act as portable, auditable
  packages of organizational knowledge.

## Why `.agents/skills`?

Different clients resolve skills from different default paths (e.g. `.github/skills`,
`.claude/skills`). This repository stores skills under `.agents/skills` to remain **compatible
across all skills-aware agents** regardless of the client being used.

## Further reading

- [About agent skills — GitHub Copilot docs](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)
- [Agent Skills open standard](https://agentskills.io)
- [Agent Skills specification on GitHub](https://github.com/agentskills/agentskills)

Read through the individual `SKILL.md` files in each subdirectory to understand what each skill
does and how to use or extend it.
