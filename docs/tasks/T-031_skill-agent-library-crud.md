# T-031: Skill & Agent Library Schema + CRUD API

**Tier:** mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** logic
**Dependency:** T-002
**Library/versi terkait:** Prisma@7.x
**Referensi desain:** ui_design/artier-claw-agent-workspace.html (skill panel)

## Deskripsi
Model Skill, Agent, MemoryEntry di Prisma. API CRUD untuk skill library: list, search, create, update, delete, enable/disable. Juga: tipe `automation_template` sebagai skill khusus dengan field n8n_workflow_id.

## File yang boleh disentuh
- `packages/shared/prisma/schema.prisma` (tambah Skill, Agent, MemoryEntry)
- `apps/web/app/api/skill/route.ts`
- `apps/web/app/api/skill/[id]/route.ts`
- `apps/web/app/api/agent/route.ts`

## Definisi Selesai
- [ ] Skill model: id, name, type (skill/persona/automation_template), description, instructionMd, toolConventionMd, profileMd, enabled, createdAt
- [ ] Agent model: id, name, personaId, skillIds[], config JSON
- [ ] MemoryEntry model: id, type (fact/preference/procedure), content, tags[]
- [ ] CRUD Skill: list (filter by type), search by name/description, create, update, toggle enable, delete
- [ ] Automation template: tambah field n8n_workflow_id, trigger_type, parameters_schema
