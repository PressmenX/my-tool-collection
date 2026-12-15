# Spesifikasi PostgreSQL

**Terakhir diperbarui: 13 Desember 2026**

Dokumen ini melengkapi `index.md` dengan aturan, format, progres, *roadmap*, dan skema latihan SQL murni PostgreSQL.

## 1. Konteks

- **Tujuan:** Melatih SQL murni di PostgreSQL untuk mengasah kemampuan database *backend engineer*.
- **Cakupan:** Khusus SQL murni. Hal di luar SQL (query berparameter di aplikasi, *connection pooling*, `pg_dump`, ekstensi khusus, *replication*, dan *tuning* server) tidak dimasukkan.
- **Latar belakang:** Berangkat dari pengalaman memakai Prisma, sehingga materi disusun bertahap dari dasar.
- **Lingkungan:** PostgreSQL lokal di Docker dengan volume terjaga agar tidak membengkak.

## 2. Aturan

### 2.1 Penamaan

- Nama tabel, kolom, dan data memakai bahasa Inggris.
- Teks soal memakai bahasa Indonesia.

### 2.2 Konteks tabel

- Satu konteks tabel dipakai sepanjang satu tahap atau rangkaian materi berkelanjutan hingga konteks baru dimulai.
- Data tambahan dimasukkan lewat `INSERT` pada setup, bukan tabel baru.
- Saat konteks tabel berganti, tabel lama dihapus dengan `DROP TABLE` pada setup tantangan pertama konteks baru.

### 2.3 Setup

- Setup selalu diawali perintah reset (`DROP TABLE IF EXISTS` atau `TRUNCATE`) agar dapat dijalankan ulang tanpa bentrok.

### 2.4 Soal

- **Larangan:** Larangan khusus (misalnya "tanpa `JOIN`", "tanpa subquery", atau "tanpa CTE") hanya dicantumkan jika memang diperlukan/diminta pada soal tersebut; jangan menambah larangan tersembunyi yang tidak tertulis di soal.
- **Bahasa dan gaya soal:** Ditulis dalam bahasa Indonesia yang jelas, ringkas, dan langsung ke inti, tanpa bahasa bertele-tele. Istilah SQL/PostgreSQL (`JOIN`, `CTE`, `WINDOW FUNCTION`, nama tabel, dan nama kolom) tetap ditulis apa adanya.
- **Penilaian hasil:** Nama kolom hasil dinilai hanya jika disebut persis di soal. Urutan baris dinilai hanya jika soal menyebutkannya.

## 3. Format Soal

Setiap soal berupa blok komentar SQL, diikuti **Target Output** tepat di bawahnya.

```sql
-- N. [ Jenis ]
-- Isi soal.
-- Aturan khusus (jika ada).
```

**Target Output** (urutan: sesuai atau bebas; nama kolom: sesuai jika disebut di soal)

Jawaban dikirim sebagai file SQL berkomentar di bawah komentar soal. Untuk soal *Fixing*, jawaban berupa versi kode yang sudah diperbaiki.

## 4. Progres & Roadmap

Total **35 tantangan lulus** (Tahap 1–7 selesai). Tahap 8 sedang berjalan pada materi *window function* (Tantangan 36).

| **Tahap** | **Materi** | **Tantangan** | **Status** |
| --- | --- | --- | --- |
| 1. Dasar tabel dan data | `CREATE TABLE`, `INSERT`, `SELECT`, `UPDATE`, `DELETE` | 1–5 | Selesai |
| 2. Penguatan dasar | *Fixing* dan latihan gabungan | 6–9, 11 | Selesai |
| 3. Pengaturan hasil | `ORDER BY`, `LIMIT`, `OFFSET` | 10, 12–14 | Selesai |
| 4. Agregasi | `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING` | 15–21 | Selesai |
| 5. Filter lanjutan | `DISTINCT`, `IN`, `BETWEEN`, `LIKE`, `ILIKE`, `IS NULL`, `COALESCE` | 22–25 | Selesai |
| 6. Relasi | *Foreign key*, `INNER JOIN`, `LEFT JOIN`, agregasi dengan `JOIN` | 26–30 | Selesai |
| 7. Pengembangan tabel | `ALTER TABLE`, `CHECK`, `ON DELETE` | 31–33 | Selesai |
| 8. Query lanjutan | Subquery (Tantangan 34: selesai), CTE (Tantangan 35: selesai), *Window function* (`ROW_NUMBER`, `RANK`, `PARTITION BY` — Tantangan 36: berjalan, belum selesai) | 34–36 | Berjalan |
| 9. Desain skema | Normalisasi, relasi N-N dengan tabel pivot, `created_at` dan `updated_at`, tipe data lanjutan (`NUMERIC`, `TIMESTAMPTZ`, `UUID`) | — | Belum |
| 10. Transaksi dasar | `BEGIN`, `COMMIT`, `ROLLBACK`, ACID | — | Belum |
| 11. Performa | Index (B-tree, komposit, unique, partial), `EXPLAIN ANALYZE` (fokus *Optimizing*) | — | Belum |
| 12. Upsert | `INSERT ... ON CONFLICT`, `RETURNING` | — | Belum |
| 13. Konsistensi lanjutan | *Isolation level*, *locking*, `SELECT ... FOR UPDATE`, *deadlock* | — | Belum |
| 14. Pendukung lanjutan | `JSONB`, *view*, *role* dan hak akses (`GRANT`, `REVOKE`), *pagination keyset* | — | Belum |

> **Catatan urutan:** Tantangan 36 (*Window Function*) diselesaikan lebih dulu karena sudah berjalan (kelulusannya menuntaskan Tahap 8), lalu dilanjutkan ke **Tahap 9** dan **Tahap 10** sebelum masuk ke tahap berikutnya.
> 

## 5. Skema Aktif

Tabel `departments` dan `staff` aktif sejak Tantangan 31 (Tahap 7) dan digunakan hingga Tahap 8 selesai—termasuk pada Tantangan 36 (*Window Function*). Struktur dan data awal mengikuti setup Tantangan 34 dan 35 secara persis: **4 departemen** dan **8 karyawan** (termasuk **2 karyawan nonaktif** dan **1 karyawan tanpa departemen**).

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

| **Tabel** | **Kolom Utama** | **Catatan Skema & Data Awal** |
| --- | --- | --- |
| `departments` | `id`, `name` | `name` wajib (`NOT NULL`) dan unik (`UNIQUE`); 4 baris awal |
| `staff` | `id`, `name`, `monthly_salary`, `department_id`, `is_active` | `department_id` merujuk ke `departments(id)` (`ON DELETE SET NULL`), `is_active` default `true`; 8 baris awal (2 nonaktif, 1 tanpa departemen) |