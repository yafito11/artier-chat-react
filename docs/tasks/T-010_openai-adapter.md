# T-010: OpenAI-Compatible Provider Adapter

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** logic
**Dependency:** T-009
**Library/versi terkait:** OpenAI JS SDK atau fetch manual
**Referensi desain:** tidak ada

## Deskripsi
Adapter untuk provider OpenAI-compatible API (format chat completions). Method: `chat(messages, model, stream?)` → streaming/response. Support SSE streaming. Digunakan oleh Artier Chat dan Artier Claw.

## File yang boleh disentuh
- `packages/shared/src/providers/openai-adapter.ts`
- `packages/shared/src/providers/types.ts`

## Definisi Selesai
- [ ] `chat(messages, model, stream?)` return string atau AsyncIterable<string>
- [ ] Support streaming via SSE (parameter `stream: true`)
- [ ] Error handling: timeout, rate limit, auth error
- [ ] Unit test with mock HTTP
