# T-014: Chat Conversation Schema + CRUD API

**Tier:** mvp
**Status:** belum-mulai
**Modul:** chat
**Kategori:** logic
**Dependency:** T-002
**Library/versi terkait:** Prisma@7.x
**Referensi desain:** tidak ada

## Deskripsi
Tambah model `Conversation` dan `Message` di Prisma. API CRUD untuk conversations + messages. Support: create conversation, list all, delete, rename. Messages: append, get by conversation.

## File yang boleh disentuh
- `packages/shared/prisma/schema.prisma` (tambah Conversation, Message)
- `apps/web/app/api/conversation/route.ts`
- `apps/web/app/api/conversation/[id]/route.ts`
- `apps/web/app/api/conversation/[id]/message/route.ts`

## Definisi Selesai
- [ ] Prisma model Conversation: id, title, userId, createdAt, updatedAt
- [ ] Prisma model Message: id, conversationId, role (user/assistant), content, createdAt
- [ ] `POST /api/conversation` — create
- [ ] `GET /api/conversation` — list (sorted by updatedAt desc)
- [ ] `DELETE /api/conversation/[id]` — soft delete cascade
- [ ] `GET /api/conversation/[id]/message` — get messages
- [ ] `POST /api/conversation/[id]/message` — append message
