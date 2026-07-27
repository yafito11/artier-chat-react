---
description: Kerjakan satu task dari docs/tasks (auto-pick atau ID manual), lalu berhenti.
argument-hint: "[TASK_ID atau kosong untuk auto-pick]"
---

Mode task: jika argumen berikut kosong, gunakan mode AUTO (pilih sendiri
task pertama di `docs/tasks/INDEX.md` yang berstatus `belum-mulai`,
bertier `mvp`, DAN semua dependency-nya sudah `selesai`). Jika argumen
diisi, itu adalah TASK_ID spesifik yang harus dikerjakan.

Argumen: $ARGUMENTS

Tidak perlu paste PRD lagi.

---

Sebelum mulai, baca dulu:
1. `docs/ARCHITECTURE.md`
2. `docs/tasks/INDEX.md`
3. Jika mode AUTO: cari task pertama di INDEX.md dengan status
   `belum-mulai`, tier `mvp`, dan seluruh dependency-nya berstatus
   `selesai`. Sebutkan task ID yang kamu pilih sebelum mulai bekerja. Jika
   tidak ada task yang memenuhi syarat (semua sudah selesai, atau semua
   task tersisa terblokir dependency atau bertier post-mvp), STOP dan
   laporkan ke saya — jangan memilih task post-mvp atau task di luar aturan
   ini. Abaikan task bertier `post-mvp` sepenuhnya di mode AUTO.
   Jika TASK_ID spesifik diberikan: baca `docs/tasks/[TASK_ID]_*.md`
   langsung.

Kerjakan HANYA SATU task tersebut.

## ATURAN PALING PENTING — BERHENTI SETELAH SATU TASK
- Setelah task ini selesai (atau setelah kamu STOP karena suatu alasan),
  KAMU WAJIB BERHENTI TOTAL. Jangan otomatis lanjut mengerjakan task
  berikutnya di INDEX.md, walaupun task berikutnya kelihatan sudah siap
  dikerjakan (dependency terpenuhi, dsb).
- "Melanjutkan ke task berikutnya" HANYA boleh terjadi jika saya (user)
  memanggil command ini lagi secara eksplisit. Anggap sesi ini selesai
  total begitu satu task tuntas dilaporkan — jangan mulai task lain dalam
  respons/turn yang sama.
- Kalau kamu merasa "sekalian saja lanjut task berikutnya karena masih
  nyambung", itu adalah scope creep yang dilarang di sini. Berhenti.

## Aturan wajib
- Kalau task ini punya field "Referensi desain" yang bukan "tidak ada",
  WAJIB baca dan ikuti file HTML/CSS/JS di `ui_design/` tersebut sebagai
  acuan literal (struktur elemen, styling dari CSS, interaksi dari JS) —
  bukan menerka dari nama layar atau ingatan visual saja. Ikuti aturan
  pemetaan HTML/CSS→Compose di section "UI Source of Truth" pada
  `docs/PRD.md`. Kalau ada pola HTML/CSS/JS yang ambigu untuk dipetakan ke
  Compose, STOP dan catat di `docs/OPEN_DECISIONS.md`, jangan menerka
  sendiri.
- Kalau task ini punya field "Library/versi terkait" yang bukan "tidak ada",
  gunakan MCP tool **context7** untuk menarik dokumentasi/API versi terbaru
  library tersebut SEBELUM menulis kode. Jangan mengandalkan ingatan lama
  soal API — nama method, package, atau cara pakai bisa sudah berubah.
- Jangan menyentuh file di luar daftar "File yang boleh disentuh" pada task
  ini. Kalau ternyata perlu menyentuh file lain, STOP dan laporkan ke saya,
  jangan langsung eksekusi.
- Jangan menambahkan fitur atau logic yang tidak diminta task ini, walaupun
  terasa "akan berguna nanti".
- Jangan mengubah task lain yang statusnya sudah "selesai" di INDEX.md.
- Kalau task ini punya dependency yang statusnya belum "selesai" di
  INDEX.md, STOP dan laporkan, jangan lanjut mengerjakan.
- Setelah kode selesai ditulis, verifikasi satu per satu checklist
  "Definisi Selesai" di file task ini (jalankan build/test/screenshot
  sesuai kriteria), lalu laporkan checklist mana yang lulus dan mana yang
  belum.
- Update status task ini jadi "selesai" di `docs/tasks/INDEX.md` DAN di
  file task-nya sendiri HANYA jika semua kriteria "Definisi Selesai"
  terpenuhi. Kalau belum semua lulus, biarkan status "sedang-dikerjakan"
  dan jelaskan kenapa.

## Laporan akhir wajib
Di akhir, tulis ringkasan singkat:
- Task ID yang dikerjakan
- Status akhir (selesai / sedang-dikerjakan + alasan)
- Rekomendasi task ID berikutnya (sebutkan saja, JANGAN dikerjakan)