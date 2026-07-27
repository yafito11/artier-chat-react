# T-032: Skill Confirmation Dialog + Auto-Create Flow

**Tier:** post-mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** ui
**Dependency:** T-030, T-031
**Library/versi terkait:** shadcn/ui (dialog, form, badge)
**Referensi desain:** ui_design/artier-claw-agent-workspace.html (skill confirmation panel)

## Deskripsi
Dialog konfirmasi saat Artier Claw mendeteksi need untuk skill baru: tampilkan nama skill, deskripsi, apa yang akan dilakukan, tombol approve/reject. Jika approve → auto-create skill + simpan di library. Jika reject → Claw lanjut tanpa skill itu.

## File yang boleh disentuh
- `apps/web/components/claw/SkillConfirmationDialog.tsx`
- `apps/web/components/claw/ClawWorkspace.tsx` (integrate)

## Definisi Selesai
- [ ] Dialog muncul saat Claw mendeteksi skill baru diperlukan
- [ ] Preview: nama skill, deskripsi, tool list yang akan di-register
- [ ] Approve: panggil API create skill → skill tersimpan → Claw lanjut
- [ ] Reject: Claw lanjut tanpa skill baru (catat alasan optional)
- [ ] "Don't ask again for this session" checkbox
