# T-008: Provider Profile Schema + CRUD API

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** logic
**Dependency:** T-002
**Library/versi terkait:** Prisma@7.x
**Referensi desain:** tidak ada

## Deskripsi
Tambah model `ProviderProfile` di Prisma schema, API CRUD (create/read/update/delete) via Next.js API routes. Tipe provider: `chat`, `agent`, `image-gen`, `video-gen`. Kompatibilitas: `openai`, `anthropic`. API key disimpan encrypted (field terpisah, enkripsi di T-009).

## File yang boleh disentuh
- `packages/shared/prisma/schema.prisma` (tambah model ProviderProfile)
- `apps/web/app/api/provider/route.ts`
- `apps/web/app/api/provider/[id]/route.ts`

## Definisi Selesai
- [ ] Prisma model ProviderProfile + migration
- [ ] `POST /api/provider` — create
- [ ] `GET /api/provider` — list all (tanpa API key plain text)
- [ ] `GET /api/provider/[id]` — detail
- [ ] `PUT /api/provider/[id]` — update
- [ ] `DELETE /api/provider/[id]` — soft/hard delete
- [ ] Validasi: type enum, compatibility enum, base_url format URL
