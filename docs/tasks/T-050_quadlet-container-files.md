# T-050: Quadlet .container Files (Artier App, MediaGen)

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** infra
**Dependency:** T-001
**Library/versi terkait:** Podman@5.x, Quadlet
**Referensi desain:** tidak ada

## Deskripsi
Buat file `.container` Quadlet untuk container utama: Artier App (Next.js) dan Media Gen Service. Include port mapping, volume mount, environment file, network, restart policy.

## File yang boleh disentuh
- `deploy/quadlet/artier-app.container`
- `deploy/quadlet/media-gen.container`
- `deploy/quadlet/sandbox-computer-use.container`

## Definisi Selesai
- [ ] artier-app.container: publish 3000:3000, env file, volume config, network artier-internal
- [ ] media-gen.container: internal port, env file, network artier-internal
- [ ] sandbox-computer-use.container: internal port, network sandbox-network (terisolasi)
- [ ] `[Service] Restart=always`, `TimeoutStartSec=900`
