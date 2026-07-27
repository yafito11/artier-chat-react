# T-051: Quadlet .network + .volume Definitions

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** infra
**Dependency:** T-050
**Library/versi terkait:** Podman@5.x, Quadlet
**Referensi desain:** tidak ada

## Desc
Buat file .network dan .volume Quadlet: artier-internal.network, n8n-network.network, onlyoffice-network.network, sandbox-network.network. Volume: postgres-data.volume, minio-data.volume, artier-config.volume, onlyoffice-cache.volume

## Files
- deploy/quadlet/artier-internal.network
- deploy/quadlet/n8n-network.network  
- deploy/quadlet/onlyoffice-network.network
- deploy/quadlet/sandbox-network.network
- deploy/quadlet/postgres-data.volume
- deploy/quadlet/minio-data.volume
- deploy/quadlet/artier-config.volume
- deploy/quadlet/onlyoffice-cache.volume

## Done
- [ ] .network files dengan driver bridge, subnet, internal (untuk sandbox)
- [ ] .volume files dengan label
- [ ] sandbox-network: internal=true (tidak ada akses luar)
