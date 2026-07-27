# PROMPT: PLANNING — Pecah PRD Artier Chat Jadi Task Breakdown Otomatis

Tempel prompt ini ke Claude Code di root project. Pastikan file PRD kamu
ada di project (misal `docs/PRD.md`, hasil sesi `PROMPT_RISET_PRD_ARTIER_CHAT.md`)
dan folder `ui_design/` sudah berisi hasil sesi `PROMPT_CLAUDE_DESIGN_UI_ARTIER_CHAT.md`
— sesuaikan path di poin 1 kalau beda.

---

Kamu bertindak sebagai TECHNICAL PLANNER, bukan sebagai coder. Tugasmu HANYA
merencanakan, JANGAN menulis atau mengedit kode implementasi apapun di
sesi ini.

## Langkah kerja

1. Baca PRD di `docs/PRD.md` (kalau ada beberapa file PRD/spec lain di
   `docs/`, baca juga semuanya, termasuk `docs/OPEN_DECISIONS.md` — kalau
   masih ada keputusan yang belum saya jawab di sana, JANGAN dianggap
   sudah beres, tandai task yang terdampak sebagai `blocked` dan catat
   ulang di `docs/tasks/OPEN_QUESTIONS.md`).
2. Untuk setiap library/framework/SDK/service eksternal utama yang
   disebut di PRD, gunakan MCP tool **context7** untuk mengecek
   dokumentasi dan versi terbaru sebelum menuliskan task apapun yang
   menyentuh itu. Jangan mengandalkan pengetahuan lama — untuk proyek ini
   khususnya cek ulang, karena semuanya bergerak cepat:
   - Next.js, Tailwind CSS, shadcn/ui
   - n8n (khususnya versi minimum yang mendukung native MCP server)
   - OnlyOffice Document Server (versi image, JavaScript API terbaru)
   - Podman + Quadlet (syntax `.container`/`.network`/`.volume` terbaru)
   - SDK/endpoint Agnes AI (Agnes Image, Agnes Video — parameter request/
     response terbaru, karena API generation model ini sering ganti versi)
   - Library orkestrasi realtime (WebSocket/SSE) dan ORM/DB yang dipilih
     PRD bagian J
   Catat versi yang dipakai di `docs/ARCHITECTURE.md` (poin 3 di bawah).
3. Pahami seluruh fitur PRD (bagian A-L), lalu pecah menjadi task-task
   kecil dengan aturan:
   - Satu task = bisa dikerjakan tuntas dalam satu sesi coding agent
     (idealnya 1 file utama atau 1 modul kecil, bukan lintas banyak file).
   - Task **logic/engine** (non-UI), task **UI**, dan task
     **integration/infra** (koneksi ke n8n, OnlyOffice, Agnes AI, setup
     container Podman) HARUS dipisah tegas, tidak boleh digabung dalam
     satu task.
   - Task yang menyentuh **Artier Chat** dan task yang menyentuh **Artier
     Claw** dipisah jadi kelompok berbeda di `INDEX.md` (kolom "Modul"),
     kecuali task yang memang eksplisit shared-infra (provider system,
     media-generation service, dsb — tandai `Modul: shared`).
   - Urutkan berdasarkan dependency: fondasi/interface & infra container
     dulu, baru implementasi logic, baru UI, baru integrasi eksternal
     (n8n/OnlyOffice/Agnes AI/computer-use), baru deployment akhir.
   - Tiap task harus independen sejauh mungkin — kalau task B butuh task A
     selesai dulu, catat sebagai dependency eksplisit, jangan buat task
     campur aduk.
4. Buat/perbarui file-file berikut di project (buat foldernya kalau belum
   ada):

   **`docs/ARCHITECTURE.md`**
   Ringkasan arsitektur: modul-modul utama (Artier Chat, Artier Claw,
   shared services: provider system, skill/agent library, media-generation
   service), kontrak interface penting antar modul, pola yang dipakai
   (mis. layanan mana yang jadi MCP client ke n8n, alur auto image-to-URL,
   alur AI-assisted OnlyOffice editing). Maksimal ~1-2 halaman, padat,
   tanpa basa-basi. Ini akan dibaca ulang di setiap sesi eksekusi task.
   Sertakan juga:
   - Daftar versi library/SDK/service utama yang dikonfirmasi lewat
     context7 (nama → versi → tanggal dicek).
   - Diagram/daftar container Podman (nama service, image, port internal,
     dependency antar container) merangkum keputusan deployment di PRD
     bagian K.

   **`docs/tasks/INDEX.md`**
   Tabel semua task: `ID | Judul | Modul (chat/claw/shared) | Kategori
   (logic/ui/integration/infra) | Status (belum-mulai) | Dependency`. Ini
   jadi peta keseluruhan project.

   **`docs/tasks/T-XXX_judul-singkat.md`** (satu file per task, gunakan
   format di bawah PERSIS)

   ```markdown
   # T-XXX: Judul Singkat Task

   **Status:** belum-mulai
   **Modul:** chat | claw | shared
   **Kategori:** logic | ui | integration | infra
   **Dependency:** T-YYY (atau: tidak ada)
   **Library/versi terkait:** nama-library@versi (dicek via context7, atau
   "tidak ada" kalau task ini tidak menyentuh library/service eksternal)
   **Referensi desain:** nama file di folder `ui_design/` yang jadi acuan
   (HTML/CSS/JS terkait), sesuai section "UI Source of Truth" di
   docs/PRD.md, atau "tidak ada" kalau task ini kategori logic/infra murni
   tanpa UI

   ## Deskripsi
   1-3 kalimat, spesifik: apa yang dibuat/diubah dan kenapa.

   ## File yang boleh disentuh
   - path/to/file1.ts
   - path/to/file2.ts

   ## Definisi Selesai
   - [ ] Kriteria objektif 1 (contoh: "compile tanpa error")
   - [ ] Kriteria objektif 2 (contoh: "unit test XyzTest lulus semua")
   - [ ] Kriteria objektif 3 (contoh: "screenshot/visual regression cocok
     referensi ui_design/")

   ## Catatan Tambahan
   (opsional: batasan khusus, hal yang harus dihindari)
   ```

## Kelompok task yang WAJIB ada (minimal, boleh dipecah lebih detail)

Supaya tidak ada fitur PRD yang terlewat, pastikan task breakdown mencakup
minimal kelompok berikut (masing-masing dipecah jadi beberapa task kecil
sesuai aturan di atas, jangan dibuat satu task raksasa):

- **Infra dasar**: struktur monorepo TypeScript, setup Next.js+Tailwind+
  shadcn/ui, setup database, setup realtime layer.
- **Provider system (shared)**: skema provider profile (chat/agent/
  image-gen/video-gen), enkripsi API key, adapter OpenAI-compatible &
  Anthropic-compatible.
- **Artier Chat core**: chat CRUD, streaming, Projects, Artifacts,
  composer (termasuk attachment gambar).
- **Media generation (shared)**: adapter Agnes AI (image+video), sistem
  auto image-to-URL + object storage, adapter Custom Provider untuk
  image-gen/video-gen, widget hasil generate di chat.
- **Artier Claw core**: gateway/runtime ala OpenClaw, dynamic role
  assignment, skill/agent library, dialog konfirmasi skill baru.
- **Integrasi n8n**: MCP client ke n8n, alur buat Automation Template,
  penyimpanan referensi workflow di skill library.
- **Presentasi Web**: generator slide web-native, alur tanya referensi
  gambar/video, penyimpanan sebagai artifact yang bisa diedit ulang.
- **Integrasi OnlyOffice**: embed editor, JWT signing, alur AI-assisted
  editing lewat API dokumen, penyimpanan file ke object storage.
- **Computer use**: sandbox eksekusi, siklus screenshot-aksi, approval
  flow, degrade gracefully kalau provider tidak mendukung.
- **Deployment**: Quadlet unit per container (app, n8n, OnlyOffice, DB,
  cache/queue, sandbox computer-use, object storage, reverse proxy),
  strategi secret, strategi auto-update.

## Batasan keras di sesi ini
- JANGAN menulis kode implementasi apapun (kecuali file .md perencanaan di
  atas).
- JANGAN membuat task yang scope-nya lebih dari satu file/modul kecil kalau
  bisa dipecah lebih kecil lagi.
- JANGAN gabungkan logic, UI, dan integration/infra dalam satu task.
- Untuk task berkategori `ui`, field "Referensi desain" WAJIB diisi dengan
  nama file spesifik di folder `ui_design/` (bukan "tidak ada" dan bukan
  cuma nama layar umum). Kalau file acuan untuk layar tersebut belum
  tersedia, catat sebagai blocker di `docs/tasks/OPEN_QUESTIONS.md`, jangan
  membuat task UI tanpa acuan yang jelas.
- JANGAN menuliskan task yang menyebut versi/API library/service eksternal
  tanpa mengecek dulu lewat context7 — jangan mengandalkan ingatan/
  training data soal versi terbaru, terutama untuk n8n MCP, OnlyOffice API,
  dan Agnes AI yang cepat berubah.
- Kalau ada bagian PRD yang ambigu/kurang jelas untuk dipecah jadi task
  (termasuk keputusan yang masih terbuka di `docs/OPEN_DECISIONS.md`),
  tulis pertanyaannya di `docs/tasks/OPEN_QUESTIONS.md`, jangan berasumsi
  sendiri.

## Output akhir sesi ini
Tampilkan ringkasan: jumlah total task, berapa per Modul (chat/claw/
shared) dan per Kategori (logic/ui/integration/infra), serta urutan
pengerjaan yang direkomendasikan (list ID saja).
