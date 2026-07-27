# T-003: Setup Redis + Realtime pub/sub Layer

**Tier:** mvp
**Status:** belum-mulai
**Modul:** shared
**Kategori:** infra
**Dependency:** T-001
**Library/versi terkait:** Redis@7, ioredis@5
**Referensi desain:** tidak ada

## Deskripsi
Setup Redis client + pub/sub wrapper yang dipakai untuk: session cache, job queue, dan realtime event streaming antar service.

## File yang boleh disentuh
- `packages/shared/src/redis.ts`
- `packages/shared/src/pubsub.ts`
- `packages/shared/src/queue.ts`

## Definisi Selesai
- [ ] Redis client bisa connect dengan config dari env
- [ ] pub/sub wrapper: `publish(channel, msg)` + `subscribe(channel, handler)`
- [ ] Simple job queue: `enqueue(job)` + `process(queue, handler)`
- [ ] Unit test: pub/sub message delivery
