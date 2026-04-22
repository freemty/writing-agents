# writing-agents

Master the art of creating Claude Code agents that actually get delegated to.

A [Claude Code](https://claude.ai/claude-code) skill that teaches you how to design, write, and ship custom agents (subagents) with correct frontmatter, minimal tool permissions, and trigger-optimized descriptions -- so Claude delegates to them automatically instead of ignoring them.

## When to Use

- Creating a new agent file in `.claude/agents/` or `~/.claude/agents/`
- Editing an existing agent's frontmatter, tool permissions, or system prompt
- Reviewing agent quality -- checking if descriptions trigger correctly, tools follow least privilege, prompts are concise
- Deciding whether to build an agent vs. a skill for a given task
- Debugging why Claude never delegates to your agent

## Usage

```
/writing-agents
```

Then describe what you want to build. The skill guides you through design decisions, writes the agent file, and runs through a verification checklist.

## What's Inside

- **Frontmatter schema** -- every field (`name`, `description`, `tools`, `model`, `memory`, `hooks`, `skills`, `mcpServers`, etc.) with rules and examples
- **Design patterns** -- read-only reviewer, haiku-powered search, DB hook validation, scoped MCP tools, domain expert with preloaded skills
- **Advisor vs. Executor** -- when to grant write permissions and when to keep agents read-only
- **Anti-patterns** -- the seven most common mistakes and how to fix them
- **Agent creation checklist** -- design, writing, verification, and deployment phases

## Install

### Via skills.sh (recommended)

```bash
npx skills add freemty/writing-agents
```

Works with Claude Code, Cursor, Codex, Windsurf, and [15+ other agents](https://skills.sh).

### Manual

```bash
git clone https://github.com/freemty/writing-agents.git ~/.claude/skills/writing-agents
```

## License

MIT
