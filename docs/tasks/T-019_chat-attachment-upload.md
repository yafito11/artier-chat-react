# T-019: Chat Attachment Upload (Image/File)

**Tier:** mvp
**Status:** belum-mulai
**Modul:** chat
**Kategori:** ui
**Dependency:** T-017, T-004
**Library/versi terkait:** MinIO client (shared)
**Referensi desain:** ui_design/artier-chat-media-generation.html (attachment UI di composer)

## Deskripsi
Tambah attachment button di composer: upload image/file → upload ke MinIO → generate signed URL → kirim URL sebagai attachment di message (untuk image analysis provider atau media generation).

## File yang boleh disentuh
- `apps/web/components/chat/Composer.tsx`
- `apps/web/app/api/upload/route.ts` (upload endpoint)

## Definisi Selesai
- [ ] Upload button di composer (image, file)
- [ ] Preview thumbnail sebelum send
- [ ] Upload API: simpan ke MinIO + return signed URL
- [ ] Attachment ditampilkan di message bubble
- [ ] Remove attachment button
