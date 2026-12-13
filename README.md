# ScopeSync — Client Proposal, Milestone Sign-Off & Onboarding Portal

Built by **Velaga Ram Praveen Kumar** for the Volopay Product & Tech Assignment.

## Overview
ScopeSync is a B2B client scope, milestone pricing, and onboarding portal powered by **Claude via MCP (Model Context Protocol)** — with **zero AI inside the app**.

1. **Claude does the thinking**: Paste raw discovery call notes into Claude. Claude structures deliverables, prices milestones, writes onboarding tasks, and sends them to ScopeSync over MCP.
2. **Consultant edits in ScopeSync**: Adjust milestone amounts, target dates, deliverables, and checklist items in `/app`.
3. **Live Client Portal (`/p/:slug`)**: Share a live internet link where clients check off onboarding tasks, ask milestone questions, and digitally approve & lock the scope.

## Evaluator Credentials
- **Email**: `demo@scopesync.app`
- **Password**: `volopay2026`

## MCP Endpoints
- **Streamable HTTP (Claude.ai Custom Connector / `mcp-remote`)**: `POST /mcp`
- **Legacy SSE**: `GET /sse` + `POST /messages`

### Claude Desktop Config (`claude_desktop_config.json`)
```json
{
  "mcpServers": {
    "scopesync": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://YOUR_LIVE_URL/mcp"]
    }
  }
}
```

## Run Locally & Test
```bash
npm install
npm test
npm start
```
Then open `http://localhost:3000`.
