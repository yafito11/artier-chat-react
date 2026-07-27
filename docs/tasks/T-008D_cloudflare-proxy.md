# T-008D: Cloudflare Proxy — Bot Protection + DDoS Shield

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** infra
**Dependency:** T-001
**Library/versi terkait:** Cloudflare (DNS + proxy), Caddy atau Cloudflare Tunnel
**Referensi desain:** tidak ada

## Deskripsi
Konfigurasi Cloudflare sebagai reverse proxy di depan aplikasi. Bisa via:
- **Cloudflare Tunnel** (paling aman — aplikasi gak perlu buka port publik)
- **DNS proxy** (orange cloud) + firewall rules

Cloudflare handle: DDoS protection, bot fight mode, rate limiting tambahan di edge, IP geolocation filtering, SSL/TLS.

## File yang boleh disentuh
- `deploy/cloudflare/README.md`
- `deploy/cloudflare/tunnel-config.yml` (opsional)
- `deploy/caddy/Caddyfile` (adjust untuk tunnel atau proxy)

## Definisi Selesai
- [ ] Dokumentasi setup: domain → Cloudflare DNS → aplikasi
- [ ] Firewall rule: block traffic dari negara tertentu (opsional)
- [ ] Bot Fight Mode: on
- [ ] SSL/TLS: Full (strict)
- [ ] Opsional Cloudflare Tunnel: aplikasi jalan tanpa port publik

## Catatan
- Cloudflare Tunnel paling recommended untuk self-host: gak perlu port forwarding, gak perlu expose IP rumah, tunnel langsung ke Cloudflare edge.
- Setup: `cloudflared tunnel create` → pointing ke localhost:3000
- Tapi butuh domain yang di-manage Cloudflare.
- **Jika belum punya domain**: dokumentasi setup dengan DNS proxy aja (orange cloud).
