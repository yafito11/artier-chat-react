# Open Decisions — Artier Chat PRD

Daftar keputusan arsitektur yang perlu dikonfirmasi. Tiap keputusan punya trade-off jelas — pilih satu atau usul alternatif.

---

## C1. Provider Profile Types

**Pertanyaan:** Apakah provider profile dipisah berdasarkan tipe (`chat`, `agent`, `image-gen`, `video-gen`) dalam satu sistem, atau cukup satu profile per endpoint yang dipakai untuk semua kebutuhan?

**Implikasi:**
- **Multi-type:** User bisa assign model berbeda per modul (GPT-4 untuk chat, Claude Opus untuk agent, Agnes Image untuk gambar). Tapi lebih kompleks di UI.
- **Single-type:** Satu provider per endpoint, dipakai semua modul. Sederhana tapi kurang fleksibel.

**Rekomendasi PRD:** Multi-type, karena Agnes AI default untuk image/video beda provider dari chat/agent.

---

## C2. Enkripsi API Key

**Pertanyaan:** Master key enkripsi provider API keys — simpan di environment variable (Vault/secret file) atau gunakan Podman secrets?

**Konteks:** API key harus dienkripsi sebelum disimpan di database. Master key untuk enkripsi/dekripsi perlu disimpan di tempat yang aman.

**Rekomendasi PRD:** Environment variable `APP_SECRET_KEY` yang dibaca dari Podman secret (di production) atau `.env.local` (development).

---

## E1. BYO-n8n vs Managed n8n

**Pertanyaan:** Untuk Automation Builder (integrasi n8n), apakah user WAJIB self-host n8n sendiri (BYO-n8n) atau Artier menyediakan instance n8n terkelola?

**Trade-off:**
| Opsi | Keuntungan | Kerugian |
|------|------------|----------|
| **BYO-n8n** (rekomendasi) | Privasi data tetap di infra user; tidak ada biaya operasional untuk Artier; sesuai filosofi BYOK | User harus setup n8n sendiri; friction onboarding |
| **Managed n8n** | Zero setup; versi terkontrol; bisa bundled sebagai container yang auto-deploy | Biaya operasional; data lewat server Artier; tanggung jawab uptime |

**Rekomendasi PRD:** BYO-n8n sebagai default.

---

## E2. Automation Template — Skill Type atau Entity Terpisah?

**Pertanyaan:** Automation template (referensi workflow n8n) disimpan sebagai tipe skill khusus (`skill_type: automation_template`) di skill library, atau sebagai entity terpisah dengan relasi ke skill?

**Rekomendasi PRD:** Skill type khusus di skill library, dengan field tambahan `n8n_workflow_id`, `trigger_type`, `parameters_schema`.

---

## F1. Format Presentasi Web-Native

**Pertanyaan:** Format output standar untuk presentasi web-native?

**Rekomendasi PRD:** reveal.js — ringan, no build step, satu HTML file, cocok untuk artifact embed. Slidev terlalu berat (Vite-based).

**Setuju dengan reveal.js, atau ada preferensi lain?**

---

## H1. Computer Use — Requirement Provider Minimum

**Pertanyaan:** Model/provider apa yang kita anggap sebagai minimum requirement untuk fitur computer use?

**Konteks:** Computer use butuh vision + koordinat aksi terstruktur. Tidak semua provider mendukung. Perlu definisi jelas kapan fitur ini aktif vs nonaktif.

**Rekomendasi PRD:** Fitur nonaktif dengan pesan error jelas jika provider tidak mendukung vision + structured action output. Daftar provider yang mendukung akan diperbarui seiring waktu.

---

## H2. Computer Use — Approval Level

**Pertanyaan:** Approval di level apa untuk computer use?

| Level | Keamanan | Friction |
|-------|----------|----------|
| **Per-sesi** (rekomendasi) | User approve sekali saat sesi dimulai | Rendah |
| **Per-aksi** | User approve tiap aksi (klik/submit/form) | Tinggi |
| **Hybrid** | Approve per-sesi, tapi aksi ireversibel minta approve ulang | Sedang |

**Rekomendasi PRD:** Hybrid — approve per-sesi, tapi aksi ireversibel (submit form, kirim data) minta approve ulang.

---

## J1. Backend Architecture

**Pertanyaan:** Backend untuk MVP — Next.js API routes atau backend terpisah (Express/Fastify)?

| Opsi | Keuntungan | Kerugian |
|------|------------|----------|
| **Next.js API routes** | Satu codebase, deploy sederhana, cukup untuk MVP | WebSocket scaling lebih sulit; batasan serverless |
| **Express/Fastify terpisah** | WebSocket lebih fleksibel, scaling per-service, arsitektur lebih matang | Dua codebase, deploy lebih kompleks |

**Rekomendasi PRD:** Next.js API routes untuk MVP. Pisah ke Express/Fastify di v2 kalau WebSocket scaling jadi issue.

---

## J2. Database ORM

**Pertanyaan:** Prisma atau Drizzle untuk ORM?

**Rekomendasi PRD:** Prisma untuk MVP (mature, DX lebih baik, migration auto).

---

## K1. Single-Host vs Multi-Host Deployment

**Pertanyaan:** Target deployment awal single-host atau multi-host?

**Rekomendasi PRD:** Single-host dulu (Podman + Quadlet). Multi-host untuk v2.

---

## K2. Reverse Proxy

**Pertanyaan:** Caddy atau Traefik untuk reverse proxy?

| Opsi | Keuntungan |
|------|------------|
| **Caddy** | Auto TLS, konfigurasi sederhana (`Caddyfile`), ringan |
| **Traefik** | Lebih powerful untuk Kubernetes/microservices, service discovery otomatis |

**Rekomendasi PRD:** Caddy untuk single-host deployment (sederhana, auto TLS). Traefik opsional untuk multi-host v2.

---

## K3. Container Auto-Update Strategy

**Pertanyaan:** Apakah container yang "pin manual" (OnlyOffice, n8n, PostgreSQL, Redis, MinIO) tetap di-pin ke versi spesifik, atau di-update periodik dengan pengujian?

**Rekomendasi PRD:** Pin manual dengan notifikasi versi baru lewat dashboard Artier. User decide kapan update.

---

## L1. Signed URL vs Public URL untuk Auto Image-to-URL

**Pertanyaan:** Provider Agnes AI — apakah signed URL dengan masa berlaku terbatas diterima, atau wajib URL publik permanen?

**Konteks:** Dokumentasi Agnes AI tidak menyebut signed URL secara eksplisit. Jika signed URL tidak diterima, perlu fallback publik URL dengan akses terkontrol.

**Rekomendasi PRD:** Implementasi signed URL dulu. Jika gagal, fallback publik URL dengan IP whitelist + auto-hapus.

---

## L2. Retensi File Upload (Auto Image-to-URL)

**Pertanyaan:** Berapa lama file upload user (gambar referensi) disimpan di object storage sebelum auto-hapus?

| Opsi | Privasi | Kenyamanan |
|------|---------|------------|
| **Hapus setelah task selesai** | Maksimal | Tidak bisa re-use untuk task lain |
| **1 jam** | Baik | Cukup untuk polling video |
| **24 jam** | Sedang | Bisa re-use dalam sesi yang sama |
| **Sampai user hapus manual** | Rendah | User kontrol penuh |

**Rekomendasi PRD:** Hapus 1 jam setelah task selesai (polling video biasanya selesai dalam 5-30 menit). User bisa "pin" file kalau mau simpan lebih lama.

---

## L3. Provider Image/Video Default — Agnes AI vs Opsi Lain

**Pertanyaan:** Apakah Agnes AI tetap sebagai provider default gambar/video (gratis/include), atau perlu alternatif cadangan?

**Konteks:** Agnes AI gratis tapi mungkin tidak selalu tersedia/stabil. Alternatif: integrasi langsung ke Stable Diffusion API atau provider gratis lain.

**Rekomendasi PRD:** Agnes AI sebagai default. Catat di roadmap untuk dukungan multiple default provider.

---

## L4. UI Generate Media — Tempat Pilih Provider

**Pertanyaan:** Di level mana user memilih provider generate media?

| Level | UX |
|-------|-----|
| **Di composer chat** | Dropdown/picker tiap kali mau generate |
| **Di settings (default provider)** | Pilih sekali, dipakai terus. Tapi bisa ganti per-task lewat prompt |
| **Smart auto-pick** | Sistem pilih provider terbaik berdasarkan task (gambar vs video, gratis vs kustom) |

**Rekomendasi PRD:** Settings default provider + opsi override per-task lewat prompt. Smart auto-pick sebagai enhancement v2.

---

## Ringkasan Prioritas Konfirmasi

**Butuh konfirmasi sebelum proceed ke desain UI:**
1. E1 — BYO-n8n vs Managed n8n
2. F1 — reveal.js untuk presentasi
3. H2 — Approval level computer use (hybrid vs per-sesi vs per-aksi)
4. J1 — Backend: Next.js API routes vs Express/Fastify
5. L4 — UI level pemilihan provider media

**Bisa didefer (tidak blokir desain):**
C1, C2, E2, H1, J2, K1, K2, K3, L1, L2, L3
