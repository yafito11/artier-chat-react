# T-008C: Security Middleware — Rate Limit + CORS + Headers

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** infra
**Dependency:** T-008B
**Library/versi terkait:** express-rate-limit (untuk Next.js), helmet-style headers manual, CORS config
**Referensi desain:** tidak ada

## Deskripsi
Layer keamanan di tiap API route: rate limiting per endpoint (misal 100 request/menit), CORS restricted ke origin sendiri, security headers (CSP, X-Frame-Options, X-Content-Type-Options, HSTS).

## File yang boleh disentuh
- `apps/web/middleware.ts` (tambah rate limit + headers)
- `packages/shared/src/security/rate-limit.ts`
- `packages/shared/src/security/cors.ts`
- `next.config.ts` (security headers)

## Definisi Selesai
- [ ] Rate limit: 100 req/min per IP untuk API, 20 req/min untuk login
- [ ] CORS: allow cuma origin sendiri (self-host)
- [ ] Security headers: CSP, X-Frame-Options DENY, HSTS, X-Content-Type-Options nosniff
- [ ] Rate limit response: 429 Too Many Requests + Retry-After header
- [ ] Configurable via env (untuk development bisa longgar)
