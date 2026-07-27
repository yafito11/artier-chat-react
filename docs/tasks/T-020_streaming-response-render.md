# T-020: Streaming Response Render (Progressive Tokens)

**Tier:** mvp
**Status:** belum-mulai
**Modul:** chat
**Kategori:** ui
**Dependency:** T-017, T-015
**Library/versi terkait:** EventSource API (native)
**Referensi desain:** ui_design/artier-chat-media-generation.html (streaming indicator)

## Deskripsi
Koneksi SSE dari frontend ke endpoint streaming. Render response secara progresif token-by-token ke message bubble. Support cancel mid-stream.

## File yang boleh disentuh
- `apps/web/hooks/useChatStream.ts`
- `apps/web/components/chat/MessageList.tsx` (integrate)

## Definisi Selesai
- [ ] `useChatStream(conversationId)` hook: connect SSE, parse events, render tokens
- [ ] Token render progressive (append ke teks yang ada, jangan replace)
- [ ] Cancel button selama streaming
- [ ] Auto-scroll selama streaming
- [ ] Jika koneksi putus: auto-reconnect dengan last event ID
