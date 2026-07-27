# T-009: Provider Encryption Service (AES-256-GCM)

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** logic
**Dependency:** T-008
**Library/versi terkait:** Node.js built-in `crypto`
**Referensi desain:** tidak ada

## Deskripsi
Service enkripsi/dekripsi API key provider: `encrypt(plaintext) → ciphertext` dan `decrypt(ciphertext) → plaintext`. AES-256-GCM, master key dari env `APP_SECRET_KEY`. Decrypt hanya di memory, tidak pernah log plain text.

## File yang boleh disentuh
- `packages/shared/src/encryption.ts`
- `apps/web/app/api/provider/route.ts` (integrate encrypt on create/update)
- `apps/web/app/api/provider/[id]/route.ts` (integrate decrypt for usage)

## Definisi Selesai
- [ ] `encrypt(plaintext)` return `{ encrypted: string, iv: string, tag: string }`
- [ ] `decrypt(encrypted, iv, tag)` return plaintext
- [ ] Unit test: encrypt → decrypt → same plaintext
- [ ] Unit test: wrong master key → error
- [ ] Tidak ada plain text API key di log atau response API
