# T-013: Active Provider Selector per Module

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** ui
**Dependency:** T-012
**Library/versi terkait:** shadcn/ui (select), Zustand@5.x
**Referensi desain:** ui_design/artier-chat-media-generation.html (provider selector)

## Deskripsi
Selector untuk memilih active provider per modul (chat, agent, image-gen, video-gen). Zustand store untuk state active provider IDs. Bisa ganti kapan saja.

## File yang boleh disentuh
- `apps/web/stores/provider-store.ts`
- `apps/web/components/provider/ActiveProviderSelector.tsx`
- `apps/web/app/dashboard/settings/page.tsx` (integrate)

## Definisi Selesai
- [ ] Zustand store: `activeProviders` (chat/agent/image-gen/video-gen → providerId)
- [ ] UI selector: dropdown per tipe di settings
- [ ] Provider Type filter: hanya tampilkan provider dengan type matching
- [ ] Persist pilihan (localStorage atau database)
