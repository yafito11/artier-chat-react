# T-034: Agent Run History + Session Persistence

**Tier:** mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** logic
**Dependency:** T-031, T-014
**Library/versi terkait:** Prisma@7.x
**Referensi desain:** ui_design/artier-claw-agent-workspace.html (history panel sidebar)

## Deskripsi
Simpan tiap agent run ke database (conversation style seperti chat). Riwayat tercantum di sidebar Claw. Bisa buka ulang run lama, lihat detail tiap step.

## File yang boleh disentuh
- `packages/shared/prisma/schema.prisma` (tambah atau reuse Conversation + AgentRunMessage)
- `apps/web/api/claw/history/route.ts`
- `apps/web/api/claw/history/[id]/route.ts`

## Definisi Selesai
- [ ] AgentRun model: id, prompt, persona, skillIds, status, startedAt, completedAt
- [ ] AgentRunMessage model: runId, type (thinking/tool_call/tool_result/text), content, timestamp
- [ ] List history: GET /api/claw/history (paginated)
- [ ] Detail run: GET /api/claw/history/[id] → full step timeline
- [ ] Delete run
