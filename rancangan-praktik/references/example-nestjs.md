# Reference Example — Calibration Only (NOT a mandatory template)

This file is a real example of a well-designed "Rancangan Praktik" (Practice Design) for a technical stack.
It is here purely to calibrate quality, tone, and level of detail. **Do not copy its structure verbatim
into every new design.** Section names, number of groups, and grouping style should adapt to the topic at
hand — this is just one instance of applying the design principles in SKILL.md.

What makes this example good (study these qualities, not the literal headings):
- Explicit boundaries: what's in scope, what's deliberately treated as "given," what's deliberately excluded
  (and why) — see the "Cakupan" section.
- Progressive difficulty across groups, from reflexive basics to realistic/advanced concerns.
- Every drill has an objectively verifiable pass condition (not "understand X" but "endpoint returns 404
  consistently").
- Repetition means *changing the domain*, not adding new features — the same drill is repeated with a
  different entity/scenario, not extended.
- A closing set of meta-principles about how to practice (spacing, one drill per session, revisiting older
  groups).

---

# Roadmap Praktik Berulang — NestJS + Prisma + PostgreSQL

> **Tujuan:** Menguasai kombinasi stack ini lewat pengulangan skala kecil sampai jadi kebiasaan (reflex), bukan menyelesaikan satu proyek besar sekali jalan.
>
> **Cakupan:** Ketat di NestJS, Prisma, PostgreSQL. Docker hanya dipakai sebagai *given* untuk menjalankan database (tidak dipelajari lebih dalam). GitHub Actions hanya dipakai sebagai checkpoint yang sudah ada, bukan topik baru. Automated testing (Jest/Supertest) belum termasuk karena belum dipelajari — bisa ditambahkan sebagai kelompok baru nanti.
>
> **Cara pakai:** Setiap drill dikerjakan satu per satu. Setelah lulus "Target Accepted", ulangi drill yang sama minggu/sesi berikutnya dengan "Variasi Ulang" — jangan lompat ke fitur baru, ganti domainnya saja.

---

## Kelompok 1 — Reflex Dasar

**Fokus:** Kecepatan dan ketepatan CRUD + validasi + error handling, tanpa mikir lama soal urutan kerja.

### Drill 1.1 — CRUD Murni dari Nol
- **Requirement:** Buat 1 resource baru (module, controller, service manual — boleh generate CLI, tapi pahami tiap file yang muncul). Buat model Prisma, migration, lalu implementasi Create, Get All, Get by ID, Update, Delete.
- **Target Accepted:** Kelima endpoint berjalan, status code benar (201 untuk create, 200 untuk read/update, 204 untuk delete), data konsisten di database.
- **Variasi Ulang:** Ganti nama entity & field tiap pengulangan (misal `Task` → `Note` → `Bookmark`).

### Drill 1.2 — Validasi Ketat
- **Requirement:** Tambahkan DTO untuk Create & Update dengan `class-validator`. Wajibkan minimal 2 aturan validasi berbeda.
- **Target Accepted:** Request tidak valid menghasilkan `400` dengan pesan error yang jelas, bukan `500`.
- **Variasi Ulang:** Ganti kombinasi aturan validasi (angka, enum, nested object sederhana).

### Drill 1.3 — Error Handling Konsisten
- **Requirement:** Buat custom exception dan pastikan semua endpoint yang mencari data by ID melempar error ini kalau data tidak ada.
- **Target Accepted:** Semua kasus "data tidak ditemukan" konsisten mengembalikan `404` dengan format response yang seragam.
- **Variasi Ulang:** Terapkan ke resource lain, coba juga custom exception untuk kasus conflict (`409`).

---

## Kelompok 2 — Relasi & Query Depth

**Fokus:** Pattern relasi Prisma dan menghindari jebakan query yang paling umum.

### Drill 2.3 — Sengaja Bikin N+1, Lalu Perbaiki
- **Requirement:** Tulis kode yang sengaja melakukan query di dalam loop (N+1 problem). Amati query yang dihasilkan (aktifkan Prisma query log). Lalu refactor pakai `include`/`select` yang benar jadi 1 query.
- **Target Accepted:** Kamu bisa menjelaskan kenapa versi awal boros query, dan versi perbaikan terbukti lebih sedikit query lewat log.
- **Variasi Ulang:** Ulangi dengan skenario relasi berbeda (1-N vs N-N), termasuk nested relation 2 level.

*(...full example truncated here; the pattern above is sufficient for calibration — additional groups in the
original covered data integrity/migrations, realistic API concerns like pagination/soft-delete/optimistic
locking/rate limiting, and non-testing readiness like health checks and per-stage environments.)*

---

## Prinsip Pengulangan

1. **Satu sesi, satu drill.** Jangan gabungkan beberapa drill dalam satu waktu duduk.
2. **Ganti domain, bukan tambah fitur** saat mengulang drill yang sudah lulus.
3. **Sesekali random-pick** drill dari kelompok sebelumnya (spaced repetition) supaya tidak lupa.
4. **Naik kelompok bertahap**, tapi boleh balik ke kelompok bawah kapan saja kalau terasa ada yang belum reflex.