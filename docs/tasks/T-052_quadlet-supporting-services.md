# T-052: Quadlet Supporting Services (Postgres, Redis, MinIO)

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** infra
**Dependency:** T-051
**Library/versi terkait:** Podman@5.x, Quadlet, postgres:16, redis:7, minio/minio
**Referensi desain:** tidak ada

## Deskripsi
Buat file `.container` Quadlet untuk service pendukung: PostgreSQL, Redis, MinIO. Include image tag, port mapping, volume mount, env vars (password, keys), network.

## File yang boleh disentuh
- `deploy/quadlet/postgres.container`
- `deploy/quadlet/redis.container`
- `deploy/quadlet/minio.container`

## Definisi Selesai
- [ ] postgres.container: image postgres:16, volume postgres-data, env POSTGRES_PASSWORD dari secret
- [ ] redis.container: image redis:7, optional volume redis-data
- [ ] minio.container: image minio/minio, volume minio-data, env MINIO_ROOT_USER/PASSWORD
- [ ] Masing-masing di network artier-internal
