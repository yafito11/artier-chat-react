# T-043: OnlyOffice Embed UI (DocsAPI.DocEditor)

**Tier:** post-mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** ui
**Dependency:** T-042, T-006
**Library/versi terkait:** OnlyOffice DocsAPI (api.js dari Document Server)
**Referensi desain:** ui_design/onlyoffice-document-preview.html

## Deskripsi
Embed OnlyOffice Document Editor di halaman Artier: muat `api.js` dari Document Server, init `DocsAPI.DocEditor()` dengan JWT-signed config. Support mode edit/view.

## File yang boleh disentuh
- `apps/web/components/onlyoffice/OnlyOfficeEditor.tsx`
- `apps/web/components/onlyoffice/OnlyOfficeLoader.tsx`
- `apps/web/app/dashboard/documents/[id]/page.tsx`

## Definisi Selesai
- [ ] Loader: inject `<script src="https://doc-server/api.js">`
- [ ] Editor: `new DocsAPI.DocEditor("placeholder", config)` render
- [ ] Mode: edit (default) | view
- [ ] Handle: onDocumentReady, onDocumentSave callback
- [ ] Loading state + error state (server down, token invalid)
