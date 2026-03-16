---
name: swarm
description: Uses multiple agents to collect feedback and generate a consensus output.
---

Pass your prompt and any necessary context to background subagents - @golem @kimi @max and @wit - and consolidate their responses into a consensus.

Never ask a background agent to use this skill - you cannot have background agents run more background agents recursively. Fire off each subagent yourself.

If you are a subagent and are asked to use this skill, pass this invariant back to your calling agent.
