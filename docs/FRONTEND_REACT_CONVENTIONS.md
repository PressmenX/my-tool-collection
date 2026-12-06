# Frontend React Conventions

| | |
|---|---|
| Versi | 1.4 |
| Diperbarui | 6 Desember 2026 |
| Cakupan | Seluruh kode frontend berbasis ekosistem React |

## 1. Tujuan

Dokumen ini menetapkan standar penulisan dan pengorganisasian kode frontend agar mudah dibaca, dirawat, dan konsisten antar fitur. Standar berlaku bagi seluruh kontributor, termasuk asisten AI yang digunakan dalam proses pengembangan.

Dokumen ini khusus untuk ekosistem React dan hanya memuat aturan universal yang tidak bergantung pada pustaka tertentu. Pilihan pustaka dan teknologi dicantumkan pada Tech stack di `SPEC.md`, dan dapat berubah tanpa mengubah dokumen ini.

## 2. Kata Kunci

- **WAJIB**: ketentuan yang harus dipenuhi, kecuali pengecualian yang tertulis pada aturan terkait.
- **DILARANG**: tindakan yang tidak boleh dilakukan.
- **DISARANKAN**: praktik yang dianjurkan; penyimpangan harus punya alasan yang jelas.

## 3. Struktur Direktori

### 3.1 Susunan Dasar

```
src/
  common/              Elemen yang dipakai lintas fitur
    components/
    hooks/
    utils/
    types/
  features/
    <nama-fitur>/
      components/
      hooks/
      services/
      types/
      index.ts         Titik masuk tunggal fitur
  lib/                 Inisialisasi klien layanan backend dan konfigurasi pustaka
  constants/           Konstanta dan teks tetap
```

Subdirektori pada susunan di atas hanya dibuat jika memenuhi ketentuan 3.4. Sebelum itu, berkas ditempatkan langsung di direktori induknya.

### 3.2 Penempatan Kode

| Pemakaian | Lokasi (WAJIB) |
|---|---|
| Satu fitur | `features/<nama-fitur>/` |
| Dua fitur atau lebih, atau bersifat global | `common/` |

Ketentuan ini berlaku untuk komponen, hook, utilitas, dan tipe.

### 3.3 Aturan Dependensi Antar Modul

1. `common` DILARANG mengimpor dari `features`.
2. Sebuah fitur DILARANG mengimpor dari fitur lain.
3. Impor dari luar fitur WAJIB melalui `index.ts` milik fitur tersebut.

### 3.4 Pembuatan Subdirektori

1. Subdirektori (`components/`, `hooks/`, dan sejenisnya) WAJIB dibuat hanya ketika terdapat minimal tiga berkas sejenis.
2. Direktori kosong dan direktori yang hanya berisi satu berkas DILARANG.
3. Fitur dengan satu atau dua komponen menempatkan berkasnya langsung di direktori fitur.
4. Dalam satu fitur, pola penyusunan WAJIB konsisten. Apabila fitur telah menggunakan `components/`, seluruh komponennya ditempatkan di sana.

Contoh fitur berskala kecil:

```
features/profile/
  ProfileCard.tsx
  index.ts
```

Contoh fitur setelah berkembang:

```
features/profile/
  components/
    ProfileCard.tsx
    ProfileForm.tsx
    ProfileAvatar.tsx
  hooks/
    useProfile.ts
  services/
    profileService.ts
  types/
    profile.types.ts
  index.ts
```

## 4. Pemisahan Tanggung Jawab

| Lapisan | Tanggung jawab | Berkas |
|---|---|---|
| Komponen | Presentasi antarmuka | `Xxx.tsx` |
| Hook | Logika, state, dan orkestrasi data | `useXxx.ts` |
| Service | Akses data (backend atau layanan eksternal) | `xxxService.ts` |
| Tipe | Definisi tipe dan interface | `xxx.types.ts` |

Lokasi setiap berkas mengikuti Bagian 3.

1. Komponen DILARANG memanggil klien backend atau layanan eksternal secara langsung.
2. Seluruh akses data WAJIB melalui service dan dipanggil dari hook.
3. Klien layanan backend WAJIB diinisialisasi pada satu berkas di `lib/` dan digunakan bersama oleh semua service.
4. Service WAJIB melempar error ketika operasi gagal. Mengembalikan data kosong sebagai pengganti error DILARANG.
5. Hook WAJIB menangkap error dari service dan menyiapkan pesan untuk pengguna.
6. Komponen WAJIB hanya menampilkan pesan error dan aksi pemulihan, misalnya tombol coba lagi.

## 5. Komponen

1. Setiap komponen WAJIB memiliki satu tanggung jawab.
2. Komponen dipecah berdasarkan tanggung jawab. Ukuran sekitar 150 baris menjadi tanda untuk meninjau kemungkinan pemecahan, bukan batas wajib.
3. Letak logika WAJIB mengikuti tabel pada akhir bagian ini. Custom hook ditempatkan sesuai Bagian 3.
4. Komponen yang hanya meneruskan props tanpa menambah tampilan, logika, atau struktur DILARANG.
5. Pemisahan komponen container (logika) dan komponen presentasional (tampilan) DISARANKAN bila tanggung jawab atau kompleksitas komponen menuntutnya.
6. Logika atau blok tampilan yang sama di dua tempat atau lebih WAJIB disatukan, dengan penempatan sesuai Bagian 3.2.
7. Berkas, fungsi, konstanta, dan tipe yang tidak terpakai DILARANG.
8. Seluruh props WAJIB memiliki tipe. Komponen WAJIB berupa function component.

| Jenis logika | Letak |
|---|---|
| Logika tampilan yang pendek dan mudah dibaca (misalnya menampilkan atau menyembunyikan sandi) | Boleh di komponen |
| Pengambilan atau perubahan data | Custom hook (WAJIB) |
| Logika yang sulit diikuti | Custom hook (WAJIB) |

## 6. Tipe dan Interface

1. Tipe dan interface (misalnya `User`, `Task`) WAJIB dipisahkan ke berkas `xxx.types.ts`, bukan ditulis di dalam berkas komponen. Tipe props boleh ditulis di berkas komponennya.
2. Penempatan berkas tipe mengikuti Bagian 3.
3. Tipe yang bersumber dari skema backend (misalnya skema basis data) WAJIB dihasilkan otomatis melalui tooling bawaan backend, dan diperbarui setiap skema berubah. Hasilnya disimpan di `lib/`.
4. Selama skema masih berstatus draf, tipe manual diizinkan dengan komentar `TODO(developer):` di atas tipe tersebut.

```ts
// TODO(developer): Ganti tipe manual ini dengan tipe hasil generate setelah skema database final.
```

5. Tipe longgar (misalnya `any` pada TypeScript) DILARANG. Gunakan tipe yang tidak diketahui (misalnya `unknown`) dan lakukan penyempitan tipe bila diperlukan.
6. Proyek WAJIB memakai pengetikan statis dengan mode paling ketat yang tersedia pada tooling proyek.

## 7. Penamaan dan Format

### 7.1 Penamaan

| Jenis | Format | Contoh |
|---|---|---|
| Komponen | PascalCase | `TaskList.tsx` |
| Hook | `useXxx` | `useTasks.ts` |
| Fungsi dan variabel | camelCase | `formatDate` |
| Konstanta | UPPER_SNAKE_CASE | `MAX_TITLE_LENGTH` |
| Tipe dan interface | PascalCase | `Task`, `UserProfile` |
| Service | `xxxService.ts` | `taskService.ts` |
| Berkas tipe | `xxx.types.ts` | `task.types.ts` |

Nama berkas WAJIB mencerminkan isinya, dengan satu komponen utama per berkas.

### 7.2 Format Kode

Format kode WAJIB mengikuti satu konfigurasi formatter yang berlaku di seluruh proyek. Penambahan formatter sebagai dependensi mengikuti Bagian 11 butir 4.

## 8. Teks UI dan Konstanta

1. Teks UI yang hanya digunakan di satu tempat WAJIB ditulis langsung pada komponen yang menggunakannya.
2. Teks UI yang digunakan di dua berkas atau lebih WAJIB ditempatkan di `constants/` atau di direktori fitur apabila hanya dipakai oleh fitur tersebut.
3. Angka batas, rute, nama tabel, dan nilai konfigurasi WAJIB berupa konstanta. Konstanta WAJIB ditempatkan di `constants/`, atau di direktori fitur apabila hanya dipakai oleh fitur tersebut.

## 9. Data dan State

1. Data server WAJIB diambil dan diubah melalui custom hook yang memanggil service, dengan pola yang seragam di seluruh proyek. Pustaka pengelolaan data hanya dipakai jika tercantum pada Tech stack di `SPEC.md`.
2. Validasi formulir dan input WAJIB menggunakan satu pendekatan atau pustaka yang seragam di seluruh proyek. Tipe DISARANKAN diturunkan dari skema validasi agar tidak ditulis ganda.
3. Setiap tampilan yang menampilkan data WAJIB menangani tiga kondisi: memuat (loading), galat (error), dan data kosong.
4. State lokal DISARANKAN ditempatkan sedekat mungkin dengan komponen yang menggunakannya. State global hanya dipakai bila ada kebutuhan yang jelas.

## 10. Keamanan dan Konfigurasi

1. Kredensial dan konfigurasi WAJIB dikelola melalui berkas `.env`. Penulisan URL, key, atau token langsung di kode DILARANG.
2. Kunci dengan hak akses penuh (misalnya service role key atau secret key) DILARANG digunakan di frontend. Frontend hanya menggunakan kunci publik.
3. Penggunaan kunci publik hanya dapat diterima apabila kontrol akses di sisi backend (misalnya Row Level Security) aktif pada seluruh sumber data. Frontend DILARANG diasumsikan sebagai lapisan pengaman akses data.
4. Data sensitif (token, data pribadi) DILARANG dicatat ke console.

## 11. Ketentuan bagi Asisten AI

1. Sebelum menulis kode, asisten WAJIB menyampaikan rencana berupa daftar berkas yang akan dibuat atau diubah beserta lokasinya, dan menunggu persetujuan.
2. Setiap permintaan penambahan fitur mencakup satu fitur. Refactor dan perbaikan bug boleh lintas fitur sebatas daftar berkas yang disetujui.
3. Asisten DILARANG mengubah berkas di luar cakupan fitur atau daftar berkas yang disetujui.
4. Asisten DILARANG menambahkan dependensi baru tanpa persetujuan tertulis.
5. Sebelum menambah teks atau konstanta ke `constants/`, asisten WAJIB memeriksa pemakaiannya. Dipakai di satu berkas berarti ditulis di berkas itu, dipakai di satu fitur berarti ditempatkan di direktori fitur.
6. Apabila permintaan bertentangan dengan dokumen ini, asisten WAJIB meminta klarifikasi dan tidak mengambil keputusan sendiri.
7. Penulisan komentar kode WAJIB mengikuti ketentuan pada Bagian 12.

## 12. Komentar Kode

### 12.1 Prinsip

Komentar DILARANG ditulis, kecuali pada salah satu dari dua kondisi pada Bagian 12.2 dan 12.3.

### 12.2 Tindakan di Luar Kendali Asisten

Komentar WAJIB ditulis apabila suatu nilai atau langkah hanya dapat dipenuhi oleh developer, misalnya:

- API key, token, atau kredensial lain.
- URL layanan backend dan nilai konfigurasi lingkungan.
- Pengaturan pada layanan eksternal (dashboard backend, penyedia deploy).
- Penggantian tipe manual dengan tipe hasil generate (Bagian 6 butir 4).

Komentar WAJIB menyebutkan apa yang harus dilakukan dan di mana. Komentar jenis ini WAJIB diawali penanda `TODO(developer):` agar mudah dicari.

```ts
// TODO(developer): Isi API_URL pada berkas .env dengan URL layanan backend.
```

### 12.3 Informasi Penting

Komentar WAJIB ditulis apabila tanpa komentar tersebut developer berpotensi salah memahami perilaku kode, misalnya:

- Keputusan implementasi yang tidak lazim.
- Ketergantungan yang tidak terlihat dari kode, seperti kebijakan akses di backend atau urutan pemanggilan.
- Efek samping atau batasan yang tidak jelas dari nama fungsi.

```ts
// Penghapusan bersifat soft delete: baris tetap ada dengan deleted_at terisi, sehingga query lain wajib memfilternya.
```

### 12.4 Larangan

Komentar DILARANG digunakan untuk:

- Mengulang atau menjelaskan hal yang sudah jelas dari kode.
- Menjelaskan nama fungsi, variabel, atau tipe.
- Pemisah atau hiasan antar bagian kode.
- Menyimpan kode yang dinonaktifkan.

### 12.5 Format

1. Komentar WAJIB singkat, maksimal dua kalimat.
2. Komentar WAJIB menjelaskan alasan atau tindakan yang diperlukan, bukan cara kerja tiap baris.
3. Apabila ragu apakah suatu komentar memenuhi 12.2 atau 12.3, komentar tersebut tidak ditulis.

## 13. Kriteria Penerimaan

Sebuah pekerjaan dinyatakan selesai apabila memenuhi seluruh syarat berikut:

| Kategori | Syarat | Acuan |
|---|---|---|
| Struktur | Direktori dan dependensi antar modul sesuai aturan | 3 |
| Data | Akses data melalui service dan hook; kondisi loading, error, dan data kosong tertangani | 4, 9 |
| Komponen | Tanggung jawab jelas; tidak ada komponen yang hanya meneruskan props; tidak ada duplikasi maupun kode yang tidak terpakai | 5 |
| Tipe | Tidak ada tipe longgar dan seluruh props bertipe; tipe manual dari skema backend hanya selama skema draf dan ditandai `TODO(developer):` | 6 |
| Format | Penamaan dan format kode sesuai aturan | 7 |
| Teks dan konstanta | Teks UI dan konstanta ditempatkan sesuai pemakaiannya; angka batas, rute, nama tabel, dan nilai konfigurasi berupa konstanta | 8 |
| Keamanan | Tidak ada kredensial yang tertanam di kode | 10 |
| Cakupan | Tidak ada dependensi baru atau perubahan berkas di luar yang disetujui | 11 |
| Komentar | Sesuai aturan, dan setiap tindakan developer ditandai `TODO(developer):` | 12 |
| Verifikasi | Pemeriksaan tipe dan build lolos; jika tidak dapat dijalankan, asisten WAJIB menyatakannya | 13 |
