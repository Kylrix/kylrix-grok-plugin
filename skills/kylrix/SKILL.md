---
name: kylrix
description: Use Kylrix MCP to save and search ideas, manage goals, store persistent agent memory and session checkpoints, and resolve secrets by reference without exposing raw values in prompts.
---

# Kylrix

Kylrix is a local-first workspace for persistent memory, goals, ideas, agent sessions, and a secrets vault accessible over MCP.

## When to use this skill

- The user asks to save, search, or update ideas, goals, or notes in Kylrix.
- An agent session needs durable memory or checkpoints across sessions or machines.
- A task needs a secret or credential reference; resolve it through Kylrix tools instead of asking the user to paste raw values into the prompt.

## Practices

- Prefer native Kylrix objects (ideas, goals, agent sessions, vault items) over ad-hoc local files.
- Keep secrets as references; never echo, log, or commit raw secret values.
- Use the workspace the user names; avoid writing into unrelated workspaces.
- Record meaningful progress in checkpoints so later sessions can resume.
