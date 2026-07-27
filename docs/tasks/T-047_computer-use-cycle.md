# T-047: Screenshot → Action Cycle + Provider Vision Adapter

**Tier:** post-mvp
**Status:** belum-mulai
**Modul:** claw
**Kategori:** logic
**Dependency:** T-046, T-011
**Library/versi terkait:** Anthropic-compatible (vision + tool use)
**Referensi desain:** tidak ada

## Deskripsi
Implementasi siklus computer use: capture screenshot → kirim ke model (vision) → model return action (click/type/scroll dengan koordinat) → execute di sandbox → repeat. Provider adapter khusus untuk model dengan vision + action output.

## File yang boleh disentuh
- `services/sandbox/src/computer-use-loop.ts`
- `services/sandbox/src/action-parser.ts`
- `services/claw-runtime/src/providers/computer-use-adapter.ts`

## Definisi Selesai
- [ ] Cycle: screenshot → model vision → parse action → execute → repeat
- [ ] Action format: `{ type: 'click', x, y } | { type: 'type', text } | { type: 'scroll', dx, dy }`
- [ ] Max iterations: 50
- [ ] Error: jika model return action tidak valid → retry 3x → abort
- [ ] Provider check: vision capability? structured output? (T-049)
