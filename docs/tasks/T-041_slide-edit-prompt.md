# T-041: Slide Edit via Follow-Up Prompt

**Tier:** post-mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** logic
**Dependency:** T-039, T-034
**Library/versi terkait:** tidak ada
**Referensi desain:** ui_design/presentation-media-references.html
**Blocked by:** F1 (Format presentasi web-native)

## Deskripsi
User bisa edit presentasi dengan follow-up prompt: "ubah slide 3 jadi..." atau "tambah slide tentang...". Claw modify HTML yang sudah ada, simpan versi baru.

## File yang boleh disentuh
- `services/claw-runtime/src/presentation/slide-editor.ts`
- `apps/web/api/presentation/[id]/edit/route.ts`

## Definisi Selesai
- [ ] `editSlide(html, prompt)` → parse HTML, modify section yang relevan, return HTML baru
- [ ] Operasi: ubah konten slide, tambah slide, hapus slide, reorder
- [ ] Versioning: simpan versi sebelumnya (simple: createdAt version)
- [ ] Preview perubahan sebelum save
