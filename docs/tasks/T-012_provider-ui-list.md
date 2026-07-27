# T-012: Provider Management UI (List, Add, Edit, Delete)

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** ui
**Dependency:** T-008, T-006
**Library/versi terkait:** shadcn/ui (form, dialog, table, select)
**Referensi desain:** ui_design/artier-claw-agent-workspace.html (settings panel)

## Deskripsi
Halaman/kartu di settings untuk CRUD provider profile: list provider, add baru (base URL, API key, model list, type, compatibility), edit, delete.

## File yang boleh disentuh
- `apps/web/app/dashboard/settings/page.tsx`
- `apps/web/components/provider/*`

## Definisi Selesai
- [ ] List provider dengan type badge (chat/agent/image-gen/video-gen)
- [ ] Add dialog: form dengan validasi
- [ ] Edit dialog: pre-filled
- [ ] Delete dengan konfirmasi
- [ ] API key field masked (show/hide toggle)
