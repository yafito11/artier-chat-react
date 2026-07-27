# Open Questions — Task Breakdown

Pertanyaan yang perlu dijawab user sebelum task tertentu bisa dikerjakan.

---

## Q1: E1 — BYO-n8n vs Managed n8n ✅ (answered)

**Status:** BYO-n8n dikonfirmasi. Task T-035→T-038 unblocked.

---

## Q2: F1 — Format Presentasi Web (reveal.js)

**Blokir:** T-039, T-040, T-041 (semua post-mvp)

**Pertanyaan:** Setuju dengan reveal.js sebagai format output standar presentasi web-native?

**Rekomendasi:** reveal.js.

---

## Q3: H2 — Computer Use Approval Level

**Blokir:** T-048 (post-mvp)

**Pertanyaan:** Approval level computer use? Hybrid (session + per-action irreversible) vs per-sesi vs per-aksi.

**Rekomendasi:** Hybrid.

---

## Q4: J1 — Backend Architecture ✅ (answered)

**Status:** Next.js API routes untuk MVP. Task T-015, T-028 unaffected.

---

## Q5: L4 — UI Level Pemilihan Provider Media ✅ (answered)

**Status:** Settings default + override per-task. Task T-027 unblocked (tapi post-mvp).

---

## Q6: H2 — Computer Use Stack

**Pertanyaan (baru):** Untuk MVP computer use, apakah pake **Playwright** (browser-based di sandbox) atau langsung container desktop dengan **Xvfb + Chromium**?

**Konteks:** MVP computer use bakal dipake untuk kasus web-based (form, submit, navigasi). Desktop container lebih berat tapi lebih general.

**Rekomendasi:** Playwright di sandbox-container. Desktop container (Xvfb) untuk post-mvp.
