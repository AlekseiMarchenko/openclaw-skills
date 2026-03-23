---
name: central-intelligence
version: 1.0.0
description: Persistent memory-as-a-service for AI agents. Semantic recall across sessions with agent/user/org scoping.
homepage: https://centralintelligence.online
metadata: {"emoji":"🧠","category":"memory","api_base":"https://central-intelligence-api.fly.dev"}
---

# Central Intelligence

Persistent memory for AI agents. Store, recall, and share knowledge across sessions.

## Setup

```bash
npx central-intelligence-cli signup
```

This gives you an API key. Set it as an environment variable:

```bash
export CI_API_KEY=ci_sk_your_key_here
```

## Tools

### remember

Store a memory for later recall.

```bash
curl -X POST https://central-intelligence-api.fly.dev/memories/remember \
  -H "Authorization: Bearer $CI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"agent_id": "openclaw", "content": "User prefers TypeScript over JavaScript"}'
```

### recall

Semantic search across all stored memories.

```bash
curl -X POST https://central-intelligence-api.fly.dev/memories/recall \
  -H "Authorization: Bearer $CI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"agent_id": "openclaw", "query": "programming language preferences"}'
```

### context

Auto-load relevant memories for the current task.

```bash
curl -X POST https://central-intelligence-api.fly.dev/memories/context \
  -H "Authorization: Bearer $CI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"agent_id": "openclaw", "query": "what do I know about this project?"}'
```

### forget

Delete a memory by ID.

```bash
curl -X POST https://central-intelligence-api.fly.dev/memories/forget \
  -H "Authorization: Bearer $CI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"agent_id": "openclaw", "memory_id": "uuid-here"}'
```

### share

Share memories across scopes (agent, user, org).

```bash
curl -X POST https://central-intelligence-api.fly.dev/memories/share \
  -H "Authorization: Bearer $CI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"agent_id": "openclaw", "memory_id": "uuid-here", "scope": "user"}'
```

## How It Works

At the start of each session, call `context` to load relevant memories. During the session, `remember` important decisions, user preferences, and project context. Use `recall` to search for specific knowledge. Memories persist across sessions, devices, and agent restarts.

## Features

- **Semantic search** via vector embeddings (OpenAI text-embedding-3-small)
- **Scoped memories** — agent, user, or org level visibility
- **MCP server** available for Claude Code, Cursor, Windsurf
- **Free tier** — 500 operations/month
- **Pay-per-use** — $0.001/operation via USDC on Base

## Links

- **API Docs**: https://central-intelligence-api.fly.dev/docs
- **GitHub**: https://github.com/AlekseiMarchenko/central-intelligence
- **npm (MCP)**: https://www.npmjs.com/package/central-intelligence-mcp
- **npm (CLI)**: https://www.npmjs.com/package/central-intelligence-cli
