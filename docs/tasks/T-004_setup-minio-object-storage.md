# T-004: Setup MinIO Client + Object Storage Service

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** infra
**Dependency:** T-001
**Library/versi terkait:** MinIO JS SDK
**Referensi desain:** tidak ada

## Deskripsi
Setup MinIO client di `packages/shared/src/storage.ts`: upload, download, generate signed URL, delete. Dipakai untuk dokumen OnlyOffice, file media, uploaded references.

## File yang boleh disentuh
- `packages/shared/src/storage.ts`
- `.env` (contoh config)

## Definisi Selesai
- [ ] Client bisa connect ke MinIO (localhost / env config)
- [ ] Fungsi: `upload(bucket, key, buffer)`, `getSignedUrl(bucket, key, ttl)`, `delete(bucket, key)`
- [ ] Auto bucket creation on first use
- [ ] TTL default signed URL: 1 jam
