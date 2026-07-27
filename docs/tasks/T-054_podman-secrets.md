# T-054: Podman Secrets + Environment Config

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** infra
**Dependency:** T-052
**Library/versi terkait:** Podman secrets
**Referensi desain:** tidak ada

## Deskripsi
Setup Podman secrets untuk semua credential: jwt-secret, agnes-api-key, n8n-api-key, db-password, redis-password, app-secret-key. Buat env file template untuk development.

## File yang boleh disentuh
- `deploy/secrets/example.env`
- `deploy/secrets/README.md`
- `deploy/scripts/setup-secrets.sh`

## Definisi Selesai
- [ ] Secret list + deskripsi: jwt-secret, agnes-api-key, n8n-api-key, db-password, redis-password, app-secret-key
- [ ] Setup script: `podman secret create` untuk tiap secret
- [ ] Env file template (development): `.env.example`
- [ ] Container reference secrets via `Secret=` di Quadlet
