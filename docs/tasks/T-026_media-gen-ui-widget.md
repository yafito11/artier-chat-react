# T-026: Media Generation UI Widget (Composer Trigger, Result Display)

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** ui
**Dependency:** T-022, T-017
**Library/versi terkait:** shadcn/ui (card, dialog, progress)
**Referensi desain:** ui_design/artier-chat-media-generation.html

## Deskripsi
Widget di composer chat untuk generate media: trigger button ("generate image" / "generate video"), input prompt + opsi (size, model), progress indicator (terutama untuk video async), display hasil (gambar/video preview).

## File yang boleh disentuh
- `apps/web/components/media/MediaGenWidget.tsx`
- `apps/web/components/media/MediaResult.tsx`
- `apps/web/components/media/MediaGenProgress.tsx`
- `apps/web/components/chat/Composer.tsx` (integrate button)

## Definisi Selesai
- [ ] "Generate" button di composer → buka inline form
- [ ] Form: prompt, type selector (image/video), size/quality options
- [ ] Progress untuk video (task created → polling → complete)
- [ ] Result: gambar preview / video player embed
- [ ] Insert result ke chat sebagai message attachment
