# T-001: Init Monorepo + Next.js + Tailwind v4 + shadcn/ui

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** infra
**Dependency:** tidak ada
**Library/versi terkait:** Next.js@16.x, Tailwind CSS@4.x, shadcn/ui@3.x, TypeScript@5.x
**Referensi desain:** tidak ada

## Deskripsi
Bootstrap project structure: Next.js App Router, TypeScript, Tailwind CSS v4 (`@import "tailwindcss"`, `@theme` inline config), shadcn/ui via `npx shadcn@latest init -t next`, folder structure monorepo dengan `packages/shared/`, `services/`, `apps/web/`.

## File yang boleh disentuh
- Seluruh project scaffold (generate via CLI)

## Definisi Selesai
- [ ] `npx create-next-app` dengan App Router + TypeScript + Tailwind
- [ ] `npx shadcn@latest init` berhasil, komponen `button` terinstall
- [ ] Tailwind v4 config di `globals.css` dengan `@import "tailwindcss"` + `@theme`
- [ ] Folder structure: `packages/shared/`, `services/media-gen/`, `services/claw-runtime/`
- [ ] `tsconfig` paths: `@shared/*` → `packages/shared/*`
- [ ] `npm run dev` jalan tanpa error
