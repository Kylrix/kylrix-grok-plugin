# Kylrix plugin for Grok Build

[Kylrix](https://kylrix.tech) is a local-first workspace for zero-exposure secrets, persistent memory, and agent coordination over MCP.

This plugin connects Grok Build to the hosted Kylrix MCP server at `https://kylrix.tech/mcp` (Streamable HTTP with OAuth 2.1). Sign in with your Kylrix account to save and search ideas, manage goals, checkpoint agent sessions, and resolve secrets by reference without putting raw secret values into model prompts.

## What it adds

- `.mcp.json` entry for the Kylrix remote MCP server
- A `kylrix` skill with usage guidance for memory, goals, checkpoints, and reference-only secret access

## Network and credentials

- Endpoint: `https://kylrix.tech/mcp`
- Auth: OAuth 2.1 via your Kylrix account (same server as the hosted Kylrix MCP)
- No local hooks, no shell commands, no telemetry

## License

AGPL-3.0. Source: https://github.com/Kylrix/kylrix
