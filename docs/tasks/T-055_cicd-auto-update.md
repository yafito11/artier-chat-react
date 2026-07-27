# T-055: CI/CD Pipeline + Auto-Update Setup

**Tier:** post-mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** infra
**Dependency:** T-050
**Library/versi terkait:** GitHub Actions (atau GitLab CI), podman-auto-update.timer
**Referensi desain:** tidak ada

## Deskripsi
CI/CD pipeline: build image Artier App + MediaGen Service, push ke registry (ghcr.io). Setup `podman-auto-update.timer` untuk container yang aman di-auto-update. Rollback strategy.

## File yang boleh disentuh
- `.github/workflows/deploy.yml`
- `deploy/quadlet/artier-app.container` (tambah label `io.containers.autoupdate=registry`)

## Definisi Selesai
- [ ] GitHub Actions: build on push to main, push image ke ghcr.io
- [ ] Container label: `io.containers.autoupdate=registry` untuk Artier App & MediaGen
- [ ] `podman-auto-update.timer` running di host
- [ ] Rollback: maintain 2 previous image tags, manual rollback script
