# PRD: Artier Chat — AI Chat + Artier Claw Agentic Platform

> **Version:** 1.0  
> **Status:** Draft — menunggu konfirmasi keputusan terbuka  
> **Referensi desain:** `ui_design/*.html` (5 file HTML wireframe interaktif)

---

## 1. Ringkasan Produk

Artier Chat adalah aplikasi AI berbasis web dengan dua modul utama dalam satu dashboard:

1. **Artier Chat** — pengalaman chat AI konvensional: percakapan, streaming respons, artifact rendering. Tidak menjalankan tool/skill/agent di luar percakapan biasa.
2. **Artier Claw** — modul agentic terpisah: agent runtime dengan reasoning loop multi-turn, dynamic role assignment, skill system, automation builder (n8n), presentasi web-native, integrasi dokumen (OnlyOffice), generate media (gambar/video), dan computer use.

Kedua modul dipisah tegas secara arsitektur dan UX — bukan satu chat window yang "kadang jadi agent", tapi dua ruang kerja berbeda yang berbagi: sistem provider (BYOK), skill/agent/automation-template library, dan kredensial integrasi (n8n, OnlyOffice).

### 1.1 Target Pengguna

- Individual power user / developer yang ingin satu workspace AI + agentic
- Pengguna yang sudah punya instance n8n sendiri (BYO-n8n)
- Pengguna yang ingin BYOK (bawa API key sendiri ke provider AI mana pun)
- Pengguna yang butuh office suite terintegrasi (dokumen, spreadsheet, presentasi)

---

## 2. Fitur A: Artier Chat (Modul Percakapan)

### 2.1 Deskripsi

Chat murni conversational — streaming respons AI, artifact rendering (code block dengan preview, HTML preview, markdown), riwayat percakapan per sesi. Fitur generate gambar/video (lihat bagian L) bisa dipicu langsung dari composer chat.

TIDAK menjalankan tool/skill/agent di luar percakapan. Semua kebutuhan agentic diarahkan eksplisit oleh user ke modul Artier Claw.

### 2.2 Perilaku Kunci

- **Streaming response** — teks dikirim token-by-token via SSE/WebSocket, render progresif di chat bubble
- **Artifact rendering** — code block dengan syntax highlight + preview button; HTML artifact dirender di iframe sandboxed; markdown artifact dengan live preview
- **Riwayat** — per-conversation history, bisa search, delete, export
- **Multi-session** — user bisa punya banyak percakapan paralel di sidebar

### 2.3 Referensi Arsitektur

- Pola streaming: Server-Sent Events (SSE) atau WebSocket, provider-agnostic (adapter pattern)
- Artifact: pola terinspirasi dari ChatGPT artifacts dan Claude artifacts, dirender inline di chat

---

## 3. Fitur B: Artier Claw (Modul Agentic)

### 3.1 Deskripsi

Agent runtime dengan arsitektur terinspirasi **OpenClaw** (gateway proses tunggal, reasoning loop multi-turn, tool dispatch, model-agnostic lewat provider adapter) dan pola dynamic role assignment ala **Hermes Agent**.

### 3.2 Dynamic Role Assignment (Hermes-style)

Saat user memberikan prompt kerja ke Artier Claw:

1. Agent menentukan peran (persona) yang cocok berdasarkan prompt
2. Cek skill yang dibutuhkan di library
3. Kalau skill sudah ada → jalankan
4. Kalau skill belum ada → WAJIB minta konfirmasi user dulu:
   - Preview: nama skill yang akan dibuat
   - Deskripsi apa yang akan dilakukan
   - Tombol approve/reject
5. Setelah berhasil, tawarkan simpan sebagai Agent permanen untuk dipakai ulang

### 3.3 Reasoning Loop & Tool Dispatch

- Multi-turn loop: model → tool call → tool result → model → ...
- Tool dispatch: registry tool internal (search file, kalkulasi, API call) + tool eksternal (MCP client ke n8n, generate media, computer use)
- Model-agnostic: adapter pattern yang sama dengan sistem Custom Provider (bagian C)

### 3.4 Format Definisi Persona/Skill

Adopsi pola file config OpenClaw (markdown per-aspek) tapi disimpan terstruktur di database:

| Field | Tipe | Deskripsi |
|-------|------|-----------|
| `id` | UUID | Primary key |
| `name` | string | Nama persona/skill |
| `type` | enum | `persona`, `skill`, `automation_template` |
| `persona_md` | text | Persona definition (markdown) |
| `instruction_md` | text | Instruksi sistem (markdown) |
| `tool_convention_md` | text | Convention tools (markdown) |
| `profile_md` | text | User profile relevan (markdown) |
| `created_at` | timestamp | |
| `updated_at` | timestamp | |
| `enabled` | boolean | |

### 3.5 Perbedaan dengan "Self-Improving" (Presisi Istilah)

Fitur "belajar dari pengalaman" di Artier Claw adalah **learning loop level aplikasi**, BUKAN retraining/fine-tuning bobot model:

- Selesaikan tugas → deteksi prosedur/preferensi/fakta reusable
- Simpan sebagai memory/skill/file
- Muat ulang di sesi berikutnya
- Eksekusi berikutnya lebih baik karena konteks sudah tersedia

### 3.6 Referensi Arsitektur

| Referensi | Diadopsi? | Catatan |
|-----------|-----------|---------|
| **OpenClaw** gateway + tool dispatch | ✅ Inspirasi arsitektur | MIT license (TypeScript). Konsep gateway tunggal yang memultipleks WebSocket + HTTP. Build gateway sendiri yang lebih ringan karena konteks Artier lebih spesifik. |
| **Hermes Agent** dynamic role + 3-layer memory | ✅ Diadopsi | Session context → persistent facts (MEMORY.md / USER.md style) → procedural skills (SKILL.md style). |
| **Hermes Agent** write-approval gate | ✅ Diadopsi | User confirmation sebelum skill baru dibuat/dimodifikasi. |

**Trade-off: Reuse pola OpenClaw vs build gateway sendiri**

| Opsi | Keuntungan | Kerugian |
|------|------------|----------|
| Reuse OpenClaw | Sudah terbukti, komunitas, MIT | Mungkin overweight untuk kebutuhan Artier; kompleksitas tambahan; dependensi eksternal |
| Build gateway sendiri | Ringan, spesifik, kontrol penuh | Riset + develop lebih lama; tidak ada komunitas |

**Rekomendasi awal:** Bangun gateway sendiri dengan arsitektur terinspirasi OpenClaw — lebih ringan dan bisa disesuaikan dengan kebutuhan dual-modul Artier.

---

## 4. Fitur C: Sistem Custom Provider (BYOK)

### 4.1 Deskripsi

User memasukkan Base URL, API Key, dan nama model — dua mode kompatibilitas:

1. **OpenAI-compatible** — format chat completions API
2. **Anthropic-compatible** — format Messages API

Satu sistem provider dipakai bersama Artier Chat & Artier Claw, tapi bisa di-assign berbeda per modul/per Agent.

### 4.2 Multi-Profile Provider

| Field | Tipe | Deskripsi |
|-------|------|-----------|
| `id` | UUID | |
| `name` | string | Nama profile (misal "OpenRouter GPT-4") |
| `base_url` | string | Endpoint API |
| `api_key` | encrypted | API key (enkripsi AES-256-GCM) |
| `models` | string[] | Daftar model yang tersedia |
| `type` | enum | `chat`, `agent`, `image-gen`, `video-gen` |
| `compatibility` | enum | `openai`, `anthropic` |
| `created_at` | timestamp | |

### 4.3 Keamanan

- API key dienkripsi sebelum disimpan di database — tidak pernah di-log dalam bentuk plain text
- Enkripsi: AES-256-GCM dengan master key dari environment variable
- Key hanya di-decrypt di memory saat akan dipakai

### 4.4 Provider Type Separation

Provider didaftarkan dengan tipe berbeda (`chat`, `agent`, `image-gen`, `video-gen`) supaya user bisa assign model berbeda untuk tiap kebutuhan.

- Provider `chat` — untuk Artier Chat
- Provider `agent` — untuk Artier Claw reasoning
- Provider `image-gen` — untuk generate gambar (bagian L)
- Provider `video-gen` — untuk generate video (bagian L)

Contoh: user bisa pakai OpenAI GPT-4 untuk chat, Claude Opus untuk agent reasoning, Agnes Image gratis untuk gambar, Seedance untuk video — semua dalam satu sistem provider.

---

## 5. Fitur D: Skill & Agent Library (Persistence)

### 5.1 Deskripsi

Skill dan Agent (persona + skill + config) tersimpan sebagai entitas yang bisa:

- Dilihat (read-only atau edit)
- Diedit manual
- Diduplikasi
- Dinonaktifkan (tanpa hapus)
- Dihapus

### 5.2 Skema Data — Tiga Lapis Memori (Hermes-inspired)

| Layer | Storage | Contoh |
|-------|---------|--------|
| **Session context** | Database (conversation_messages) | Pesan dalam satu sesi agent run |
| **Persistent facts** | Database (memory_entries) | Preferensi user, fakta lintas sesi |
| **Procedural skills** | Database (skills) | Langkah-langkah prosedural reusable |

### 5.3 Automation Template sebagai Skill Khusus

**Automation Template** (bagian E) adalah tipe skill khusus:

```json
{
  "id": "uuid",
  "name": "Weekly Report Generator",
  "type": "automation_template",
  "n8n_workflow_id": "wf_abc123",
  "n8n_instance_url": "https://n8n.user-instance.com",
  "description": "Generate weekly report dari database dan kirim email",
  "trigger_type": "scheduled|manual|webhook",
  "parameters_schema": { ... }
}
```

Bukan skill generik biasa — menyimpan referensi ke `workflow_id` n8n dan parameter yang dibutuhkan.

---

## 6. Fitur E: Automation Builder — Integrasi n8n via MCP

### 6.1 Deskripsi

Artier Claw terhubung ke instance n8n milik user lewat **native MCP server n8n** (instance-level, bukan per-workflow).

### 6.2 Riset: n8n MCP Server

- **Minimum version:** n8n v2.20.0 (instance-level MCP support)
- **Availability:** Cloud, Enterprise, dan self-hosted Community Edition
- **Endpoint:** `https://<instance-url>/mcp-server/http`
- **Auth:** Bearer token (MCP access token dari n8n settings)
- **Tool categories:** Workflow management, Execution management, Credential management, Workflow builder, Data tables
- **Key tools:** `search_workflows` (v2.27.0+), `get_workflow_details`, `execute_workflow`, `test_workflow` (v2.15.0+), `publish_workflow` (v2.12.0+), `create_workflow` (workflow builder)

### 6.3 Alur Fitur "Buat Automation Template"

1. User deskripsikan otomatisasi (natural language) di Artier Claw
2. Artier Claw panggil MCP tool n8n untuk membuat/mengubah workflow di instance n8n user
3. Hasil ditampilkan sebagai preview — ringkasan node & alur (bukan JSON mentah)
4. User approve → workflow tersimpan di n8n
5. Referensi workflow disimpan sebagai entitas **Automation Template** di skill library Artier (bagian D)

### 6.4 Keputusan Terbuka: BYO-n8n vs Managed n8n

| Opsi | Keuntungan | Kerugian |
|------|------------|----------|
| **BYO-n8n** (rekomendasi) | Sesuai filosofi BYOK; user kontrol penuh; tidak beban operasional Artier; privasi data tetap di infra user | User harus setup n8n sendiri; friction onboarding lebih tinggi |
| **Managed n8n** | Zero setup untuk user; bisa manage versi & update | Biaya operasional tinggi; data lewat server Artier; tidak semua user mau |

**Rekomendasi awal:** BYO-n8n sebagai default. User self-host n8n (container terpisah — lihat bagian K) dan masukkan URL + credential ke Artier Claw.

### 6.5 Keamanan

- Kredensial API n8n disimpan terenkripsi (sama seperti provider AI di bagian C)
- Komunikasi Artier Claw ↔ n8n lewat MCP over HTTPS dengan Bearer token
- User bisa revoke token kapan saja dari n8n

---

## 7. Fitur F: Presentasi Berbasis Web

### 7.1 Deskripsi

Artier Claw bisa membuat presentasi sebagai **artifact web-native** — HTML/CSS/JS slide deck yang dirender langsung di browser/app.

### 7.2 Format Output Standar: reveal.js

**Rekomendasi:** reveal.js sebagai format output standar.

| Kriteria | reveal.js | Slidev |
|----------|-----------|--------|
| **Weight** | ~180KB minified | ~5MB+ (Vite-based) |
| **Build step** | No build required (load dari CDN) | Butuh Node.js build step |
| **Rendering** | Browser-native, satu HTML file | Butuh Vite dev server |
| **Embed sebagai artifact** | ✅ Ringan, satu file HTML | ❌ Berat, dependency node |
| **Slide structure** | HTML section-based | Markdown-to-HTML |

reveal.js lebih ringan untuk dirender sebagai artifact di dalam Artier Chat/Claw tanpa dependency build-step berat di sisi client.

**Catatan ponytail:** Jika di masa depan butuh kolaborasi real-time atau WYSIWYG editing, evaluasi Slidev atau framework presentation lain yang lebih modern. Hingga saat itu, reveal.js cukup.

### 7.3 Alur Generate Presentasi

1. User minta "buat presentasi tentang X"
2. Artier Claw menentukan jumlah slide, struktur outline
3. **Alur media (WAJIB):** Sebelum generate slide, Artier Claw tanya ke user:
   - "Apakah presentasi ini butuh referensi gambar/video pendukung?"
   - Jika "ya": tampilkan pilihan provider generate gambar/video
   - Jika "tidak": lanjut tanpa generate media tambahan
4. Generate konten tiap slide sebagai HTML (reveal.js sections)
5. Render sebagai artifact web di Artier Chat/Claw
6. Tersimpan sebagai artifact yang bisa dibuka ulang, diedit ulang lewat prompt lanjutan

### 7.4 Edit Lanjutan & Ekspor

- **Edit:** User bisa bilang "ubah slide 3 jadi ..." → Artier Claw modify HTML artifact
- **Ekspor PPTX (v2, opsional):** Konversi HTML → .pptx lewat jalur terpisah (bisa via OnlyOffice API atau library seperti pptxgenjs) kalau user butuh file native untuk PowerPoint/OnlyOffice Presentation

### 7.5 Hubungan dengan Modul Lain

- **Generate media (bagian L):** Dipakai ulang untuk kebutuhan gambar/video pendukung di slide
- **OnlyOffice (bagian G):** Terpisah — ini presentasi web-native sebagai output utama Artier Claw, BUKAN editor office-suite lengkap
- **Format PPTX via OnlyOffice:** Pakai alur generate media yang SAMA (bagian L) untuk referensi gambar/video, agar perilaku konsisten terlepas dari output akhir (web-artifact atau .pptx)

---

## 8. Fitur G: Integrasi OnlyOffice — Dokumen, Excel, PDF

### 8.1 Deskripsi

OnlyOffice Document Server berjalan sebagai container terpisah dari aplikasi utama (bagian K), diakses lewat API JavaScript resmi.

### 8.2 Arsitektur Integrasi

```
┌──────────────────────┐     JWT-signed config     ┌──────────────────────┐
│   Artier Chat App    │ ────────────────────────► │  OnlyOffice Doc      │
│   (Frontend)          │   DocsAPI.DocEditor()    │  Server Container    │
│                      │ ◄──────────────────────── │                      │
└──────────────────────┘                           └──────────────────────┘
        │                                                    │
        │ API call untuk                                    │
        │ manipulasi file                                    │
        ▼                                                    │
┌──────────────────────┐                                    │
│   Artier Claw        │                                    │
│   (AI-assisted fill) │                                    │
└──────────────────────┘                                    │
┌──────────────────────┐                                    │
│   Object Storage     │ ◄── Document files stored here     │
│   (MinIO/S3)         │     (not in OnlyOffice container)  │
└──────────────────────┘                                    │
```

### 8.3 Inisialisasi Editor

```javascript
const config = {
  document: {
    fileType: "docx", // docx, xlsx, pptx, pdf
    key: "unique-key-123",
    title: "Document Title.docx",
    url: "https://storage.artier.dev/documents/file.docx", // signed URL
  },
  documentType: "word", // word, cell, slide
  editorConfig: {
    mode: "edit", // edit | view
  },
  token: "jwt-token-signed-with-secret",
};
const docEditor = new DocsAPI.DocEditor("placeholder", config);
```

### 8.4 JWT Token

- Setiap request editor WAJIB ditandatangani dengan JWT token
- JWT secret dikonfigurasi di OnlyOffice Document Server dan aplikasi Artier
- Token berisi parameter config (document URL, hak akses) — tidak bisa dipalsukan dari client
- Environment variable: `JWT_SECRET`, `JWT_HEADER` (default: Authorization)

### 8.5 Alur AI-Assisted Editing

**Jalur utama:** Artier Claw memanipulasi dokumen lewat OnlyOffice API (mengubah konten file di storage, bukan lewat klik-klik UI).

Alur:
1. Artier Claw generate/ubah konten dokumen via API
2. Dokumen baru disimpan di object storage
3. User buka editor OnlyOffice yang di-embed — konten sudah terisi
4. User bisa edit manual, lalu simpan

**Jalur fallback (computer use):** Untuk kasus yang tidak bisa dilakukan lewat API dokumen, Artier Claw bisa menggunakan computer use (bagian H) sebagai fallback — tapi ini jalur sekunder, bukan utama.

### 8.6 Storage Dokumen

- File dokumen disimpan di **object storage** (MinIO self-hosted atau S3-compatible — lihat bagian K), **bukan** di container OnlyOffice
- OnlyOffice Document Server idealnya stateless terhadap data dokumen — hanya membaca file lewat URL yang diberikan, tidak menyimpan permanen
- Container OnlyOffice hanya butuh persist untuk font/cache

### 8.7 Use Cases

- Membuka/membuat/mengedit dokumen Word (.docx)
- Spreadsheet (.xlsx)
- Presentasi (.pptx — format native, beda dari artifact web-native di bagian F)
- PDF (view-only atau edit terbatas)
- Semua di-embed langsung di Artier Chat

---

## 9. Fitur H: Computer Use

### 9.1 Deskripsi

Artier Claw bisa mengendalikan lingkungan desktop virtual (sandbox) untuk tugas-tugas yang membutuhkan interaksi GUI — seperti mengisi form, navigasi web, atau menggunakan aplikasi yang tidak punya API.

### 9.2 Siklus Computer Use

```
1. Screenshot dari sandbox
2. Model menentukan aksi (click coordinate x,y, type text, scroll, dll)
3. Aksi dieksekusi di lingkungan sandbox
4. Screenshot baru dikirim ke model
5. Ulang sampai tugas selesai
```

### 9.3 Prinsip Keamanan (WAJIB)

| Prinsip | Implementasi |
|---------|--------------|
| **Sandbox wajib** | Eksekusi HANYA di lingkungan terisolasi (container/VM), BUKAN di device asli user |
| **Approval sesi** | User harus approve secara eksplisit sebelum agent mulai computer use |
| **Approval per-aksi (opsional)** | Untuk aksi tidak reversibel (submit form, kirim data) — idealnya minta konfirmasi |
| **Network terbatas** | Sandbox di network terbatas — tidak punya akses bebas ke container lain |

### 9.4 Provider Requirement

Computer use membutuhkan model dengan kapabilitas:
- **Vision** — membaca screenshot
- **Output koordinat aksi terstruktur** — menentukan klik/ketik/scroll dengan koordinat

**Degradasi graceful:** Kalau provider yang di-setup user (bagian C) tidak mendukung computer use:
- Fitur computer use dinonaktifkan dengan pesan jelas
- Artier Claw kasih tahu provider mana yang dibutuhkan
- Jangan gagal diam-diam

### 9.5 Irisan dengan Modul Lain

- **OnlyOffice (G):** Computer use sebagai fallback untuk aksi yang tidak bisa lewat API dokumen
- **n8n (E):** Computer use sebagai fallback untuk UI n8n yang belum ada MCP tool
- Computer use adalah kapabilitas **lintas modul**, bukan fitur berdiri sendiri

---

## 10. Fitur I: Dashboard & Navigasi Dua Modul

### 10.1 Struktur Dashboard

```
┌─────────────────────────────────────────────────┐
│  [Logo]  [Artier Chat]  [Artier Claw]  [⛭]     │
├─────────────────────────────────────────────────┤
│                                                 │
│  Konten modul aktif (chat atau agent workspace) │
│                                                 │
└─────────────────────────────────────────────────┘
```

- Satu dashboard, dua modul (Artier Chat & Artier Claw)
- Navigasi tab/sidebar untuk switch modul
- Setting/gear icon untuk: provider management, integrations (n8n, OnlyOffice), skill library

### 10.2 Data yang Dibagikan Antar Modul

| Data | Dimiliki oleh | Diakses oleh |
|------|---------------|--------------|
| Provider profiles | Sistem provider (modul C) | Artier Chat + Artier Claw |
| Skill & Agent library | Modul D | Artier Claw (utama), Artier Chat (view-only) |
| Automation templates | Modul D+E | Artier Claw |
| Conversation history | Artier Chat | Artier Chat saja |
| Agent run history | Artier Claw | Artier Claw saja |
| n8n credentials | Integrasi (modul E) | Artier Claw |
| OnlyOffice config | Integrasi (modul G) | Artier Chat + Artier Claw |
| Generated media cache | Media service (modul L) | Artier Chat + Artier Claw |

### 10.3 Kontrak Data (Level Kasar)

- **Provider service** → Ekspos API: create/read/update/delete provider profiles, select active provider per modul
- **Skill library** → Ekspos API: CRUD skills, search, filter by type, enable/disable
- **Media service** → Ekspos API: generate image, generate video, get status, get result URL
- **Integrasi n8n** → Logic di Artier Claw runtime, pakai MCP tools
- **Integrasi OnlyOffice** → Frontend embed + backend sign JWT + storage API

---

## 11. Fitur J: Tech Stack

### 11.1 Frontend

| Komponen | Pilihan | Alasan |
|----------|---------|--------|
| Framework | **Next.js (React)** | SSR/SSG, routing, ecosystem matang |
| Styling | **Tailwind CSS** | Utility-first, cepat, desain konsisten (sesuai arahan desain) |
| Component library | **shadcn/ui** | Radix-based, accessible, customizable dengan Tailwind |
| Realtime streaming | **SSE + WebSocket** | SSE untuk streaming chat satu arah, WebSocket untuk agent progress dua arah |
| State management | **React Context / Zustand** | Ringan, cukup untuk state global provider & modul |
| Document editor embed | **OnlyOffice DocsAPI** | Embed via `DocsAPI.DocEditor()` |

### 11.2 Backend

| Komponen | Pilihan | Alasan |
|----------|---------|--------|
| Runtime | **Node.js (TypeScript)** | Satu bahasa dengan frontend, sesuai arsitektur OpenClaw |
| Gateway | **Custom gateway** | Arsitektur terinspirasi OpenClaw — gateway tunggal yang handle WebSocket + HTTP, routing, session lifecycle |
| API framework | **Next.js API routes** atau **Express/Fastify** | Next.js API cukup untuk MVP; pisah ke Express/Fastify kalau butuh WebSocket lebih kompleks |
| Realtime | **WebSocket (ws/uWebSockets)** | Untuk streaming agent run progress, chat streaming via SSE |
| AI provider adapter | **Custom adapter** | Abstraction layer untuk OpenAI-compatible & Anthropic-compatible API |
| Database ORM | **Prisma** atau **Drizzle** | Type-safe, migration, SQL generation |

### 11.3 Database

| Database | Untuk | Alasan |
|----------|-------|--------|
| **PostgreSQL** | Data relasional (provider profiles, skills, agents, conversations, users, settings) | Mature, reliable, JSON support untuk flexible fields |
| **Redis** | Session cache, job queue, realtime pub/sub | Cepat, fitur pub/sub untuk streaming events |
| **Object Storage (MinIO/S3)** | Dokumen OnlyOffice, artifact presentasi, generated images/videos, uploaded references | Scalable, signed URL, akses publik/semi-publik terkontrol |

### 11.4 Trade-off Besar

| Keputusan | Trade-off |
|-----------|-----------|
| **Next.js full-stack vs backend terpisah** | Next.js API routes lebih sederhana untuk MVP; backend terpisah (Express/Fastify) lebih fleksibel untuk WebSocket berat dan skala besar |
| **Prisma vs Drizzle** | Prisma: lebih mature, DX lebih baik, migration auto. Drizzle: lebih ringan, SQL-like, performa lebih tinggi. Rekomendasi: Prisma untuk MVP, migrasi ke Drizzle kalau performa jadi issue |
| **SSE vs WebSocket untuk streaming** | SSE: lebih sederhana, native HTTP, satu arah (cocok streaming chat). WebSocket: dua arah, lebih kompleks, cocok untuk progress agent run yang bidirectional |

**Rekomendasi awal:** Next.js (App Router) + Tailwind + shadcn/ui untuk frontend. Next.js API routes untuk MVP backend. Prisma + PostgreSQL untuk data relasional. Redis untuk cache/queue/realtime. MinIO untuk object storage.

---

## 12. Fitur K: Deployment — Podman, Container Terpisah per Layanan

### 12.1 Arsitektur Container

```
┌─────────────────────────────────────────────────────────────┐
│                    Reverse Proxy (Caddy/Traefik)              │
│                         :443 (:80 → redirect)                │
└──────┬──────────────────────┬────────────────────┬──────────┘
       │                      │                    │
       ▼                      ▼                    ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  Artier App  │    │  OnlyOffice  │    │  n8n (BYO)   │
│  Next.js     │    │  DocServer   │    │  workflow    │
│  container   │    │  container   │    │  container   │
└──────┬───────┘    └──────────────┘    └──────────────┘
       │                                        │
       ▼                                        │
┌──────────────┐    ┌──────────────┐            │
│  Media Gen   │    │  MinIO       │            │
│  Service     │    │  Object Str  │            │
│  container   │    │  container   │            │
└──────┬───────┘    └──────────────┘            │
       │                                        │
       ▼                                        ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  PostgreSQL   │    │  Redis        │    │  MCP over    │
│  container    │    │  container    │    │  HTTPS       │
└──────────────┘    └──────────────┘    └──────┬───────┘
                                               │
                                               ▼
                                      ┌──────────────┐
                                      │  n8n MCP      │
                                      │  Server       │
                                      │  (n8n v2.20+) │
                                      └──────────────┘

┌─────────────────────────────────────────────────────────────┐
│              Sandbox Computer-Use Container                  │
│        (network terisolasi, akses terbatas)                  │
└─────────────────────────────────────────────────────────────┘
```

### 12.2 Daftar Container

| # | Layanan | Image | Persist? | Auto-update? | Catatan |
|---|---------|-------|----------|--------------|---------|
| 1 | **Artier App** | Custom (Next.js) | Config volume | ✅ Ya | Container utama frontend+backend |
| 2 | **PostgreSQL** | `postgres:16` | Data volume | ❌ Pin manual | Database relasional |
| 3 | **Redis** | `redis:7` | Cache opsional | ❌ Pin manual | Cache, queue, pub/sub |
| 4 | **MinIO** | `minio/minio` | Data volume | ❌ Pin manual | Object storage untuk dokumen, media |
| 5 | **n8n** (BYO) | `n8nio/n8n` | Data volume | ❌ Pin manual | Automation workflow engine |
| 6 | **OnlyOffice** | `onlyoffice/documentserver` | Font/cache volume | ❌ Pin manual | Document server |
| 7 | **Media Gen Service** | Custom | Tidak perlu persist | ✅ Ya | Service internal generate gambar/video |
| 8 | **Sandbox Computer-Use** | Custom (Docker-in-Docker) | Tidak perlu persist | ✅ Ya | Lingkungan terisolasi |
| 9 | **Reverse Proxy** | `caddy:latest` atau `traefik` | Config volume | ✅ Ya | TLS termination, routing |

### 12.3 Quadlet (.container files)

Menggunakan **Podman + Quadlet** untuk deployment:

**Rootless user:** files di `~/.config/containers/systemd/`
**Rootful:** files di `/etc/containers/systemd/`

Contoh `artier-app.container`:
```ini
[Unit]
Description=Artier Chat App
After=network-online.target postgres.service redis.service minio.service
Wants=network-online.target

[Container]
Image=ghcr.io/artier/artier-chat:latest
ContainerName=artier-app
PublishPort=3000:3000
Volume=artier-config:/app/config
EnvironmentFile=/etc/artier/env.conf
Network=artier-internal.network

[Service]
Restart=always
TimeoutStartSec=900

[Install]
WantedBy=default.target
```

### 12.4 Networking

**Tidak semua container di satu flat network.** Kelompok network terpisah:

| Network | Berisi | Akses ke luar? |
|---------|--------|----------------|
| `artier-internal` | Artier App, PostgreSQL, Redis, MinIO, Media Gen | Ya (lewat reverse proxy) |
| `n8n-network` | n8n container | Ya (akses ke n8n MCP endpoint) |
| `onlyoffice-network` | OnlyOffice Document Server | Ya (dari Artier App frontend) |
| `sandbox-network` | Sandbox computer-use | **Tidak** (terisolasi, kecuali ke internet via proxy terbatas) |

### 12.5 Storage Volume

| Volume | Persist? | Untuk |
|--------|----------|-------|
| `postgres-data` | ✅ Ya | Data database |
| `redis-data` | ⚠️ Opsional | Cache — boleh persist tapi bisa dibangun ulang |
| `minio-data` | ✅ Ya | Dokumen, media, artifacts |
| `n8n-data` (BYO) | ✅ Ya | Workflow n8n |
| `onlyoffice-cache` | ✅ Ya | Font & cache OnlyOffice |
| `artier-config` | ✅ Ya | Config & secrets |

### 12.6 Secret Management

**Gunakan Podman secrets** — jangan environment variable polos di file `.container`:

| Secret | Untuk |
|--------|-------|
| `jwt-secret` | OnlyOffice JWT signing |
| `agnes-api-key` | Agnes AI provider (default) |
| `n8n-api-key` | BYO-n8n credential |
| `db-password` | PostgreSQL password |
| `redis-password` | Redis auth |
| `app-secret-key` | Master key enkripsi provider API keys |

### 12.7 Auto-Update Strategy

- **Aman di-auto-update:** Artier App, Media Gen Service, Sandbox (via `podman-auto-update.timer`)
- **Pin manual:** OnlyOffice Document Server, n8n, PostgreSQL, Redis, MinIO — breaking change di office suite/automation bisa disruptif

### 12.8 Single-Host vs Multi-Host

| Opsi | Keuntungan | Kerugian |
|------|------------|----------|
| **Single-host** (rekomendasi MVP) | Sederhana, semua container satu mesin, cocok self-host personal | Tidak HA, resource terbatas satu mesin |
| **Multi-host** | HA, scaling per service | Complexity tinggi, butuh orchestration (Kubernetes/Nomad) |

**Rekomendasi awal:** Single-host, Podman + Quadlet. Multi-host dicatat sebagai pertimbangan v2.

---

## 13. Fitur L: Generate Gambar & Generate Video

### 13.1 Deskripsi

Fitur generate media melekat ke **Artier Chat** (dipicu dari composer langsung) dan **dipakai ulang oleh Artier Claw** (untuk presentasi bagian F dan dokumen bagian G). Dirancang sebagai satu service internal bersama (`media-generation service`).

### 13.2 Provider Default (Gratis/Include): Agnes AI

**Agnes Image** untuk gambar, **Agnes Video** untuk video. Terintegrasi bawaan — user tidak perlu setup API key sendiri. API key Agnes AI dikelola di sisi Artier.

#### Image Generation — Agnes Image

| Parameter | Value |
|-----------|-------|
| Endpoint | `POST https://apihub.agnes-ai.com/v1/images/generations` |
| Auth | Bearer token (API key) |
| Model | Agnes Image (`agnes-image-2.1-flash` atau model lain) |
| Request | `{ model, prompt, size, output_format: "url" }` |
| Response | Synchronous — `{ data: [{ url: "..." }] }` |
| Image-to-image | Gunakan `image_input` field |

#### Video Generation — Agnes Video

| Parameter | Value |
|-----------|-------|
| Endpoint | `POST https://apihub.agnes-ai.com/v1/videos` |
| Auth | Bearer token (API key) |
| Model | Agnes Video (`agnes-video-v2.0`) |
| Request | `{ model, prompt, height, width, num_frames, frame_rate }` |
| Response | **Asynchronous** — `{ video_id: "..." }` |
| Polling | `GET https://apihub.agnes-ai.com/agnesapi?video_id=...` → `{ status, url }` |
| Image-to-video | `image_inputs: ["url1", "url2"]` — **wajib URL publik** |
| Multi-image video | `image_inputs` array |
| Keyframe animation | `keyframes` array |

### 13.3 Custom Provider untuk Generate Gambar/Video

User tetap bisa pilih provider lain lewat sistem Custom Provider (bagian C), didaftarkan sebagai:

- Provider tipe `image-gen` — misal GPT Image, Stable Diffusion via API
- Provider tipe `video-gen` — misal Seedance, Runway, model video lain

Kontrak API berbeda tiap provider — Media Generation Service wajib punya adapter untuk masing-masing.

### 13.4 Sistem Auto Image-to-URL (WAJIB)

Karena provider seperti Agnes AI mengharuskan gambar referensi berupa URL publik untuk kasus image-to-image dan image-to-video:

1. User upload/attach gambar referensi lewat composer
2. Sistem otomatis upload gambar ke **object storage** (MinIO — bagian K)
3. Generate **signed URL** dengan masa berlaku terbatas
4. URL itu yang dikirim ke API generate gambar/video — user tidak perlu tahu proses ini terjadi

**Pertimbangan Privasi:**

| Risiko | Mitigasi |
|--------|----------|
| Gambar referensi user bisa berisi data pribadi/wajah | **Auto-hapus:** File sementara di object storage dihapus otomatis setelah X waktu atau setelah task generate selesai |
| Signed URL bisa diakses selama masa berlaku | **Masa berlaku pendek:** Signed URL berlaku 1 jam atau durasi task generate (mana yang lebih pendek) |
| Provider pihak ketiga lihat gambar | Wajib disclosure: provider akan lihat gambar untuk proses generate. User harus setuju sebelum upload. |

### 13.5 Agnes AI URL Requirement — Update Riset

Berdasarkan riset dokumentasi Agnes AI:

- **Agnes Image (`output_format: "url"`)** — output berupa URL. `image_input` untuk image-to-image membutuhkan URL publik.
- **Agnes Video (`image_inputs`)** — array URL publik. **Tidak menerima upload file/base64 langsung** untuk image-to-video, multi-image video, dan keyframe animation.
- **Signed URL:** Tidak disebutkan secara eksplisit apakah signed URL diterima. Asumsi aman: signed URL dengan masa berlaku cukup (bisa diakses dalam durasi task generate) seharusnya berfungsi. Jika tidak, object storage harus serve file sebagai publik-readable untuk durasi terbatas.

**Rekomendasi:** Implementasi auto-upload ke object storage dengan signed URL. Jika provider tidak menerima signed URL, fallback ke publik-url dengan akses terkontrol (IP whitelist + auto-hapus setelah task selesai).

### 13.6 Media Generation Service API Internal

```typescript
interface MediaGenService {
  // Generate gambar (sync untuk sebagian besar provider)
  generateImage(params: {
    prompt: string;
    model?: string;
    size?: string;
    referenceImage?: File | URL; // auto-upload ke object storage
    providerId?: string; // optional, default Agnes AI
  }): Promise<{ url: string; format: string }>;

  // Generate video (async — butuh polling)
  generateVideo(params: {
    prompt: string;
    model?: string;
    dimensions?: { width: number; height: number };
    frames?: number;
    frameRate?: number;
    referenceImages?: (File | URL)[]; // auto-upload
    keyframes?: any[];
    providerId?: string;
  }): Promise<{ taskId: string; pollStatus: () => Promise<VideoResult> }>;

  // Convert uploaded file to accessible URL (auto image-to-URL)
  uploadToObjectStorage(file: File): Promise<{
    url: string;         // signed URL
    cleanup: () => void; // hapus setelah selesai
  }>;
}
```

---

## 14. Riset Referensi Arsitektur — Ringkasan

| Referensi | Status Riset | Key Findings |
|-----------|-------------|--------------|
| **OpenClaw** | Referensi konseptual | Arsitektur gateway tunggal untuk multiplex WebSocket + HTTP. MIT license (TypeScript). Konsep tool dispatch, session lifecycle, channel routing. Skill system modular. Proactive heartbeat mechanism. Build gateway sendiri yang lebih ringan. |
| **Hermes Agent** | ✅ Terkonfirmasi | Tiga lapis memori (session context → persistent facts → procedural skills). Self-improving = learning loop level aplikasi (bukan training model). Write-approval gate. Skills sebagai procedural memory (SKILL.md). Facts di MEMORY.md / USER.md. |
| **n8n MCP Server** | ✅ Terkonfirmasi | Instance-level: n8n v2.20.0+. Tools: workflow management, execution, credential, builder, data tables. Auth: Bearer token. Endpoint: `/mcp-server/http`. Tersedia di Community Edition self-hosted. |
| **OnlyOffice** | ✅ Terkonfirmasi | `DocsAPI.DocEditor()` untuk embed. JWT token wajib. Konfigurasi via environment variables (`DOC_SERVER_HOST`, `JWT_SECRET`, `JWT_HEADER`). Document URL harus accessible dari server. |
| **Podman + Quadlet** | ✅ Terkonfirmasi | Files `.container` di `~/.config/containers/systemd/` (rootless). Systemd manage lifecycle. Section: `[Unit]`, `[Container]`, `[Service]`, `[Install]`. Network/Volume terpisah sebagai `.network`/`.volume` files. |
| **Agnes AI** | ✅ Terkonfirmasi | Image: `POST /v1/images/generations` (sync). Video: `POST /v1/videos` (async → polling). Image-to-video wajib URL publik. Model: agnes-image-2.1-flash, agnes-video-v2.0. |
| **Computer Use** | Pola keamanan | Sandbox wajib. Approval per-sesi. Vision + koordinat aksi. Degradasi graceful jika provider tidak mendukung. |

---

## 15. Keputusan Arsitektur — Ringkasan

| Keputusan | Pilihan | Status |
|-----------|---------|--------|
| Gateway agent | Build custom (terinspirasi OpenClaw) | Rekomendasi |
| n8n integration | BYO-n8n (user self-host) | Rekomendasi |
| Deployment | Single-host, Podman + Quadlet | Rekomendasi |
| Presentation format | reveal.js (web artifact) | Rekomendasi |
| Database ORM | Prisma (MVP) | Rekomendasi |
| Frontend framework | Next.js + Tailwind + shadcn/ui | WAJIB (sesuai arahan) |
| Object storage | MinIO (self-hosted) | Rekomendasi |
| Provider image/video default | Agnes AI (gratis/include) | Keputusan |
| Media generation service | Service internal bersama (Chat + Claw) | Keputusan |
| Auto image-to-URL | Object storage + signed URL | WAJIB |

Lihat `docs/OPEN_DECISIONS.md` untuk daftar keputusan yang perlu konfirmasi.
