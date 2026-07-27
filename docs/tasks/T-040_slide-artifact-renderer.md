# T-040: Slide Artifact Renderer + Storage

**Tier:** post-mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** ui
**Dependency:** T-039
**Library/versi terkait:** tidak ada
**Referensi desain:** ui_design/presentation-media-references.html
**Blocked by:** F1 (Format presentasi web-native)

## Deskripsi
Render hasil generate slide sebagai artifact web di dalam Claw workspace. Simpan HTML artifact di database/MinIO. Bisa dibuka ulang, dilihat fullscreen.

## File yang boleh disentuh
- `apps/web/components/claw/SlideArtifact.tsx`
- `apps/web/app/api/presentation/route.ts` (CRUD)
- `apps/web/components/claw/ClawWorkspace.tsx` (integrate)

## Definisi Selesai
- [ ] Render slide HTML dalam sandboxed iframe di workspace
- [ ] Fullscreen toggle untuk presentasi
- [ ] Simpan: POST /api/presentation → simpan HTML di MinIO, metadata di DB
- [ ] List: tampilkan presentasi tersimpan di sidebar
- [ ] Buka ulang: GET /api/presentation/[id] → render
