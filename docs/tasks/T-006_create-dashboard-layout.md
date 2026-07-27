# T-006: Create Dashboard Layout + Module Navigation

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** ui
**Dependency:** T-001
**Library/versi terkait:** shadcn/ui (tabs, sidebar)
**Referensi desain:** ui_design/artier-claw-agent-workspace.html (navigasi), ui_design/artier-chat-media-generation.html (layout umum)

## Deskripsi
Dashboard layout: top navbar (logo, [Artier Chat] [Artier Claw] [settings gear]), sidebar untuk navigasi dalam modul, main content area. Switch modul via tab/nav.

## File yang boleh disentuh
- `apps/web/app/layout.tsx`
- `apps/web/app/dashboard/layout.tsx`
- `apps/web/components/layout/*`

## Definisi Selesai
- [ ] Layout render dengan 2 modul tab (Chat / Claw)
- [ ] Settings gear icon → link ke halaman settings
- [ ] Sidebar berubah sesuai modul aktif
- [ ] Dark mode default (sesuai referensi desain)
