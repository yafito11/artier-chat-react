# T-048: Computer Use Approval UI (Session + Per-Action Prompt)

**Tier:** post-mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** ui
**Dependency:** T-047, T-033
**Library/versi terkait:** shadcn/ui (dialog, button, progress)
**Referensi desain:** tidak ada
**Blocked by:** H2 (Computer use approval level — menunggu konfirmasi)

## Deskripsi
UI approval untuk computer use: sesi dimulai → dialog konfirmasi ("Artier Claw akan mengontrol lingkungan sandbox. Setuju?") → selama sesi, untuk aksi ireversibel tampilkan konfirmasi (hybrid approval). Tampilkan screenshot live.

## File yang boleh disentuh
- `apps/web/components/claw/ComputerUseApproval.tsx`
- `apps/web/components/claw/ComputerUseSession.tsx`
- `apps/web/components/claw/LiveScreenshotViewer.tsx`

## Definisi Selesai
- [ ] Session start dialog: "Setujui Artier Claw mengontrol sandbox?"
- [ ] Live screenshot viewer update tiap action
- [ ] Per-action prompt: hanya untuk aksi ireversibel (submit, type password)
- [ ] Interrupt button: stop sesi kapan saja
- [ ] Session log: riwayat aksi yang sudah dieksekusi
