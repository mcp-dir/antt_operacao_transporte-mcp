# Instalação rápida

Operação de Transporte ANTT é um servidor MCP remoto hospedado em `https://api.mcp.ai/p_antt_operacao_transporte`. Você não baixa nem roda nada localmente — só aponta seu cliente pra essa URL.

A auth acontece em runtime: clientes com **OAuth 2.1** (Claude Desktop, Cursor, VS Code recentes) abrem o browser na 1ª chamada (magic-link). Clientes sem OAuth recebem a tool `authenticate` — abra `https://app.mcp.ai/agent-auth`, faça login, copie o JWT e cole no chat.

---

## Claude (Web e Desktop)

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → `Operação de Transporte ANTT` / `https://api.mcp.ai/p_antt_operacao_transporte`.

Config file (legado): `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) ou `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{ "mcpServers": { "antt_operacao_transporte": { "type": "http", "url": "https://api.mcp.ai/p_antt_operacao_transporte" } } }
```

## Cursor

[➕ Instalar no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=antt_operacao_transporte&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9hbnR0X29wZXJhY2FvX3RyYW5zcG9ydGUifQ==)

`.cursor/mcp.json`:
```json
{ "mcpServers": { "antt_operacao_transporte": { "url": "https://api.mcp.ai/p_antt_operacao_transporte" } } }
```

## VS Code (Copilot Chat)

[➕ Instalar no VS Code](vscode:mcp/install?name=antt_operacao_transporte&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_antt_operacao_transporte%22%7D)

`.vscode/mcp.json`:
```json
{ "servers": { "antt_operacao_transporte": { "type": "http", "url": "https://api.mcp.ai/p_antt_operacao_transporte" } } }
```

## Outros clientes MCP

Qualquer cliente com **MCP over HTTP**. URL fixa:

```
https://api.mcp.ai/p_antt_operacao_transporte
```

Dúvidas? [antt_operacao_transporte@mcp.ai](mailto:antt_operacao_transporte@mcp.ai)
