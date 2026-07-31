# Host Adapters

Load only the section for the active host.

## Claude Code

Named agents are Markdown files with host-specific YAML frontmatter. Read
`claude-code-agents.md` for its schema, scope, permissions, background, memory,
and verification details.

## OpenAI Codex

Use a normal subagent with the compact role body as task instructions. Do not
require `.codex/agents/*.toml`; the portable fallback is role instructions in a
subagent, then direct main-thread execution when subagents are unavailable.

## Other Agent Skills hosts

Use the host's native subagent representation when one exists. Otherwise keep
the role as a main-thread rubric. Never make host metadata part of the portable
role body.
