# Operação de Transporte ANTT

### Operação de Transporte ANTT for Claude, ChatGPT and AI agents

Look up a road freight transport operation registered with Brazil's ANTT by RNTRC and RENAVAM, confirming whether it is properly registered. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → name `Operação de Transporte ANTT`, URL `https://api.mcp.ai/p_antt_operacao_transporte`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=antt_operacao_transporte&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9hbnR0X29wZXJhY2FvX3RyYW5zcG9ydGUifQ==)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=antt_operacao_transporte&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_antt_operacao_transporte%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_antt_operacao_transporte
```

---

## 1 tool

| Tool | Description |
|---|---|
| `antt_operacao_transporte_consultar` | Consulta o registro de uma operação de transporte rodoviário de cargas na ANTT por RNTRC e RENAVAM, confirmando se a operação está devidamente registrada. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_antt_operacao_transporte` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
