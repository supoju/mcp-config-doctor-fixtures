# MCP Config Doctor fixtures

Small, redaction-safe MCP client configuration fixtures for documentation, testing, and bug reports.

These examples accompany [MCP Config Doctor](https://mcpconfigdoctor.online/), a browser-based checker for Codex, Gemini CLI, VS Code, and environment-variable/secret patterns. The checker runs locally in the browser; pasted configuration is not sent to the site.

## What is included

- `fixtures/codex-valid.toml` — a minimal Codex MCP server declaration using an environment-variable reference.
- `fixtures/gemini-valid.json` — a minimal Gemini CLI-style `mcpServers` object.
- `fixtures/vscode-valid.jsonc` — a minimal VS Code-style `servers` object with comments.
- `fixtures/invalid-secret-example.json` — an intentionally unsafe literal-secret example for negative tests. The value is a non-secret placeholder.

## Safety

- All names, paths, URLs, and credentials are synthetic.
- No real tokens, API keys, local usernames, or machine paths are included.
- A valid static shape does **not** prove that a command exists, a server starts, authentication succeeds, or a remote endpoint is healthy.
- Client formats evolve. Confirm current behavior against the official documentation for the client you use.

## Using the fixtures

Copy a fixture into a temporary file or paste it into a local validator. Replace only the placeholder values you understand. Never commit real secrets.

## Project relationship

This repository is maintained by the MCP Config Doctor team as an independently reusable fixture set. MCP Config Doctor is not affiliated with Anthropic, OpenAI, Google, Microsoft, Codex, Gemini, or VS Code.

## License

CC0-1.0. You may copy, modify, and redistribute these synthetic fixtures without attribution.
