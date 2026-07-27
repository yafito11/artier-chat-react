# T-016: Chat Sidebar (Conversation List, Search, Delete)

**Tier:** mvp
**Status:** belum-mulai
**Modul:** chat
**Kategori:** ui
**Dependency:** T-014, T-006
**Library/versi terkait:** shadcn/ui (scroll-area, input)
**Referensi desain:** ui_design/artier-chat-media-generation.html (sidebar)

## Deskripsi
Sidebar di modul Chat: daftar percakapan (title, last message preview, timestamp), search filter, delete button per item, "New Chat" button.

## File yang boleh disentuh
- `apps/web/app/dashboard/chat/layout.tsx`
- `apps/web/components/chat/ChatSidebar.tsx`

## Definisi Selesai
- [ ] List conversations dari API
- [ ] Search filter (client-side filter by title)
- [ ] Delete dengan konfirmasi
- [ ] New Chat → create conversation → redirect ke empty chat
- [ ] Active conversation highlighted
