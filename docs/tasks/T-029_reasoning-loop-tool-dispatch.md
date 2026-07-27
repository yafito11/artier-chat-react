# T-029: Reasoning Loop + Tool Dispatch Engine

**Tier:** mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** logic
**Dependency:** T-028, T-011
**Library/versi terkait:** Anthropic-compatible adapter (tool use format)
**Referensi desain:** tidak ada

## Deskripsi
Core reasoning loop Artier Claw: terima prompt → call model (Anthropic-compatible untuk tool support) → parse tool calls → execute → feed result back to model → loop sampai selesai. Tool dispatch: registry internal tools (search, kalkulasi) + eksternal (n8n MCP, media gen, computer use).

## File yang boleh disentuh
- `services/claw-runtime/src/reasoning-loop.ts`
- `services/claw-runtime/src/tool-dispatch.ts`
- `services/claw-runtime/src/tool-registry.ts`
- `services/claw-runtime/src/types.ts`

## Definisi Selesai
- [ ] Loop: `while (model wants tool calls) { execute → feed result }`
- [ ] Tool registry: register tool(name, handler, schema)
- [ ] Internal tools: `search_files`, `calculate`, `current_time`
- [ ] Tool call format compatible dengan Anthropic Messages API (tool_use)
- [ ] Token usage tracking per loop iteration
- [ ] Max iterations guard (default 25, configurable)
