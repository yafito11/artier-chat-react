# T-025: Custom Provider Adapter Image-Gen/Video-Gen

**Tier:** post-mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** logic
**Dependency:** T-022, T-012
**Library/versi terkait:** OpenAI-compatible (dalle, seedance, dll)
**Referensi desain:** tidak ada

## Deskripsi
Adapter untuk custom provider image-gen/video-gen via sistem provider (T-012). Provider dengan tipe `image-gen` atau `video-gen` bisa dipanggil lewat MediaGenService, tidak hanya Agnes AI.

## File yang boleh disentuh
- `services/media-gen/src/providers/custom-image.ts`
- `services/media-gen/src/providers/custom-video.ts`
- `services/media-gen/src/provider-registry.ts`

## Definisi Selesai
- [ ] `ProviderRegistry` resolve provider berdasarkan `providerId` atau type default
- [ ] Custom image adapter: call ke base_url yang disimpan di provider profile
- [ ] Custom video adapter: support sync & async (provider-defined)
- [ ] Fallback: kalau provider tidak reachable → error pesan jelas
