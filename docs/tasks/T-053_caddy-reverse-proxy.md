# T-053: Caddy Reverse Proxy Configuration

**Tier:** post-mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** infra
**Dependency:** T-051
**Library/versi terkait:** Caddy@latest
**Referensi desain:** tidak ada

## Deskripsi
Konfigurasi Caddy sebagai reverse proxy tunggal: handle TLS (auto Let's Encrypt), routing ke Artier App (domain → port 3000), ke MinIO console (opsional), ke OnlyOffice API (opsional, via internal).

## File yang boleh disentuh
- `deploy/caddy/Caddyfile`
- `deploy/quadlet/caddy.container`
- `deploy/quadlet/caddy-data.volume`

## Definisi Selesai
- [ ] Caddyfile routing: `artier.example.com` → `localhost:3000`
- [ ] Auto TLS via Let's Encrypt
- [ ] Security headers: CSP, X-Frame-Options, HSTS
- [ ] Caddy container: port 443 publish, volume untuk config + data
