# T-045: Document List + Storage Integration (MinIO → Signed URL)

**Tier:** post-mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** logic
**Dependency:** T-042, T-004
**Library/versi terkait:** MinIO JS SDK
**Referensi desain:** ui_design/onlyoffice-document-preview.html

## Deskripsi
Document management: list dokumen (get metadata dari DB + signed URL dari MinIO), upload dokumen baru (drag & drop atau dari hasil generate AI), save document (callback dari OnlyOffice), delete.

## File yang boleh disentuh
- `apps/web/app/api/document/route.ts`
- `apps/web/app/api/document/[id]/route.ts`
- `apps/web/app/api/document/[id]/url/route.ts` (refresh signed URL)
- `packages/shared/prisma/schema.prisma` (tambah model Document)

## Definisi Selesai
- [ ] Document model: id, name, fileType, size, bucket, objectKey, createdAt, updatedAt
- [ ] List: GET /api/document → metadata list + signed URLs
- [ ] Upload: POST /api/document → simpan file ke MinIO, metadata ke DB, return signed URL
- [ ] Delete: DELETE /api/document/[id] → hapus dari MinIO + DB
- [ ] Refresh signed URL: GET /api/document/[id]/url → new signed URL (TTL 1h)
