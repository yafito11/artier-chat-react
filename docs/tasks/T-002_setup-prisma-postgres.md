# T-002: Setup Prisma + PostgreSQL (base schema + migration)

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** infra
**Dependency:** T-001
**Library/versi terkait:** Prisma@7.x, PostgreSQL@16
**Referensi desain:** tidak ada

## Deskripsi
Install Prisma, init, setup `prisma.config.ts` dengan `DATABASE_URL`, buat `prisma/schema.prisma` dengan skema dasar (User, Conversation, ProviderProfile, Skill, Agent, MemoryEntry, Document, AutomationTemplate).

## File yang boleh disentuh
- `packages/shared/prisma/schema.prisma`
- `packages/shared/prisma.config.ts`
- `packages/shared/src/db.ts`

## Definisi Selesai
- [ ] Prisma client bisa generate
- [ ] `prisma migrate dev` berhasil bikin tabel-tabel
- [ ] Seed script bisa insert data sample
- [ ] `prisma studio` bisa akses

## Catatan Tambahan
Skema awal cukup untuk semua modul. Migrasi tambahan bisa dibuat per-task nanti.
