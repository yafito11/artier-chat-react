# T-049: Provider Capability Check + Graceful Degradation

**Tier:** post-mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** logic
**Dependency:** T-047, T-012
**Library/versi terkait:** tidak ada
**Referensi desain:** tidak ada

## Deskripsi
Cek apakah provider yang di-setup user mendukung computer use (vision + structured action output). Jika tidak: nonaktifkan fitur dengan pesan jelas. Daftar capability per provider type.

## File yang boleh disentuh
- `packages/shared/src/providers/capability-check.ts`
- `packages/shared/src/providers/types.ts`
- `services/claw-runtime/src/providers/computer-use-adapter.ts`

## Definisi Selesai
- [ ] `checkCapability(providerId, capability: 'vision' | 'tool_use' | 'computer_use')` → boolean
- [ ] Jika computer use tidak supported: fitur dinonaktifkan di UI
- [ ] Pesan: "Computer use membutuhkan model dengan vision + action output. Provider saat ini (...), tidak mendukung. Ganti provider ke ..."
- [ ] Daftar capability mapping: provider compatibility → available features
