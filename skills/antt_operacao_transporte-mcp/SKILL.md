---
name: antt_operacao_transporte-mcp
description: Skill da REST API do Operação de Transporte ANTT na MCP.AI: 1 endpoint em /api/antt_operacao_transporte. Consulta o registro de uma operação de transporte rodoviário de cargas na ANTT por RNTRC e RENAVAM, confirmando se a operação está devidamente registrada. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Operação de Transporte ANTT — REST API skill

Você tem acesso à **Operação de Transporte ANTT** REST API na MCP.AI.

> Consulta o registro de uma operação de transporte rodoviário de cargas na ANTT por RNTRC e RENAVAM, confirmando se a operação está devidamente registrada. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/antt_operacao_transporte
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/antt_operacao_transporte/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"RNTRC":"...","RENAVAM":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/antt_operacao_transporte/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `antt_operacao_transporte_consultar`

Consulta o registro de uma operação de transporte rodoviário de cargas na ANTT por RNTRC e RENAVAM, confirmando se a operação está devidamente registrada. _(POST /api/antt_operacao_transporte/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `RNTRC` | string | Sim | Parâmetro de consulta "RNTRC". |
| `RENAVAM` | string | Sim | Parâmetro de consulta "RENAVAM". |
| `completo` | boolean | Não | Opcional. Por padrão (false) listas longas vêm resumidas aos primeiros itens, com a contagem total preservada. Use true para a resposta COMPLETA na mesma consulta. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_antt_operacao_transporte` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
