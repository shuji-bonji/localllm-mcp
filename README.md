# @shuji-bonji/localllm-mcp

An MCP server that exposes a local LLM (neko8 LiteLLM / Ollama, OpenAI-compatible) to Claude as **structured tools**. Claude acts as the orchestrator and delegates completions to the local LLM via `chat` / `list_models`.

> 日本語版: [README.ja.md](./README.ja.md)
> Design notes: [localllm-construction-practice / agent-bridge/mcp-wrapper.md](https://github.com/shuji-bonji/localllm-construction-practice/blob/main/agent-bridge/mcp-wrapper.md)

## Tools

| Tool | Purpose | Underlying call |
| --- | --- | --- |
| `list_models` | List available model aliases | `GET :4000/v1/models` |
| `chat` | Get a completion (`prompt` or `messages`; optional `system` / `temperature`) | `POST :4000/v1/chat/completions` |
| `delegate_task` | Delegate a goal to an A2A agent (`goal`; optional `skill`) | `GET :41241/.well-known/agent-card.json` → `POST` to the card's `url` |

`model` defaults to `gemma-smart`. Aliases follow the LiteLLM configuration.

## Setup

```sh
npm install
npm run build
```

## Environment

| Variable | Default | Description |
| --- | --- | --- |
| `LOCALLLM_BASE` | `http://neko8.local:4000` | OpenAI-compatible base URL (do not append `/v1`) |
| `LOCALLLM_API_KEY` | (empty) | Only if LiteLLM has a master key |
| `LOCALLLM_TIMEOUT_MS` | `120000` | Request timeout |
| `LOCALLLM_A2A_URL` | `http://neko8.local:41241` | Base URL of the A2A agent that `delegate_task` delegates to |
| `LOCALLLM_A2A_TIMEOUT_MS` | `300000` | `delegate_task` timeout |

Endpoint URLs can only be set through environment variables, not through tool arguments. Accepting them as arguments would let the `goal` text be sent to any URL the caller chooses, with that endpoint's response returned as the tool result.

`delegate_task` only sends to the Agent Card's `url` when it has the same origin (scheme, host, port) as `LOCALLLM_A2A_URL`; otherwise it fails. Make the agent's card `url` use the same host name and port as `LOCALLLM_A2A_URL` (e.g. `http://neko8.local:41241/...` for `LOCALLLM_A2A_URL=http://neko8.local:41241`). Redirects (3xx) are not followed.

## Register with Claude

Add to `.mcp.json` (Claude Code) or `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "localllm": {
      "command": "node",
      "args": ["/absolute/path/to/localllm-mcp/build/index.js"],
      "env": { "LOCALLLM_BASE": "http://neko8.local:4000" }
    }
  }
}
```

## Development

```sh
npm run dev          # tsx watch
DEBUG=1 npm start    # debug logs (stderr)
npm run check        # biome (lint + format)
npm test             # vitest
```

## License

MIT
