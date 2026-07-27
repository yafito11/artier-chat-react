# T-011: Anthropic-Compatible Provider Adapter

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** logic
**Dependency:** T-009
**Library/versi terkait:** Anthropic SDK atau fetch manual
**Referensi desain:** tidak ada

## Deskripsi
Adapter untuk provider Anthropic-compatible API (format Messages API). Method: `chat(messages, model, stream?)` → streaming/response. Support SSE streaming. Digunakan oleh Artier Chat dan Artier Claw.

## File yang boleh disentuh
- `packages/shared/src/providers/anthropic-adapter.ts`
- `packages/shared/src/providers/types.ts`

## Definisi Selesai
- [ ] `chat(messages, model, stream?)` return string atau AsyncIterable<string>
- [ ] Support streaming
- [ ] Error handling: timeout, rate limit, auth error
- [ ] Unit test with mock HTTP
