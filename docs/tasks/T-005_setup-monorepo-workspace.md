# T-005: Setup Monorepo Workspace

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** infra
**Dependency:** T-001
**Library/versi terkait:** TypeScript@5.x, turbo.json or npm workspaces
**Referensi desain:** tidak ada

## Deskripsi
Konfigurasi monorepo workspace (npm workspaces atau turborepo): shared packages, service packages, root `tsconfig`, build pipeline, lint.

## File yang boleh disentuh
- `package.json` (root workspaces)
- `turbo.json` (opsional)
- `tsconfig.base.json`
- `.eslintrc.js`

## Definisi Selesai
- [ ] `packages/*` dan `services/*` terdaftar di workspace
- [ ] `npm run build` build semua package
- [ ] Import `@shared/...` work dari service mana pun
- [ ] ESLint config shared
