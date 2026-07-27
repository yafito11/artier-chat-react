# T-007: Create Shared Settings Page

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** ui
**Dependency:** T-006
**Library/versi terkait:** shadcn/ui (form, dialog, tabs)
**Referensi desain:** ui_design/artier-claw-agent-workspace.html (settings panel), ui_design/onlyoffice-document-preview.html (integrations section)

## Deskripsi
Halaman settings yang mencakup: provider management, n8n integration config, OnlyOffice Document Server URL + JWT secret, media provider default.

## File yang boleh disentuh
- `apps/web/app/dashboard/settings/page.tsx`
- `apps/web/components/settings/*`

## Definisi Selesai
- [ ] Tab/section: Provider, Integrations, Media
- [ ] Form untuk n8n instance URL + MCP token
- [ ] Form untuk OnlyOffice Document Server URL + JWT secret
- [ ] Default media provider selector
