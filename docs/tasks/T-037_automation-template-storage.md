# T-037: Automation Template Storage as Skill Type

**Tier:** mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** logic
**Dependency:** T-036, T-031
**Library/versi terkait:** Prisma@7.x
**Referensi desain:** tidak ada
**Catatan:** BYO-n8n — referensi workflow disimpan di skill library

## Deskripsi
Setelah workflow dibuat di n8n, simpan referensi sebagai entitas Automation Template di skill library: `type: automation_template`, `n8n_workflow_id`, `trigger_type`, `parameters_schema`. Bisa dipanggil ulang dari chat/agent run berikutnya.

## File yang boleh disentuh
- `services/claw-runtime/src/automation/automation-template-store.ts`
- `packages/shared/prisma/schema.prisma` (pastikan field automation template ada)

## Definisi Selesai
- [ ] Save: setelah approve, simpan template dengan n8n_workflow_id
- [ ] List: filter skill by type=automation_template
- [ ] Execute: panggil execute_workflow via MCP dengan parameter dari user
- [ ] Delete: delete workflow di n8n + hapus template dari library
