# T-038: Automation Template UI (Preview Nodes, Approve, List)

**Tier:** mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** ui
**Dependency:** T-037, T-033
**Library/versi terkait:** shadcn/ui (card, dialog, badge)
**Referensi desain:** ui_design/automation-template-workflow.html
**Catatan:** BYO-n8n — preview + approve workflow

## Deskripsi
UI untuk fitur automation template: preview node & alur sebelum approve, konfirmasi dialog, list template tersimpan, trigger manual template, status execution.

## File yang boleh disentuh
- `apps/web/components/claw/AutomationPreview.tsx`
- `apps/web/components/claw/AutomationTemplateList.tsx`
- `apps/web/components/claw/AutomationTriggerDialog.tsx`

## Definisi Selesai
- [ ] Preview card: visual ringkasan node (trigger → action → action → output)
- [ ] Approve/Reject dialog dengan detail
- [ ] Template list page: search, filter by trigger_type, delete
- [ ] Trigger button: "Jalankan template ini" → panggil execute via Claw
- [ ] Status badge: active/inactive, last executed
