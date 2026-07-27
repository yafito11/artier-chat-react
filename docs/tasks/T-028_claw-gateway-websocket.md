# T-028: Claw Gateway — WebSocket Session Manager

**Tier:** mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** logic
**Dependency:** T-003, T-005
**Library/versi terkait:** uWebSockets.js@20.x atau ws
**Referensi desain:** ui_design/artier-claw-agent-workspace.html

## Deskripsi
Gateway WebSocket untuk Artier Claw: session lifecycle (connect → auth → session → disconnect), routing message ke session handler, heartbeat untuk keep-alive. Multiplex satu port untuk WebSocket + HTTP.

## File yang boleh disentuh
- `services/claw-runtime/src/gateway.ts`
- `services/claw-runtime/src/session-manager.ts`
- `services/claw-runtime/src/types.ts`

## Definisi Selesai
- [ ] WebSocket server listen di port configurable
- [ ] Session: connect → auth (providerId) → ready → disconnect → cleanup
- [ ] Heartbeat: ping/pong tiap 30s, timeout disconnect 60s
- [ ] Message routing: `{ type, payload }` → dispatch ke handler sesuai type
- [ ] HTTP endpoint untuk health check
