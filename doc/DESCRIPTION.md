OpenCode is an open-source AI coding agent with a terminal interface and a
web UI. This package installs the release declared in its manifest (v2.4.2)
and lets you choose between access through the YunoHost web proxy, an encrypted
OpenTunnel address, or a VPN-only/private address.

It can use local Ollama models and, optionally, one external provider (OpenAI,
Anthropic or Mistral) configured with an API key from the YunoHost config panel.

The agent runs as a dedicated non root linux user. It can execute shell commands and
edit files, so only grant access to people you trust.
