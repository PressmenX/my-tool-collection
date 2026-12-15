# Spesifikasi PostgreSQL

Terakhir diperbarui: 13 Desember 2026

Dokumen ini melengkapi `index.md` dengan aturan, format, progres, dan skema khusus latihan SQL murni PostgreSQL.

---

## 1. Konteks

- Tujuan: melatih SQL murni di PostgreSQL melalui tantangan praktik.
- Latar belakang pengguna: terbiasa memakai Prisma, sehingga materi dimulai dari dasar dan naik bertahap.
- Lingkungan: database lokal berjalan di Docker. Volume dijaga agar tidak membengkak.

---

## 2. Aturan

### 2.1 Penamaan
- Nama tabel, kolom, dan data memakai bahasa Inggris.
- Teks soal memakai bahasa Indonesia.

### 2.2 Konteks tabel
- Satu konteks tabel dipakai sepanjang satu tahap.
- Data tambahan dimasukkan melalui `INSERT` pada setup, bukan melalui tabel baru.
- Saat konteks tabel berganti, tabel lama dihapus dengan `DROP TABLE` pada setup tantangan pertama konteks baru.

### 2.3 Setup
- Setup selalu diawali perintah reset (`DROP TABLE IF EXISTS` atau `TRUNCATE`) agar dapat dijalankan ulang tanpa bentrok.

### 2.4 Soal
- Larangan khusus, seperti "tanpa `JOIN`", ditulis di dalam soal yang terkena.
- Nama kolom hasil dinilai hanya jika disebut persis di soal.
- Urutan baris dinilai hanya jika soal menyebutkannya.

---

## 3. Format Soal

Setiap soal berupa blok komentar SQL, diikuti Target Output tepat di bawahnya.

```sql
-- N. [ Jenis ]
-- Isi soal.
-- Aturan khusus (jika ada).

```

**Target Output** (urutan: sesuai atau bebas; nama kolom: sesuai jika disebut di soal)

Jawaban dikirim sebagai file SQL berkomentar, ditulis di bawah komentar soal. Untuk soal Fixing, jawaban berupa versi kode yang sudah diperbaiki.

---

## 4. Progres

Total 35 tantangan lulus. Tahap 1–7 selesai. Tahap 8 berjalan, 2 dari 3 materi selesai.

### 4.1 Ringkasan per tahap

| Tahap | Materi | Tantangan | Status |
|---|---|---|---|
| 1. Dasar tabel dan data | `CREATE TABLE`, `INSERT`, `SELECT`, `UPDATE`, `DELETE` | 1–5 | Selesai |
| 2. Penguatan dasar | Fixing dan latihan gabungan | 6–9, 11 | Selesai |
| 3. Pengaturan hasil | `ORDER BY`, `LIMIT`, `OFFSET` | 10, 12–14 | Selesai |
| 4. Agregasi | `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING` | 15–21 | Selesai |
| 5. Filter lanjutan | `DISTINCT`, `IN`, `BETWEEN`, `LIKE`, `ILIKE`, `IS NULL`, `COALESCE` | 22–25 | Selesai |
| 6. Relasi | Foreign key, `INNER JOIN`, `LEFT JOIN`, agregasi dengan `JOIN` | 26–30 | Selesai |
| 7. Pengembangan tabel | `ALTER TABLE`, `CHECK`, `ON DELETE` | 31–33 | Selesai |
| 8. Query lanjutan | Subquery, CTE, window function | 34–35 | Berjalan |
| 9. Konsistensi data | Transaksi, locking, akses bersamaan | — | Belum |
| 10. Performa | Index, `EXPLAIN ANALYZE`, optimasi query | — | Belum |

### 4.2 Rincian Tahap 8

| Materi | Tantangan | Status |
|---|---|---|
| Subquery (`IN`, perbandingan agregat, subquery di `FROM` dan `SELECT`) | 34 | Selesai |
| CTE (`WITH`, CTE berantai) | 35 | Selesai |
| Window function (`ROW_NUMBER`, `RANK`, `PARTITION BY`) | 36 | Belum, berikutnya |
| Latihan gabungan Tahap 8 | — | Belum, opsional setelah window function |

Tahap 8 dinyatakan selesai setelah window function lulus.

---

## 5. Skema Aktif

Tabel `departments` dan `staff` aktif sejak Tantangan 31 (Tahap 7) dan dipakai sampai Tahap 8 selesai. Skema di bawah mengikuti setup Tantangan 34 dan 35. Data awal mengikuti setup yang sama: 4 departemen dan 8 karyawan, termasuk dua karyawan nonaktif dan satu karyawan tanpa departemen.

```sql
CREATE TABLE departments (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL UNIQUE
);

CREATE TABLE staff (
  id SERIAL PRIMARY KEY,
  name TEXT,
  monthly_salary INTEGER,
  department_id INTEGER,
  is_active BOOLEAN DEFAULT true,
  CONSTRAINT fk_staff_department
    FOREIGN KEY (department_id) REFERENCES departments(id)
    ON DELETE SET NULL
);
```
