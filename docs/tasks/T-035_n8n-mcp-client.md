# T-035: n8n MCP Client (Connect, Auth, Tool Discovery)

**Tier:** mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** integration
**Dependency:** T-005
**Library/versi terkait:** n8n v2.20.0+ (instance MCP server), MCP client SDK atau HTTP fetch
**Referensi desain:** ui_design/automation-template-workflow.html
**Catatan:** BYO-n8n — konek ke instance n8n user sendiri

## Deskripsi
MCP client untuk konek ke instance n8n user: koneksi ke endpoint `/mcp-server/http` dengan Bearer token, discover tools yang tersedia, panggil tools (search_workflows, create_workflow, execute_workflow, dll).

## File yang boleh disentuh
- `services/claw-runtime/src/mcp/n8n-client.ts`
- `services/claw-runtime/src/mcp/n8n-tools.ts`
- `packages/shared/src/integrations/n8n-config.ts`

## Definisi Selesai
- [ ] Connect: `connect(instanceUrl, token)` → `{ availableTools }`
- [ ] Tool call: `callTool(toolName, args)` → `{ result }`
- [ ] Tool categories: workflow management, credential, builder, data tables
- [ ] Auth error handling: invalid token, expired, revoke
- [ ] Config storage: instance URL + MCP token tersimpan di database (encrypted)
