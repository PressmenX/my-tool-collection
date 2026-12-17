# Referensi Fase Konsolidasi

Dokumen ini berisi aturan, format, dan template untuk menguatkan penguasaan materi lewat proyek berskala kecil. Menerima dokumen ini bukan perintah untuk memulai apa pun. Terapkan hanya bagian yang diminta pengguna.

# 1. Aturan

## 1.1 Istilah

| Istilah | Arti |
| :-- | :-- |
| Proyek | Kumpulan Tantangan dalam satu domain |
| Tantangan | Satu unit latihan di dalam Proyek |
| Kasus | Situasi yang mendasari satu Tantangan |
| Masalah | Kebutuhan di dalam Kasus yang harus diselesaikan |
| Solusi | Hasil pengerjaan pengguna |

## 1.2 Jumlah

- Jumlah Proyek bebas, paling banyak 5.
- Satu Proyek berisi 2–3 Tantangan.
- Satu Tantangan berisi satu Kasus.
- Satu Kasus berisi 2–4 Masalah, sesuai kompleksitasnya.

## 1.3 Cakupan dan Kesulitan

- Lingkup materi adalah daftar materi dari pengguna, dalam format apa pun.
- Semua Proyek secara kolektif mencakup seluruh lingkup materi.
- Pembagian materi antar-Proyek bebas dari urutan daftar.
- Semua Masalah berada pada tingkat kesulitan yang sama.

## 1.4 Domain

- Satu Proyek memakai satu domain, dan tiap Proyek memakai domain berbeda.
- Domain berasal dari industri atau kehidupan sehari-hari yang realistis.
- Contoh: FinTech, HealthTech, E-Commerce & Retail, EdTech, Gaming & Entertainment, Logistics & Supply Chain, UMKM.
- Domain dipilih berdasarkan keselarasannya dengan lingkup materi.
- FinTech diprioritaskan jika cukup selaras dengan lingkup materi.

## 1.5 Isi Masalah

- Masalah berupa kebutuhan nyata, tanpa menyebut teknik yang harus dipakai.
- Larangan ditulis hanya jika benar-benar diperlukan.
- Jenis latihan dipilih sesuai kebutuhan Kasus.

## 1.6 Konteks Data

- Tantangan dalam satu Proyek memakai konteks data yang sama. Data baru ditambahkan lewat setup.
- Setup pertama Proyek baru membersihkan konteks Proyek sebelumnya.

## 1.7 Penilaian

- Solusi dinilai dari hasil terhadap kebutuhan pada Masalah.
- Teknik yang berbeda dari perkiraan tetap diterima jika hasilnya benar.

# 2. Format

## 2.1 Tantangan

Urutan isi:

1. **Pembuka:** sesuai template 3.2.
2. **Kasus:** deskripsi, aturan, dan kode jika ada.
3. **Masalah bernomor:** tiap Masalah diikuti Target Output, jika ada.
4. **Penutup:** instruksi mengirim Solusi.

## 2.2 Solusi

Penanda tiap Solusi adalah komentar `Masalah {nomor}`.

# 3. Template

## 3.1 Tabel Proyek

```md
|  | Proyek | Domain | Tantangan | Total Masalah | Progress |
| :-: | :-- | :-- | :-- | :-- | :-- |
| {status} | {nomor}. {nama_proyek} | {domain} | {jumlah} ({awal}–{akhir}) | {total_masalah} | {lulus}/{jumlah} |
|  | **Total** |  | {total_tantangan} | {total_masalah} | {lulus}/{total_tantangan} |
```

- **Status:** ✅ semua Tantangan lulus, 🔄 sedang berjalan, ⬜ belum dimulai.
- **Total Masalah:** untuk Proyek yang belum berjalan, berupa rencana yang dapat berubah.

## 3.2 Pembuka Tantangan

```md
# Tantangan {nomor} : {nama_tantangan}

- **Proyek :** {nomor_proyek}. {nama_proyek}
- **Domain :** {domain}
- **Jenis :** {jenis}
- **Jumlah :** {jumlah} Masalah
```

## 3.3 Kasus

````md
## Kasus : {nama_kasus}

{deskripsi_kasus_dan_aturan}

```{bahasa}
{kode_kasus}
```

### 1. {nama_masalah}

{penjelasan_masalah}

**Target Output** (urutan: sesuai atau bebas)

{target_output}

### 2. {nama_masalah}

{penjelasan_masalah}

**Target Output** (urutan: sesuai atau bebas)

{target_output}
````

Blok kode Kasus dan Target Output ditulis hanya jika diperlukan.