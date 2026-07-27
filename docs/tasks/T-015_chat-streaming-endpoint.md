# T-015: Chat Streaming Endpoint (SSE) via Provider Adapter

**Tier:** mvp
**Status:** belum-mulai
**Modul:** chat
**Kategori:** logic
**Dependency:** T-014, T-010, T-011
**Library/versi terkait:** Next.js API routes (Response stream)
**Referensi desain:** tidak ada

## Deskripsi
Endpoint `POST /api/chat/stream` — terima `{ conversationId, message }`, cari active provider untuk chat, panggil adapter (OpenAI/Anthropic), stream response via SSE, simpan tiap chunk ke database.

## File yang boleh disentuh
- `apps/web/app/api/chat/stream/route.ts`
- `packages/shared/src/chat/stream-service.ts`

## Definisi Selesai
- [ ] SSE response dengan `Content-Type: text/event-stream`
- [ ] Tiap token/chunk dikirim sebagai `data: {...}\n\n`
- [ ] Final event kirim `[DONE]` + message ID
- [ ] Error handling: provider down → error event
- [ ] Save user message + assistant message ke database
