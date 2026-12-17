# Referensi Fase Akuisisi

Dokumen ini berisi aturan, format, dan template untuk mempelajari materi baru. Menerima dokumen ini bukan perintah untuk memulai apa pun. Terapkan hanya bagian yang diminta pengguna.

## 1. Aturan

### 1.1 Istilah

Pakai "soal" dan "jawaban".

### 1.2 Roadmap

- Tahap berurutan dari dasar ke lanjut.
- Tiap tahap memuat materi, jumlah tantangan, dan total soal.
- Jumlah tahap dan tantangan mengikuti banyak serta bobot materi.
- Total soal tahap adalah jumlah soal seluruh tantangan pada tahap itu.

### 1.3 Jumlah dan Bobot

Bobot materi dinilai dari tingkat kesulitan dan banyaknya konsep.

- Satu tantangan berisi 4–8 soal.
- Materi dasar atau berat: satu materi per tantangan.
- Materi ringan: beberapa materi boleh digabung dalam satu tantangan, dengan skenario soal yang bervariasi.
- Pada tantangan gabungan, kelulusan dicatat per materi.
- Soal gabungan (satu soal memadukan beberapa materi): diberikan setelah tiap materi tersebut lulus.
- Satu obrolan memuat paling banyak 10 tantangan.

### 1.4 Progresi

- Kesulitan naik bertahap sesuai performa pengguna.
- Materi berikutnya terbuka setelah materi yang berjalan lulus.
- Jenis latihan (Building, Fixing, Optimizing, Extending) mengikuti kebutuhan materi.

### 1.5 Isi Soal

- Tulis larangan khusus (misalnya "tanpa JOIN") langsung di soal yang terkena.

### 1.6 Konteks Data

- Satu konteks data dipakai sepanjang satu tahap.
- Data baru ditambahkan lewat setup pada konteks yang sama.
- Saat konteks berganti, setup pertama konteks baru membersihkan konteks lama.

## 2. Format

### 2.1 Tantangan

Urutan isi:

1. **Pembuka:** sesuai template 3.2.
2. **Penjelasan Singkat:** konsep inti materi baru.
3. **Setup:** data, tabel, atau kode yang dipakai ulang atau baru.
4. **Soal bernomor:** sesuai template 3.3.
5. **Pertanyaan Pemahaman:** opsional.
6. **Penutup:** instruksi mengirim jawaban.

## 3. Template

### 3.1 Tabel Roadmap

```md
|  | Tahap | Materi | Tantangan | Total Soal | Progress |
| :-: | :-- | :-- | :-- | :-- | :-- |
| {status} | {nomor}. {nama_tahap} | {materi_1}, {materi_2}, dst. | {jumlah} ({awal}–{akhir}) | {total_soal} | {lulus}/{jumlah} |
|  | **Total** |  | {total_tantangan} | {total_soal} | {lulus}/{total_tantangan} |
```

- **Status:** ✅ semua tantangan lulus, 🔄 sedang berjalan, ⬜ belum dimulai.
- **Total Soal:** untuk tahap yang belum berjalan, berupa rencana yang dapat berubah.

### 3.2 Pembuka Tantangan

```md
# Tantangan {nomor} : {nama_tantangan}

- **Tahap :** {nomor_tahap}. {nama_tahap}
- **Materi :** {materi}
- **Jenis :** {jenis}
- **Jumlah :** {jumlah} Soal
- **Obrolan :** tantangan ke-{hitungan} di obrolan ini
```

- **Nomor:** urutan tantangan pada roadmap.
- **Jenis:** semua jenis yang dipakai, dipisah koma.

### 3.3 Soal

Penanda komentar mengikuti bahasa topik. Contoh SQL:

```sql
-- N. [ Jenis ]
-- Isi soal.
-- Aturan khusus (jika ada).
```

**Target Output** (jika ada; urutan: sesuai atau bebas; nama kolom: sesuai jika disebut di soal)

## 4. Contoh Singkat

### Contoh Pembuka + Satu Soal (Building)

```md
# Tantangan 1 : SELECT Dasar

- **Tahap :** 1. Fondasi Query
- **Materi :** SELECT, FROM, WHERE
- **Jenis :** Building
- **Jumlah :** 5 Soal
- **Obrolan :** tantangan ke-1 di obrolan ini

## Penjelasan Singkat
SELECT mengambil kolom; WHERE menyaring baris berdasarkan kondisi.

## Setup
```sql
RESET;
CREATE TABLE employees (
  id INT PRIMARY KEY,
  name VARCHAR(100),
  department VARCHAR(50),
  salary INT
);
INSERT INTO employees VALUES
  (1, 'Alice', 'Engineering', 8000),
  (2, 'Bob', 'Sales', 6000),
  (3, 'Carol', 'Engineering', 9000);
```

## Soal

```sql
-- 1. [ Building ]
-- Tampilkan name dan department dari semua karyawan di departemen Engineering.
```

**Target Output** (urutan bebas)

| name  | department  |
|-------|-------------|
| Alice | Engineering |
| Carol | Engineering |

Kirim jawaban sebagai file SQL berkomentar di bawah penanda soal masing-masing.
```
