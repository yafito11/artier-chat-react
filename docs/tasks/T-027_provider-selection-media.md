# T-027: Provider Selection for Media Gen (Default + Per-Task)

**Tier:** post-mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** ui
**Dependency:** T-025, T-026
**Library/versi terkait:** shadcn/ui (select)
**Referensi desain:** ui_design/artier-chat-media-generation.html (provider selector)

## Deskripsi
Integrasi MediaGenWidget dengan sistem provider: user bisa pilih provider per-task (dropdown di form), atau pakai default dari settings. Provider difilter sesuai tipe (image-gen / video-gen).

## File yang boleh disentuh
- `apps/web/components/media/MediaGenWidget.tsx`
- `apps/web/components/media/ProviderSelector.tsx`

## Definisi Selesai
- [ ] Dropdown provider di form generate media
- [ ] Filter: image-gen provider untuk image, video-gen untuk video
- [ ] Default: ambil dari active provider settings
- [ ] Labeling: "Agnes Image (default)" / "Custom: GPT Image"
