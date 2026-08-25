# Soran agent skills

Skills that teach AI agents to work with [Soran](https://soran.domains) — the
Soroban Registry for Assigned Names on Stellar.

```bash
npx skills add SoranDomains/agent-skills -s soran
```

| Skill | Covers |
| --- | --- |
| [`soran`](skills/soran/) | Resolution, identity, agent wallets, holding and managing names, running a namespace — via MCP (remote `mcp.soran.domains` or local `npx @sorandomains/mcp`), the SDK trilogy, and the HTTP API |

Remote MCP for hosted agents (no install, read tools): `https://mcp.soran.domains/mcp`
