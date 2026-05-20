# Local DDEV setup

This fork is configured to run Memo with fully local storage:

- DDEV web container runs the local Hono API on port 3000.
- DDEV `redis` service stores memo data locally in a Docker volume.
- DDEV `srh` service exposes an Upstash-compatible REST API to the web container.
- The MCP server can point to the local API with `--api-base-url`.
- The DDEV API daemon builds TypeScript and runs `node dist/api/server.js`, so it does not depend on host-specific `tsx` binaries.

## Start

```bash
cd /Users/dmitry/Projects/My/memo
npm install
npm run build:mcp
ddev start
```

The local API is exposed through DDEV at:

```text
http://memo.ddev.site:2999/api
https://memo.ddev.site:3000/api
```

The MCP examples below use HTTP to avoid agent-specific Node CA trust issues.
HTTPS also works when the client trusts the DDEV local CA.

## Stop

```bash
cd /Users/dmitry/Projects/My/memo
ddev stop
```

To remove containers and the local Redis data volume:

```bash
cd /Users/dmitry/Projects/My/memo
ddev delete --omit-snapshot
```

## Test the API

```bash
curl -sS http://memo.ddev.site:2999/api/set \
  -H 'Content-Type: application/json' \
  -d '{"summary":"hello from local memo","ttlMins":1440}'
```

Then fetch the returned ID:

```bash
curl -sS 'http://memo.ddev.site:2999/api/get?id=PASTE_ID_HERE'
```

## Build the MCP server

```bash
cd /Users/dmitry/Projects/My/memo
npm install
npm run build:mcp
```

## Agent MCP config

Use this command in agents that support local MCP servers:

```json
{
  "mcpServers": {
    "memo": {
      "command": "node",
      "args": [
        "/Users/dmitry/Projects/My/memo/dist/index.js",
        "--api-base-url",
        "http://memo.ddev.site:2999",
        "--ttl-mins",
        "4320"
      ]
    }
  }
}
```

After that, ask the agent:

```text
memo set
```

It will return an ID. In another agent, ask:

```text
memo get <id>
```

## Sync with upstream

```bash
cd /Users/dmitry/Projects/My/memo
git fetch upstream
git rebase upstream/master
```
