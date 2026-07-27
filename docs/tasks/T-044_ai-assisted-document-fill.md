# T-044: AI-Assisted Document Fill (API-Based Content Generation)

**Tier:** post-mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** logic
**Dependency:** T-042, T-030
**Library/versi terkait:** OnlyOffice API (file format conversion), Office JS API
**Referensi desain:** ui_design/onlyoffice-document-preview.html

## Deskripsi
Artier Claw generate konten dokumen via API (bukan klik UI): terima template dokumen atau deskripsi → generate konten → simpan file docx/xlsx/pptx ke object storage → user buka di OnlyOffice editor. Jalur utama AI-assisted editing.

## File yang boleh disentuh
- `services/claw-runtime/src/onlyoffice/document-generator.ts`
- `services/claw-runtime/src/onlyoffice/file-service.ts`

## Definisi Selesai
- [ ] `generateDocument(template, content)` → buat docx di MinIO
- [ ] `generateSpreadsheet(data, sheetNames)` → buat xlsx
- [ ] Simpan ke MinIO, return signed URL
- [ ] Integrasi: setelah generate, langsung redirect ke embed editor dengan URL hasil
