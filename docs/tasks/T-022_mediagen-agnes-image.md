# T-022: MediaGen Service Core + Agnes Image Adapter

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** logic
**Dependency:** T-004, T-009
**Library/versi terkait:** Agnes AI API (POST /v1/images/generations)
**Referensi desain:** ui_design/artier-chat-media-generation.html

## Deskripsi
Media generation service core: interface `MediaGenService` dengan `generateImage()` dan `generateVideo()`. Implementasi adapter pertama untuk Agnes Image (text-to-image, sync, output URL).

## File yang boleh disentuh
- `services/media-gen/src/index.ts`
- `services/media-gen/src/providers/agnes-image.ts`
- `services/media-gen/src/types.ts`

## Definisi Selesai
- [ ] `generateImage({ prompt, model?, size?, providerId? })` → `{ url, format }`
- [ ] Agnes Image adapter call POST /v1/images/generations
- [ ] Error handling: API down, invalid prompt, rate limit
- [ ] API key dari env/settings, bukan hardcode
