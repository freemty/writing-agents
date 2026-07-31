---
name: writing-agents
description: Use when designing, editing, or reviewing a reusable subagent role across one or more agent hosts.
---

# Writing Agents

Design the role before choosing a host representation.

1. Define the trigger, responsibility boundary, allowed side effects, evidence
   sources, and return contract.
2. Keep the role body about durable judgment the base model would not infer.
   Put mechanical restrictions in permissions or tool schemas.
3. Read `references/host-adapters.md` and choose only the current host's
   representation. Hosts without subagents keep a main-thread fallback.
4. Test one representative task, one ambiguous trigger, and one prohibited
   side effect before deployment.

Prefer a compact role plus rich references over a long all-purpose agent. Model,
tools, background, and memory settings belong to host metadata, not the
portable role body.
