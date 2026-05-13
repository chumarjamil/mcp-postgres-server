# mcp-postgres-server

A [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server that lets AI assistants (Claude, Cursor, etc.) query and inspect a PostgreSQL database directly.

## Tools exposed

| Tool | Description |
|---|---|
| `query` | Run a read-only `SELECT` query |
| `list_tables` | List all tables with column info |
| `describe_table` | Show columns, types, and constraints for a table |

Only `SELECT` queries are permitted — write operations are blocked.

## Setup

```bash
npm install
cp .env.example .env
# Set DATABASE_URL in .env
npm run build
```

## Add to Claude Desktop

Edit `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "postgres": {
      "command": "node",
      "args": ["/path/to/mcp-postgres-server/dist/index.js"],
      "env": {
        "DATABASE_URL": "postgresql://user:password@localhost:5432/mydb"
      }
    }
  }
}
```

Restart Claude Desktop. You'll see the postgres tools available in Claude.

## Add to Cursor / VS Code

Add to your MCP settings with the same `command` and `env` config above.

## Example prompts

Once connected, you can ask Claude:

- *"What tables are in my database?"*
- *"Show me the last 10 users who signed up"*
- *"Describe the orders table"*
- *"How many active subscriptions do I have?"*

## Security

- Only `SELECT` statements are allowed — no `INSERT`, `UPDATE`, `DELETE`, or DDL
- Use a read-only Postgres role for the `DATABASE_URL` for additional safety
- Never expose this server publicly — it's meant for local/trusted environments

---

Built by [Umar Jamil](https://umarjamil.com)
