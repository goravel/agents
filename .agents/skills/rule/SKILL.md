---
name: Project Rule
description: >
  Rules for changing this repository. Use this skill when adding or editing skills,
  agents, documentation, or any other file in the project.
---

# Project Rule

These rules govern every change in this repository.

## Skills and agents

- Skills stay independent of agents. A skill never names or requires an agent.
- Agents load skills. A skill file does not list the agents that use it.

## Agent direction

- Upstream agents contain downstream agents. A primary agent can reference its subagents.
- Downstream agents never reference upstream agents. A subagent does not name the primary that spawned it.

## Editing files

- Read the whole file before adding content. The new content can fit better in another section.
- Refactor the file when the structure improves. Do not append new content by default.
