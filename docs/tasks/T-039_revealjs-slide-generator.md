# T-039: reveal.js Slide Generator Service

**Tier:** post-mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** logic
**Dependency:** T-030, T-022
**Library/versi terkait:** reveal.js@5.x (CDN)
**Referensi desain:** ui_design/presentation-media-references.html
**Blocked by:** F1 (Format presentasi web-native — menunggu konfirmasi reveal.js)

## Deskripsi
Service untuk generate presentasi web-native: user minta "buat presentasi tentang X" → Claw tentukan struktur slide → tanya media dulu → generate konten tiap slide sebagai HTML sections → output satu file HTML dengan reveal.js.

## File yang boleh disentuh
- `services/claw-runtime/src/presentation/slide-generator.ts`
- `services/claw-runtime/src/presentation/template.ts`
- `services/claw-runtime/src/presentation/types.ts`

## Definisi Selesai
- [ ] `generatePresentation(topic, slides, media?)` → `{ html: string }`
- [ ] Output: satu file HTML valid dengan CDN reveal.js
- [ ] Slide sections: `<section>` per slide, nested untuk vertical slides
- [ ] Sebelum generate: tanya user "butuh gambar/video pendukung?"
- [ ] Jika ya: integrasi dengan MediaGenService untuk gambar/video tiap slide
- [ ] Template: default dark theme, styling konsisten
