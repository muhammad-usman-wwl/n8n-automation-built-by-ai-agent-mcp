# Task Intake Demo — an n8n automation built by an AI agent over MCP

Companion source for the **Simplified Dev Code Camp** video
*"Let Claude Code Build Your n8n Automation (n8n MCP)"*.

Nobody dragged a node to build this. An AI coding agent, connected to a
local n8n instance through the **n8n MCP server**, researched the nodes,
assembled the workflow, validated it, created it and activated it —
from one written brief.

## The workflow

`task-intake-demo.workflow.json` (import it into any n8n instance):

**Webhook** (POST `/webhook/task-intake`, body `{title, priority}`)
→ **Format Task** (Code node — builds `title [priority]`)
→ **Prepare Task Line** → **Convert Task Line to File**
→ **Append Task Line to File** (appends to `tasks.csv`)
→ **Respond to Webhook** (`{"saved": true, "line": ...}`)

Fire it:

```bash
curl -X POST http://127.0.0.1:5678/webhook/task-intake \
  -H "Content-Type: application/json" \
  -d '{"title":"Review the landing page copy","priority":"high"}'
# -> {"saved":true,"line":"Review the landing page copy [high]"}
```

## How the agent was connected (the setup from the video)

1. **n8n self-hosted** (free): `npm install n8n`, run `n8n start`,
   create the owner account, then create an **API key**
   (Settings → n8n API) with workflow scopes.
2. **File access**: n8n locks file nodes to an allow-list. To let the
   workflow write `tasks.csv`, start n8n with a single allowed folder:
   `N8N_RESTRICT_FILE_ACCESS_TO=/path/to/your/folder`
3. **The MCP server** ([n8n-mcp](https://www.npmjs.com/package/n8n-mcp))
   in the agent's MCP config — note the API key is **not** in the file;
   it is forwarded from the shell environment via `env_vars`:

   ```toml
   [mcp_servers.n8n]
   command = "node"
   args = ["/path/to/n8n-mcp/dist/mcp/stdio-wrapper.js"]
   env = { MCP_MODE = "stdio", N8N_API_URL = "http://127.0.0.1:5678", WEBHOOK_SECURITY_MODE = "moderate" }
   env_vars = ["N8N_API_KEY"]
   ```

   `WEBHOOK_SECURITY_MODE=moderate` is the server's documented
   local-development mode — strict mode blocks localhost APIs.
   In the shell: `export N8N_API_KEY=<your key>` before starting the agent.

4. **The brief** given to the agent is in the video description and in
   this repo's history: one paragraph naming the workflow, the nodes,
   the file path, the response shape — plus "validate it, create it,
   activate it."

The agent in the video is the free Codex agent on a free ChatGPT
account; the same MCP wiring works for Claude Code and other
MCP-capable agents.
