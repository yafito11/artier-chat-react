# T-030: Dynamic Role Assignment (Persona Matching)

**Tier:** post-mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** logic
**Dependency:** T-029, T-031
**Library/versi terkait:** tidak ada
**Referensi desain:** ui_design/artier-claw-agent-workspace.html

## Deskripsi
Saat user submit prompt ke Claw, tentukan persona yang cocok: analisis prompt → match dengan persona/skill di library → assign persona + load skill yang relevan → prompt ke model dengan persona + tool list.

## File yang boleh disentuh
- `services/claw-runtime/src/role-assignment.ts`
- `services/claw-runtime/src/persona-matcher.ts`
- `packages/shared/prisma/schema.prisma` (tambah model Persona jika belum)

## Definisi Selesai
- [ ] `matchPersona(prompt, userContext)` → `{ persona, matchedSkills, confidence }`
- [ ] Jika confidence rendah → tanya user: "Saya akan bertindak sebagai [persona]. Setuju?"
- [ ] Merge persona instructions + skill definitions ke system prompt
- [ ] Skill yang terdeteksi tapi belum ada → trigger skill confirmation flow (T-032)
