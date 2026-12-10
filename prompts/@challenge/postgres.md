# Progres dan Aturan Khusus PostgreSQL

Terakhir diperbarui: 10 Desember 2026

## Aturan khusus

- Penamaan tabel, kolom, dan data memakai bahasa Inggris.
- Database lokal berjalan di Docker. Jaga volume agar tidak membengkak.
- Satu konteks tabel dipakai sepanjang satu tahap. Jangan ganti tabel tiap tantangan.
- Data tambahan dimasukkan lewat `INSERT` di setup, bukan tabel baru.
- Setup yang diulang selalu diawali reset: `DROP TABLE IF EXISTS` atau `TRUNCATE`.
- Saat konteks tabel berganti, tabel lama dihapus dengan `DROP TABLE` di setup tantangan pertama konteks baru.

## Progres

Tahap 1–7 selesai, 33 tantangan lulus.
Tantangan 34 (subquery) disajikan, menunggu jawaban.

| Tahap | Materi | Status |
|---|---|---|
| 1. Dasar tabel dan data | `CREATE TABLE`, `INSERT`, `SELECT`, `UPDATE`, `DELETE` | Selesai |
| 2. Penguatan dasar | Fixing dan gabungan dasar | Selesai |
| 3. Pengaturan hasil | `ORDER BY`, `LIMIT`, `OFFSET` | Selesai |
| 4. Agregasi | `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING` | Selesai |
| 5. Filter lanjutan | `DISTINCT`, `IN`, `BETWEEN`, `LIKE`, `ILIKE`, `IS NULL`, `COALESCE` | Selesai |
| 6. Relasi | Foreign key, `INNER JOIN`, `LEFT JOIN`, agregasi dengan `JOIN` | Selesai |
| 7. Pengembangan tabel | `ALTER TABLE`, `CHECK`, `ON DELETE` | Selesai |
| 8. Query lanjutan | Subquery, CTE, window function | Berjalan |
| 9. Konsistensi data | Transaksi, locking, akses bersamaan | Belum |
| 10. Performa | Index, `EXPLAIN ANALYZE`, optimasi query | Belum |

## Konteks tabel aktif (Tahap 8)

- `departments`: `id` (SERIAL, PK), `name` (TEXT, NOT NULL, UNIQUE).
- `staff`: `id` (SERIAL, PK), `name`, `monthly_salary`, `department_id` (boleh kosong), `is_active` (BOOLEAN, default true).
- Foreign key `fk_staff_department` ke `departments(id)` dengan `ON DELETE SET NULL`.