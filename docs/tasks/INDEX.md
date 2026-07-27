# Task Index — Artier Chat

**Total task:** 55  
**MVP:** 31 | **Post-MVP:** 24  
**Generated:** 2026-07-27  
**PRD acuan:** `docs/PRD.md`  
**Arsitektur:** `docs/ARCHITECTURE.md`  
**Referensi desain:** `ui_design/*.html`

---

## Ringkasan per Tier

| Tier | Logic | UI | Integration | Infra | Total |
|------|-------|----|-------------|-------|-------|
| **MVP** | 15 | 8 | 3 | 5 | **31** |
| **Post-MVP** | 9 | 9 | 0 | 6 | **24** |

## Ringkasan per Modul

| Modul | MVP | Post-MVP | Total |
|-------|-----|----------|-------|
| **shared** | 18 | 7 | 25 |
| **chat** | 8 | 0 | 8 |
| **claw** | 5 | 17 | 22 |

---

## Daftar Task

### Fase 0: Fondasi & Infra

| Tier | ID | Judul | Modul | Kat | Dependency |
|------|----|-------|-------|-----|------------|
| 🟢 MVP | T-001 | Init monorepo + Next.js + Tailwind v4 + shadcn/ui | shared | infra | — |
| 🟢 MVP | T-002 | Setup Prisma + PostgreSQL (base schema + migration) | shared | infra | T-001 |
| 🟢 MVP | T-003 | Setup Redis + realtime pub/sub layer | shared | infra | T-001 |
| 🟢 MVP | T-004 | Setup MinIO client + object storage service | shared | infra | T-001 |
| 🟢 MVP | T-005 | Setup monorepo workspace | shared | infra | T-001 |
| 🟢 MVP | T-006 | Create dashboard layout + module navigation | shared | ui | T-001 |
| 🟢 MVP | T-007 | Create shared settings page | shared | ui | T-006 |

### Fase 1: Provider System

| Tier | ID | Judul | Modul | Kat | Dependency |
|------|----|-------|-------|-----|------------|
| 🟢 MVP | T-008 | Provider profile schema + CRUD API | shared | logic | T-002 |
| 🟢 MVP | T-009 | Provider encryption service (AES-256-GCM) | shared | logic | T-008 |
| 🟢 MVP | T-010 | OpenAI-compatible provider adapter | shared | logic | T-009 |
| 🟢 MVP | T-011 | Anthropic-compatible provider adapter | shared | logic | T-009 |
| 🟢 MVP | T-012 | Provider management UI (list, add, edit, delete) | shared | ui | T-008, T-006 |
| 🟢 MVP | T-013 | Active provider selector per module | shared | ui | T-012 |

### Fase 2: Artier Chat Core

| Tier | ID | Judul | Modul | Kat | Dependency |
|------|----|-------|-------|-----|------------|
| 🟢 MVP | T-014 | Chat conversation schema + CRUD API | chat | logic | T-002 |
| 🟢 MVP | T-015 | Chat streaming endpoint (SSE) via provider adapter | chat | logic | T-014, T-010, T-011 |
| 🟢 MVP | T-016 | Chat sidebar (conversation list, search, delete) | chat | ui | T-014, T-006 |
| 🟢 MVP | T-017 | Chat composer + message list | chat | ui | T-015, T-006 |
| 🟢 MVP | T-018 | Artifact rendering (code, HTML, markdown) | chat | ui | T-017 |
| 🟢 MVP | T-019 | Chat attachment upload (image/file) | chat | ui | T-017 |
| 🟢 MVP | T-020 | Streaming response render (progressive tokens) | chat | ui | T-017, T-015 |
| 🟡 POST | T-021 | Conversation export (JSON/markdown) | chat | logic | T-014 |

### Fase 3: Media Generation Service

| Tier | ID | Judul | Modul | Kat | Dependency |
|------|----|-------|-------|-----|------------|
| 🟢 MVP | T-022 | MediaGen service core + Agnes Image adapter | shared | logic | T-004, T-009 |
| 🟡 POST | T-023 | Agnes Video adapter (async polling) | shared | logic | T-022 |
| 🟢 MVP | T-024 | Auto image-to-URL (upload MinIO → signed URL → cleanup) | shared | logic | T-022, T-004 |
| 🟡 POST | T-025 | Custom provider adapter image-gen/video-gen | shared | logic | T-022, T-012 |
| 🟢 MVP | T-026 | Media generation UI widget (composer trigger, result display) | shared | ui | T-022, T-017 |
| 🟡 POST | T-027 | Provider selection for media gen (default + per-task) | shared | ui | T-025, T-026 |

### Fase 4: Artier Claw Core

| Tier | ID | Judul | Modul | Kat | Dependency |
|------|----|-------|-------|-----|------------|
| 🟢 MVP | T-028 | Claw gateway — WebSocket session manager | claw | logic | T-003, T-005 |
| 🟢 MVP | T-029 | Reasoning loop + tool dispatch engine | claw | logic | T-028, T-011 |
| 🟡 POST | T-030 | Dynamic role assignment (persona matching) | claw | logic | T-029, T-031 |
| 🟢 MVP | T-031 | Skill & Agent library schema + CRUD API | claw | logic | T-002 |
| 🟡 POST | T-032 | Skill confirmation dialog + auto-create flow | claw | ui | T-030, T-031 |
| 🟢 MVP | T-033 | Agent run workspace UI (progress, thinking, result) | claw | ui | T-028, T-006 |
| 🟢 MVP | T-034 | Agent run history + session persistence | claw | logic | T-031, T-014 |

### Fase 5: Integrasi n8n

| Tier | ID | Judul | Modul | Kat | Dependency |
|------|----|-------|-------|-----|------------|
| 🟢 MVP | T-035 | n8n MCP client (connect, auth, tool discovery) | claw | integration | T-005 |
| 🟢 MVP | T-036 | Automation template creation flow (NL → MCP → workflow) | claw | logic | T-035, T-029 |
| 🟢 MVP | T-037 | Automation template storage as skill type | claw | logic | T-036, T-031 |
| 🟢 MVP | T-038 | Automation template UI (preview nodes, approve, list) | claw | ui | T-037, T-033 |

### Fase 6: Presentasi Web

| Tier | ID | Judul | Modul | Kat | Dependency |
|------|----|-------|-------|-----|------------|
| 🟡 POST | T-039 | reveal.js slide generator service | claw | logic | T-029, T-022 |
| 🟡 POST | T-040 | Slide artifact renderer + storage | claw | ui | T-039 |
| 🟡 POST | T-041 | Slide edit via follow-up prompt | claw | logic | T-039, T-034 |

### Fase 7: Integrasi OnlyOffice + MCP

| Tier | ID | Judul | Modul | Kat | Dependency |
|------|----|-------|-------|-----|------------|
| 🟡 POST | T-042 | OnlyOffice MCP server (wrapper, tools: fill_template, convert, dll) | claw | integration | T-004, T-009 |
| 🟡 POST | T-043 | OnlyOffice embed UI (DocsAPI.DocEditor) | claw | ui | T-042, T-006 |
| 🟡 POST | T-044 | AI-assisted document fill via MCP | claw | logic | T-042, T-029 |
| 🟡 POST | T-045 | Document list + storage integration | claw | logic | T-042, T-004 |

### Fase 8: Computer Use

| Tier | ID | Judul | Modul | Kat | Dependency |
|------|----|-------|-------|-----|------------|
| 🟡 POST | T-046 | Sandbox manager (container lifecycle + screenshot) | claw | integration | T-005 |
| 🟡 POST | T-047 | Screenshot → action cycle + vision adapter | claw | logic | T-046, T-011 |
| 🟡 POST | T-048 | Computer use approval UI | claw | ui | T-047, T-033 |
| 🟡 POST | T-049 | Provider capability check + graceful degradation | claw | logic | T-047, T-012 |

### Fase 9: Deployment

| Tier | ID | Judul | Modul | Kat | Dependency |
|------|----|-------|-------|-----|------------|
| 🟢 MVP | T-050 | Quadlet .container files (Artier App, MediaGen) | shared | infra | T-001 |
| 🟢 MVP | T-051 | Quadlet .network + .volume definitions | shared | infra | T-050 |
| 🟢 MVP | T-052 | Quadlet supporting services (Postgres, Redis, MinIO) | shared | infra | T-051 |
| 🟡 POST | T-053 | Caddy reverse proxy configuration | shared | infra | T-051 |
| 🟢 MVP | T-054 | Podman secrets + environment config | shared | infra | T-052 |
| 🟡 POST | T-055 | CI/CD pipeline + auto-update setup | shared | infra | T-050 |

---

## Ringkasan isi MVP vs Post-MVP

### 🟢 MVP (31 task) — bisa langsung dikerjakan

```
Fase 0 (7):  T-001 → T-007     — Monorepo, DB, Redis, MinIO, Dashboard, Settings
Fase 1 (6):  T-008 → T-013     — Provider system + CRUD + UI
Fase 2 (7):  T-014 → T-020     — Chat streaming, composer, artifact, attachment
Fase 3 (3):  T-022, T-024, T-026 — Image generation + auto-upload + widget
Fase 4 (5):  T-028, T-029, T-031, T-033, T-034 — Claw gateway, reasoning loop, skill library, workspace UI
      ⚠️ Role assignment skip — prompt langsung ke model tanpa persona matching dulu
      ⚠️ Skill confirm skip — skill bisa dibuat manual lewat library dulu
Fase 5 (4):  T-035 → T-038     — n8n MCP client + automation template
Fase 9 (4):  T-050, T-051, T-052, T-054 — Basic deployment tanpa Caddy & CI/CD
```

### 🟡 Post-MVP (24 task) — setelah inti stabil

```
T-021   — Chat export (nice to have)
T-023   — Video generation (butuh async infrastructure)
T-025   — Custom provider media adapter (Agnes AI default cukup)
T-027   — Provider selector per-task (default cukup)
T-030   — Dynamic role assignment (kompleks, butuh eksperimen)
T-032   — Skill confirmation dialog (manual skill create cukup)
T-039→041 — Web presentation (fitur standalone)
T-042→045 — OnlyOffice integration (MCP server + embed)
T-046→049 — Computer use (butuh sandbox infra)
T-053   — Caddy reverse proxy (dev langsung akses port cukup)
T-055   — CI/CD (manual deploy cukup untuk self-host)
```

---

## Urutan pengerjaan MVP

```
Fase 0:  T-001 → T-002 → T-003 → T-004 → T-005 → T-006 → T-007
Fase 1:  T-008 → T-009 → T-010 → T-011 → T-012 → T-013
Fase 2:  T-014 → T-015 → T-016 → T-017 → T-018 → T-019 → T-020
         (T-021 skip, post-mvp)
Fase 3:  T-022 → T-024 → T-026
         (T-023, T-025, T-027 skip)
Fase 4:  T-028 → T-029 → T-031 → T-033 → T-034
         (T-030, T-032 skip — prompt langsung ke model)
Fase 5:  T-035 → T-036 → T-037 → T-038
Fase 9:  T-050 → T-051 → T-052 → T-054
         (T-053, T-055 skip)
```

**MVP selesai setelah 31 task.** Setelah itu bisa mulai eksekusi task Post-MVP secara paralel sesuai prioritas.

---

## Legenda

| Simbol | Arti |
|--------|------|
| 🟢 MVP | Masuk rilis pertama |
| 🟡 POST | Setelah MVP stabil |
| 🔵 logic | Business logic, API, engine |
| 🟢 ui | Komponen React, halaman |
| 🟡 integration | Koneksi ke service eksternal |
| 🔴 infra | Setup project, DB, container |
