# T-023: Agnes Video Adapter (Async Polling)

**Tier:** post-mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** logic
**Dependency:** T-022
**Library/versi terkait:** Agnes AI API (POST /v1/videos async, GET poll)
**Referensi desain:** ui_design/artier-chat-media-generation.html

## Deskripsi
Adapter untuk Agnes Video: text-to-video via POST /v1/videos (async), polling status via GET /agnesapi?video_id=..., return URL saat complete. Support image-to-video via image_inputs.

## File yang boleh disentuh
- `services/media-gen/src/providers/agnes-video.ts`
- `services/media-gen/src/types.ts`

## Definisi Selesai
- [ ] `generateVideo({ prompt, model?, dimensions?, frames?, frameRate? })` → `{ taskId, poll() }`
- [ ] Polling function: `poll(taskId)` → `{ status, url? }`
- [ ] Timeout: throw error jika > 10 menit
- [ ] Image-to-video: terima array URLs sebagai `image_inputs`
- [ ] Keyframe support: terima `keyframes` data
