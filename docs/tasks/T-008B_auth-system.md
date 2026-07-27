# T-008B: Authentication System — Login Username & Password

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** infra
**Dependency:** T-001
**Library/versi terkait:** bcryptjs, jsonwebtoken, next-auth atau custom session
**Referensi desain:** tidak ada

## Deskripsi
Sistem autentikasi: login via username + password. Session disimpan di JWT cookie atau token-based. Middleware validasi session di tiap API route. Halaman login sebagai default page sebelum masuk dashboard.

## File yang boleh disentuh
- `apps/web/app/login/page.tsx`
- `apps/web/app/api/auth/login/route.ts`
- `apps/web/app/api/auth/me/route.ts`
- `packages/shared/src/auth/session.ts`
- `packages/shared/src/auth/password.ts`
- `apps/web/middleware.ts` (Next.js edge middleware untuk protect routes)

## Definisi Selesai
- [ ] `POST /api/auth/login` — terima username+password, validasi hash bcrypt, return JWT/ token
- [ ] `GET /api/auth/me` — validasi token, return user info
- [ ] Halaman login (sederhana, dark mode sesuai UI)
- [ ] Session cookie httpOnly + secure + sameSite strict
- [ ] Redirect ke /login jika belum login
- [ ] Seed: user default (username: admin / artier)
- [ ] Password di-hash bcrypt sebelum disimpan di DB

## Catatan
- User model di Prisma: id, username, passwordHash, createdAt
- MVP cukup single user (self-host). Multi-user post-mvp.
