# T-024: Auto Image-to-URL (Upload MinIO → Signed URL → Cleanup)

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** logic
**Dependency:** T-022, T-004
**Library/versi terkait:** MinIO JS SDK
**Referensi desain:** tidak ada

## Deskripsi
Sistem auto image-to-URL: user upload gambar → simpan ke MinIO → generate signed URL (1h TTL) → kirim URL ke provider → auto-hapus file dari MinIO setelah task selesai + 1 jam grace period.

## File yang boleh disentuh
- `services/media-gen/src/upload-service.ts`
- `services/media-gen/src/types.ts`

## Definisi Selesai
- [ ] `uploadReference(buffer, fileName)` → `{ url (signed), cleanup() }`
- [ ] Signed URL TTL default 1 jam
- [ ] `cleanup()` hapus file dari MinIO
- [ ] Auto-cleanup job: hapus file yang > 2 jam
- [ ] Bucket terisolasi per user (opsional untuk MVP: satu bucket)
