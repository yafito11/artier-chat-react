# PROMPT: RISET & SUSUN PRD — Artier Chat (AI Chat + Artier Claw Agentic Platform)

Tempel prompt ini ke Claude Code / sesi riset terpisah SEBELUM masuk ke
`PROMPT_PLANNING_ARTIER_CHAT.md`. Tujuannya membuat/memperkaya `docs/PRD.md`
dengan spesifikasi fitur yang jelas, berdasarkan referensi arsitektur nyata
dari OpenClaw, Hermes Agent, n8n, OnlyOffice, dan pola computer-use. Sesi
ini juga HANYA merencanakan, JANGAN menulis kode implementasi.

Dokumen ini berpasangan dengan `PROMPT_CLAUDE_DESIGN_UI_ARTIER_CHAT.md`
(referensi visual, gaya ChatGPT + composer, Tailwind/shadcn) dan
`PROMPT_PLANNING_ARTIER_CHAT.md` (pemecahan jadi task breakdown). PRD hasil
sesi ini menjadi acuan fitur untuk sesi desain, dan folder `ui_design/`
hasil sesi desain jadi acuan "UI Source of Truth" untuk sesi planning.

---

Kamu bertindak sebagai product architect. Saya sedang membangun **Artier
Chat** — aplikasi AI dengan dua modul utama dalam satu dashboard:

1. **Artier Chat** — pengalaman chat AI konvensional (gaya modern ala
   ChatGPT, detail visual di file desain terpisah).
2. **Artier Claw** — modul agentic terpisah, dibangun di atas fondasi
   arsitektur **OpenClaw**, dengan pola kerja dinamis ala **Hermes Agent**:
   agent menentukan sendiri "peran"-nya berdasarkan prompt user, menjalankan
   skill yang relevan secara otomatis, dan bisa membuat skill baru kalau
   belum ada (dengan konfirmasi user dulu). Artier Claw juga menjadi rumah
   untuk kapabilitas kerja nyata: automation builder (n8n), pembuatan
   presentasi berbasis web, integrasi dokumen kantor (OnlyOffice), dan
   computer use.

Chat dan Agentic AI harus dipisah tegas secara arsitektur maupun UX — bukan
satu chat window yang "kadang jadi agent", tapi dua ruang kerja berbeda
yang saling terhubung lewat provider config dan skill/agent library yang
sama.

## Referensi arsitektur yang harus jadi acuan

1. **OpenClaw** — agent runtime open-source (MIT License, TypeScript/Swift),
   arsitektur gateway tunggal yang memultipleks WebSocket + HTTP, mengelola
   session lifecycle, tool dispatch, channel routing, dan agent
   orchestration. Reasoning loop multi-turn, model-agnostic lewat provider
   adapter. Skill system modular (dipaketkan, diinstall lewat registry,
   didaftarkan ke workspace). Konfigurasi agent berbasis file markdown per
   aspek (persona, instruksi, tool convention, profil user) — pola ini
   relevan untuk format internal skill/agent definition Artier Claw.
   Punya proactive "heartbeat" mechanism untuk kerja terjadwal tanpa
   dipicu manual.

2. **Hermes Agent (Nous Research)** — agent open-source dengan learning
   loop bawaan. PENTING, tulis akurat di PRD: **"self-improving" di sini
   BUKAN retraining/fine-tuning bobot model.** Ini learning loop level
   aplikasi: kerjakan tugas → deteksi prosedur/preferensi/fakta reusable →
   simpan sebagai memory/skill/file → muat ulang di sesi berikutnya →
   eksekusi berikutnya lebih baik. Tiga lapis memori: session context,
   persistent facts, procedural skills. Provider fleksibel (OpenRouter,
   Anthropic, OpenAI, custom endpoint) — pola BYOK yang ditiru di Artier
   Claw.

3. **n8n — native MCP server (instance-level)** — sejak rilis Public
   Preview (April 2026), n8n menyediakan MCP server di level instance
   (bukan cuma per-workflow "MCP Server Trigger" node) yang memungkinkan
   klien MCP mana pun (termasuk agent custom seperti Artier Claw) untuk
   membuat, membaca, mengubah, dan men-trigger workflow langsung di
   instance n8n user lewat percakapan natural language — tanpa perlu
   copy-paste JSON manual. ADA JUGA jalur terpisah: n8n **MCP Client Tool
   node** yang membiarkan workflow n8n memanggil MCP server eksternal
   sebagai tool. Kedua arah ini harus dibedakan jelas di PRD:
   - Arah 1 (Artier Claw → n8n): Artier Claw sebagai MCP client memanggil
     MCP server n8n untuk **authoring** — ini yang dipakai fitur "buat
     Automation Template".
   - Arah 2 (n8n → Artier Claw, opsional/v2): workflow n8n memanggil balik
     Artier Claw/skill tertentu sebagai tool lewat MCP Client Tool node.
   Riset ulang versi n8n minimum yang mendukung native MCP server
   (dokumentasi menyebut availability di Cloud, Enterprise, dan
   self-hosted Community Edition mulai versi tertentu) karena ini fitur
   yang masih Public Preview dan cepat berubah.

4. **OnlyOffice Document Server** — office suite self-hosted (Docker image
   resmi `onlyoffice/documentserver`), mendukung docx/xlsx/pptx/pdf/odt/dll,
   collaborative editing real-time. Integrasi ke aplikasi pihak ketiga
   lewat: (a) API JavaScript resmi (`api.js` dimuat dari Document Server,
   lalu dikendalikan lewat `docEditor` object di frontend), atau (b)
   protokol WOPI untuk skenario yang lebih standar lintas office suite.
   Setiap request editor harus ditandatangani pakai JWT token supaya
   parameter (URL dokumen, hak akses, dst) tidak bisa dipalsukan dari
   client. Document Server idealnya jalan sebagai container terpisah dari
   aplikasi utama (punya kebutuhan resource sendiri: minimal figure resmi
   ~4GB RAM, 2 core, dan storage untuk font/cache).

5. **Pola Computer Use (acuan dari Anthropic Computer Use tool & praktik
   sejenis)** — pola arsitektur yang harus ditiru, BUKAN dependensi hard ke
   satu vendor: siklus screenshot → model menentukan aksi (klik/ketik/
   scroll dengan koordinat) → aksi dieksekusi di lingkungan yang
   dikontrol → screenshot baru dikirim balik ke model, diulang sampai
   tugas selesai. Prinsip keamanan yang WAJIB diadopsi:
   - Eksekusi HARUS di lingkungan tersandbox (VM/container terisolasi),
     bukan langsung di device/OS milik user, supaya kegagalan/aksi tak
     terduga tidak berdampak ke sistem nyata.
   - Approval per-aksi atau minimal per-sesi yang jelas ke user sebelum
     agent boleh mulai mengontrol lingkungan tersebut.
   - Karena Artier Claw bersifat BYOK/custom provider, catat sebagai
     keputusan terbuka: tidak semua model/provider punya kapabilitas
     "vision + koordinat aksi" yang sekuat model computer-use-capable
     tertentu — PRD harus mendefinisikan bagaimana fitur ini
     degrade gracefully (nonaktif/warning) kalau provider yang dipilih
     user tidak mendukungnya.

6. **Agnes AI (Sapiens AI)** — platform generation API GRATIS untuk teks,
   gambar, dan video (endpoint OpenAI-compatible), model relevan: Agnes
   Image (text-to-image, image-to-image) dan Agnes Video (text-to-video,
   image-to-video, multi-image, keyframe animation). PENTING, catat presisi
   di PRD karena ini menentukan desain sistem:
   - Alur video bersifat **asynchronous** (create task → poll/retrieve
     lewat `video_id`/`task_id`), bukan response langsung.
   - **Image-to-video, multi-image video, dan keyframe animation
     mewajibkan gambar referensi berupa URL publik yang bisa diakses** —
     API-nya TIDAK menerima upload file/base64 langsung untuk kasus ini.
     Ini kenapa Artier Chat butuh sistem "auto image-to-URL" (lihat
     bagian L) supaya gambar yang di-upload/di-attach user oleh sistem
     otomatis dikonversi jadi URL publik sebelum dikirim ke Agnes AI.
   - Agnes AI ini yang jadi provider generate gambar/video BAWAAN untuk
     versi gratis/include Artier Chat — tapi WAJIB tetap bisa diganti user
     ke Custom Provider lain (bagian C) seperti GPT Image atau model video
     lain (mis. keluarga Seedance), karena provider lain punya
     kontrak API yang beda (sebagian terima base64/upload langsung, tidak
     semua butuh URL publik) — sistem auto image-to-URL sebaiknya tetap
     jalan secara umum (aman dipakai ke provider mana pun yang butuh URL),
     bukan dependency yang hardcode ke Agnes AI saja.

7. **Podman + Quadlet** — pendekatan deployment container modern
   (2026) yang direkomendasikan untuk arsitektur multi-container ini:
   daemonless, rootless by default, tiap service didefinisikan sebagai
   file `.container` (Quadlet) yang di-generate jadi unit systemd —
   menggantikan `podman generate systemd` yang sudah dianggap usang.
   Systemd yang menangani start-on-boot, restart-on-crash, dan logging ke
   journald. Auto-update image lewat `podman-auto-update.timer` bawaan.
   Riset detail syntax Quadlet terbaru (format `.container`, `.network`,
   `.volume`, `.pod`) karena ini API yang berubah tiap rilis Podman.

## Yang harus dianalisis dan dituliskan ke PRD

Untuk tiap bagian di bawah, riset dulu (web search kalau perlu update
terbaru dari OpenClaw/Hermes/n8n/OnlyOffice/Podman) sebelum menuliskan
spesifikasi final, jangan asumsi dari ingatan lama — semua proyek
referensi ini berkembang cepat.

### A. Artier Chat (modul percakapan)
- Chat murni conversational — TIDAK menjalankan tool/skill/agent apapun di
  luar percakapan biasa (streaming jawaban, artifact rendering, riwayat).
  Semua kebutuhan agentic diarahkan eksplisit oleh user ke modul Artier
  Claw.
- Riset pola streaming response dan rendering artifact (code block dengan
  preview, canvas/markdown render, preview HTML) yang umum dipakai di
  produk chat AI modern.
- Detail visual/navigasi (sidebar, composer, dst) mengikuti
  `PROMPT_CLAUDE_DESIGN_UI_ARTIER_CHAT.md` — sesi ini cukup mendefinisikan
  fitur/perilaku, bukan detail visual.

### B. Artier Claw (modul agentic — fondasi OpenClaw)
- Arsitektur runtime mengikuti pola OpenClaw: gateway proses tunggal,
  reasoning loop multi-turn, tool dispatch, model-agnostic lewat adapter
  provider yang sama dengan sistem Custom Provider (lihat bagian C).
- Dynamic role assignment ala Hermes: saat user kasih prompt kerja, Artier
  Claw menentukan peran (persona) yang cocok, cek skill yang dibutuhkan di
  library, jalankan kalau sudah ada, atau **wajib minta konfirmasi user
  dulu** kalau perlu membuat skill baru (preview: nama skill, apa yang akan
  dilakukan, tombol approve/reject). Setelah berhasil, tawarkan simpan
  sebagai Agent permanen untuk dipakai ulang.
- Format definisi persona/skill: adopsi pola file config OpenClaw
  (markdown per-aspek) tapi disimpan terstruktur di database.

### C. Sistem Custom Provider (BYOK)
- User isi Base URL, API Key, nama model — minimal dua mode kompatibilitas:
  **OpenAI-compatible** dan **Anthropic-compatible**.
- Satu sistem provider dipakai bersama Artier Chat & Artier Claw, tapi
  boleh di-assign berbeda per modul/per Agent (misal: Agent computer-use
  butuh model dengan kapabilitas vision+koordinat yang memadai, dicatat
  sebagai requirement provider per fitur — lihat bagian G).
- Multi-profile provider, switch cepat, API key terenkripsi (jangan pernah
  log plain text).

### D. Skill & Agent Library (persistence)
- Skill dan Agent (persona+skill+config) tersimpan sebagai entitas yang
  bisa dilihat, diedit manual, diduplikasi, dinonaktifkan, dihapus.
- Adopsi pola tiga lapis memori Hermes untuk skema data internal.
- Tulis jujur: fitur "belajar dari pengalaman" adalah learning loop level
  aplikasi (skill/memory disimpan & dipakai ulang), BUKAN training model.
- Skill library ini juga jadi tempat penyimpanan **Automation Template**
  n8n (bagian E) — definisikan apakah Automation Template adalah tipe
  skill khusus (`skill_type: automation_template`) yang menyimpan
  referensi ke `workflow_id` n8n, bukan skill generik biasa.

### E. Automation Builder — Integrasi n8n via MCP
- Artier Claw terhubung ke instance n8n milik user (self-hosted, alamat
  dikonfigurasi user, bukan hardcode ke satu instance n8n Artier) lewat
  **native MCP server n8n** (lihat referensi arsitektur poin 3).
- Alur fitur "buat Automation Template": user deskripsikan otomatisasi
  yang diinginkan (natural language) → Artier Claw memanggil MCP tool n8n
  untuk membuat/mengubah workflow di instance n8n user → hasilnya
  ditampilkan sebagai preview (ringkasan node & alur, bukan JSON mentah)
  → user approve → workflow tersimpan di n8n DAN referensinya disimpan
  sebagai entitas Automation Template di skill library Artier (bagian D)
  supaya bisa dipanggil ulang dari chat/agent run berikutnya.
- Tuliskan sebagai keputusan terbuka: apakah Artier Chat menyediakan
  instance n8n terkelola (managed, disiapkan otomatis) sebagai default,
  atau user WAJIB self-host n8n sendiri dan tinggal masukkan URL+API
  credential ke Artier Claw (pola BYO-n8n, konsisten dengan filosofi
  BYOK). Rekomendasi awal: BYO-n8n sebagai default (self-hosted, container
  terpisah — lihat bagian K), sesuai filosofi "client tipis, bukan proxy
  tertutup" yang sudah dianut Artier di modul lain.
- Keamanan: kredensial API n8n disimpan terenkripsi, sama seperti provider
  AI di bagian C.

### F. Presentasi Berbasis Web
- Artier Claw bisa membuat presentasi sebagai **artifact web-native**
  (HTML/CSS/JS slide deck yang dirender langsung di browser/app, bukan
  file .pptx sebagai bentuk utama) — riset pustaka slide-deck web yang
  matang untuk dijadikan format output standar (misal reveal.js atau
  Slidev-style struktur slide markdown-ke-HTML), lalu tuliskan mana yang
  paling ringan untuk dirender sebagai artifact di dalam Artier Chat/Claw
  tanpa dependency build-step berat di sisi client.
- Presentasi tersimpan sebagai artifact yang bisa dibuka ulang, diedit
  ulang lewat prompt lanjutan ("ubah slide 3 jadi..."), dan (opsional,
  tandai v2) diekspor ke .pptx lewat jalur konversi terpisah kalau user
  butuh file native untuk dibuka di PowerPoint/OnlyOffice Presentation.
- Bedakan tegas dari bagian G (OnlyOffice): ini presentasi web-native
  sebagai output utama Artier Claw sendiri, bukan editor dokumen
  office-suite lengkap.
- **Alur referensi gambar/video saat membuat presentasi**: sebelum mulai
  generate slide, Artier Claw WAJIB menanyakan ke user apakah presentasi
  ini butuh referensi gambar/video pendukung (mis. hero image tiap slide,
  ilustrasi konsep, video singkat). Kalau user pilih "ya", tampilkan
  pilihan provider generate gambar/video (bukan auto pakai satu provider
  diam-diam): provider bawaan (Agnes AI, gratis/include — lihat bagian L)
  atau Custom Provider lain yang sudah di-setup user di bagian C (mis. GPT
  Image, model video lain). Kalau user pilih "tidak", lanjut generate
  slide tanpa langkah generate media tambahan.
- Presentasi PPTX native (via OnlyOffice, bukan web-artifact) di bagian G
  memakai alur referensi gambar/video yang SAMA (bagian L), supaya
  perilakunya konsisten dari sisi user terlepas dari output akhirnya
  web-artifact atau file .pptx.

### G. Integrasi OnlyOffice — Dokumen, Excel, PDF
- OnlyOffice Document Server berjalan sebagai container terpisah dari
  aplikasi utama (lihat bagian K), diakses lewat API resmi (`api.js` +
  `docEditor`), dengan JWT token untuk menandatangani tiap request editor.
- Kasus pakai: user (lewat Artier Chat atau hasil kerja Artier Claw) bisa
  membuka/membuat/mengedit dokumen Word (.docx), spreadsheet (.xlsx),
  presentasi (.pptx, format native — beda dari artifact web-native di
  bagian F), dan PDF, langsung di dalam Artier Chat lewat editor OnlyOffice
  yang di-embed.
- Alur AI-assisted editing: tuliskan bagaimana Artier Claw bisa mengisi
  konten dokumen OnlyOffice secara terprogram (lewat OnlyOffice API untuk
  memanipulasi file, bukan lewat computer use/klik-klik UI) sebagai jalur
  utama, dan catat computer use (bagian H) sebagai jalur fallback hanya
  untuk kasus yang tidak bisa dilakukan lewat API dokumen.
- Definisikan alur simpan: file hasil edit disimpan di storage aplikasi
  (bukan di container OnlyOffice, yang statusnya idealnya stateless
  terhadap data dokumen) — tuliskan skema storage kasar (object storage
  atau volume, lihat bagian K).

### H. Fitur Computer Use
- Ikuti prinsip keamanan di referensi arsitektur poin 5: eksekusi WAJIB
  di sandbox/VM/container terisolasi milik Artier (bukan device asli
  user), dengan approval eksplisit dari user sebelum sesi computer use
  dimulai, dan idealnya per-aksi untuk aksi yang tidak reversibel (submit
  form, kirim data ke luar, dst).
- Tuliskan sebagai keputusan terbuka: requirement kapabilitas provider
  (vision + output koordinat aksi terstruktur) untuk fitur ini jalan
  optimal, dan bagaimana perilaku Artier Claw kalau provider yang
  di-setup user (bagian C) tidak mendukungnya — nonaktifkan fitur dengan
  pesan jelas, jangan gagal diam-diam.
- Computer use ini beririsan dengan bagian G (fallback untuk kasus
  OnlyOffice yang tidak bisa lewat API) dan bagian E (kasus n8n yang UI-nya
  belum ada API/MCP tool yang sesuai) — tuliskan sebagai kapabilitas lintas
  modul, bukan fitur berdiri sendiri yang terpisah dari automation/dokumen.

### I. Dashboard & Navigasi Dua Modul
- Satu dashboard, dua modul (Artier Chat & Artier Claw) terpisah secara
  data tapi berbagi: sistem provider (C), skill/agent/automation-template
  library (D, E), dan kredensial integrasi (n8n, OnlyOffice).
- Tuliskan kontrak data/API kasar antar modul (level "modul A butuh akses
  ke tabel/endpoint apa dari modul B").

### J. Tech Stack (Frontend & Backend, WAJIB TypeScript)
- Frontend: Next.js (React) + Tailwind CSS + shadcn/ui (WAJIB, sesuai
  arahan desain di `PROMPT_CLAUDE_DESIGN_UI_ARTIER_CHAT.md`).
- Backend: gateway/runtime Artier Claw terinspirasi arsitektur OpenClaw
  (yang juga berbasis TypeScript) — riset apakah realistis reuse sebagian
  pola/kode OpenClaw (lisensi MIT memungkinkan) vs membangun gateway
  sendiri yang lebih ringan dan spesifik.
- Realtime layer untuk streaming chat & progress agent run (WebSocket/SSE).
- Database: skema relasional untuk skill/agent/provider-profile/automation
  template, plus pertimbangan penyimpanan dokumen (object storage) untuk
  file OnlyOffice dan artifact presentasi.
- Tuliskan trade-off tiap pilihan besar secara eksplisit.

### K. Deployment — Podman, Container Terpisah per Layanan
- Rekomendasi arsitektur container (Podman + Quadlet, lihat referensi
  arsitektur poin 6), rootless, tiap layanan sebagai unit `.container`
  terpisah:
  1. **Artier Chat app** (frontend+backend Next.js/Node) — container utama.
  2. **n8n** — container terpisah (self-hosted, BYO sesuai bagian E),
     network internal terhubung ke Artier Claw untuk panggilan MCP.
  3. **OnlyOffice Document Server** — container terpisah (image resmi
     `onlyoffice/documentserver`), diakses lewat network internal + JWT.
  4. **Database** (Postgres) — container/volume terpisah untuk data
     aplikasi (skill/agent/provider-profile/riwayat).
  5. **Cache/queue** (Redis atau setara) — untuk realtime/session/job
     antrean (misal antrean automation run atau computer-use session).
  6. **Sandbox computer-use** — container/VM terisolasi khusus untuk
     eksekusi fitur H, terpisah dari container aplikasi utama, idealnya
     di network terbatas (tidak punya akses bebas ke container lain)
     supaya kompromi di sandbox tidak menjalar.
  7. **Reverse proxy/TLS** (Caddy atau Traefik) sebagai titik masuk
     tunggal ke semua service di atas.
- Sistem auto image-to-URL (bagian L) butuh object storage yang bisa
  melayani file lewat URL publik/signed-URL (mis. MinIO self-hosted
  sebagai container terpisah, atau S3-compatible service) — tuliskan ini
  sebagai bagian dari daftar container di atas, bukan asumsi implisit.
- Tuliskan pola networking antar container (Podman network internal per
  kelompok layanan, bukan semua container di satu flat network), strategi
  penyimpanan (volume mana yang butuh persist, mana yang boleh stateless),
  strategi secret (Podman secrets untuk API key Agnes AI/JWT secret
  OnlyOffice/kredensial n8n, bukan environment variable polos di file
  `.container`), dan strategi
  auto-update image (`podman-auto-update.timer`) khusus untuk container
  yang aman di-auto-update (app sendiri) vs yang sebaiknya di-pin manual
  (OnlyOffice/n8n, supaya tidak ada breaking change tiba-tiba di office
  suite/automation user).
- Tuliskan sebagai keputusan terbuka: apakah target deployment awal itu
  single-host (semua container di satu mesin, cukup untuk MVP/self-host
  personal) atau perlu disiapkan juga jalur multi-host — rekomendasi awal:
  single-host dulu (lebih realistis untuk BYOK/self-host individual),
  multi-host dicatat sebagai pertimbangan v2 kalau skala butuh.

### L. Generate Gambar & Generate Video (Artier Chat)
- Fitur ini melekat ke **Artier Chat** (bisa dipicu dari composer/chat
  langsung: "buatkan gambar...", "buatkan video dari gambar ini..."), dan
  DIPAKAI ULANG oleh Artier Claw untuk kebutuhan bagian F/G (presentasi
  butuh gambar/video pendukung) — jadi rancang sebagai satu service
  internal bersama (`media-generation service`), bukan diimplementasikan
  dua kali di dua modul berbeda.
- **Provider default (gratis/include)**: Agnes AI (Agnes Image untuk
  gambar, Agnes Video untuk video) — sudah terintegrasi bawaan di Artier
  Chat, user TIDAK perlu setup API key sendiri untuk pakai provider ini
  (kunci Agnes AI dikelola di sisi Artier, bukan BYOK, karena memang
  tier-nya gratis/include).
- **Custom Provider untuk generate gambar/video**: user tetap bebas pilih
  provider lain lewat sistem Custom Provider yang sama di bagian C (mis.
  GPT Image, model image generation lain, atau model video seperti
  keluarga Seedance) — tuliskan bagaimana provider-provider ini
  didaftarkan sebagai "provider profile" bertipe `image-gen`/`video-gen`,
  terpisah dari provider profile bertipe `chat`/`agent` supaya user bisa
  assign model berbeda untuk tiap kebutuhan (chat vs image-gen vs
  video-gen) di satu sistem provider yang sama.
- **Sistem auto image-to-URL (WAJIB)**: karena provider seperti Agnes AI
  mengharuskan gambar referensi berupa URL publik untuk kasus
  image-to-image/image-to-video (lihat referensi arsitektur poin 6),
  Artier Chat harus punya alur otomatis:
  1. User upload/attach gambar referensi lewat composer (lihat file
     desain UI untuk bentuk UI attach-nya).
  2. Sistem otomatis upload gambar itu ke object storage milik Artier
     (bagian J/K) dan generate URL yang bisa diakses publik (atau
     signed-URL dengan masa berlaku terbatas, kalau providernya mendukung
     — riset dulu apakah Agnes AI menerima signed-URL sementara atau
     wajib URL permanen publik).
  3. URL itu yang dikirim ke API generate gambar/video, BUKAN
     file/base64 mentah — user tidak perlu tahu proses ini terjadi
     (transparan di background).
  4. Tuliskan pertimbangan privasi sebagai keputusan terbuka: gambar
     referensi user (yang bisa berisi data pribadi/wajah) akan sempat
     ada di URL yang bisa diakses publik/semi-publik — perlu kebijakan
     retensi (auto-hapus setelah X waktu / setelah task generate selesai)
     supaya tidak jadi kebocoran data jangka panjang.
- Riset ulang endpoint & parameter Agnes AI terbaru (base URL, auth
  header, format request/response, batas ukuran gambar, frame rate/jumlah
  frame video yang didukung) sebelum menuliskan kontrak API internal,
  jangan asumsi dari training data karena API generation model ini sering
  berubah versi (mis. Agnes Video ada beberapa versi model dengan
  parameter yang berbeda).

## Aturan sesi ini
- JANGAN menulis kode implementasi.
- Untuk topik yang berubah cepat (state pengembangan OpenClaw/Hermes,
  versi minimum n8n untuk native MCP server, syntax Quadlet terbaru,
  perubahan kebijakan computer-use provider), WAJIB web search dulu.
- Klaim soal "self-improving"/"self-training" pada Artier Claw HARUS
  ditulis presisi sesuai riset (learning loop level aplikasi, bukan
  training model).
- Setiap keputusan arsitektur besar (reuse pola OpenClaw vs bangun gateway
  sendiri; managed n8n vs BYO-n8n; single-host vs multi-host deployment;
  requirement provider untuk computer use) harus ditulis sebagai
  perbandingan trade-off eksplisit di PRD, bukan diputuskan sepihak.
- Kalau ada keputusan yang butuh saya (user) pilih karena trade-off-nya
  besar, tulis sebagai pertanyaan terbuka di `docs/OPEN_DECISIONS.md`,
  jangan diputuskan sendiri.

## Output akhir sesi ini
Tulis/update `docs/PRD.md` dengan struktur:
1. Ringkasan produk (Artier Chat sebagai payung, dua modul: Artier Chat +
   Artier Claw)
2. Fitur A-L di atas (masing-masing: deskripsi, referensi arsitektur,
   trade-off, keputusan awal/rekomendasi)
3. `docs/OPEN_DECISIONS.md` — daftar keputusan yang perlu saya konfirmasi

Setelah PRD ini saya konfirmasi, lanjut ke sesi desain
(`PROMPT_CLAUDE_DESIGN_UI_ARTIER_CHAT.md`), baru setelah itu ke
`PROMPT_PLANNING_ARTIER_CHAT.md` untuk task breakdown.
