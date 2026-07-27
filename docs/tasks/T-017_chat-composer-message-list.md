# T-017: Chat Composer + Message List

**Tier:** mvp
**Status:** belum-mulai
**Modul:** chat
**Kategori:** ui
**Dependency:** T-015, T-006
**Library/versi terkait:** shadcn/ui (textarea, button)
**Referensi desain:** ui_design/artier-chat-media-generation.html (composer, chat bubble)

## Deskripsi
Chat interface: message list (bubbles: user vs AI), composer (textarea + send button + attachment button), scroll-to-bottom otomatis, typing indicator.

## File yang boleh disentuh
- `apps/web/app/dashboard/chat/[id]/page.tsx`
- `apps/web/components/chat/MessageList.tsx`
- `apps/web/components/chat/Composer.tsx`

## Definisi Selesai
- [ ] Load messages dari API untuk conversation ID
- [ ] Render message bubbles (user right, AI left)
- [ ] Composer: textarea (shift+enter newline, enter send), send button
- [ ] Loading/typing indicator saat menunggu response
- [ ] Scroll to bottom on new message
