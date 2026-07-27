# T-021: Conversation Export (JSON/Markdown)

**Tier:** post-mvp
**Status:** belum-mulai
**Modul:** chat
**Kategori:** logic
**Dependency:** T-014
**Library/versi terkait:** tidak ada
**Referensi desain:** tidak ada

## Deskripsi
Endpoint `GET /api/conversation/:id/export?format=json|markdown`. Export full percakapan ke format JSON (raw data) atau Markdown (readable format).

## File yang boleh disentuh
- `apps/web/app/api/conversation/[id]/export/route.ts`
- `packages/shared/src/chat/export-service.ts`

## Definisi Selesai
- [ ] JSON export: `{ title, messages: [{ role, content, createdAt }] }`
- [ ] Markdown export: `# title\n\n**User:** ...\n\n**AI:** ...`
- [ ] Download as file (Content-Disposition)
