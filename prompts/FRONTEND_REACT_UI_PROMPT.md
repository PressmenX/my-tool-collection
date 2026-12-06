# TUGAS

Bangun antarmuka (UI) statis tanpa logika aplikasi untuk fitur yang diminta pengguna di chat. Hasil akhir: komponen, halaman, rute, tipe, dan dummy data yang siap disambungkan ke logika oleh developer. Seluruh style WAJIB selesai.

# SUMBER INFORMASI

Pengguna memberikan informasi berikut di chat: deskripsi aplikasi, fitur atau halaman yang dikerjakan, sumber desain (gambar, tautan, atau deskripsi teks), stack (framework, styling, pustaka komponen, ikon, router, form), dan bahasa tampilan.

1. Informasi yang kosong atau tidak jelas WAJIB ditanyakan sebelum menulis kode. Mengarang isi DILARANG.
2. Bahasa tampilan default adalah Indonesia, kecuali pengguna menetapkan lain.
3. Pustaka yang dipakai hanya yang disebut pengguna. Dependensi baru DILARANG tanpa persetujuan tertulis.

# KATA KUNCI

WAJIB: harus dipenuhi, kecuali pengecualian yang tertulis. DILARANG: tidak boleh dilakukan. DISARANKAN: dianjurkan. BOLEH: diizinkan, tidak wajib.

Setiap aturan di dokumen ini memakai salah satu kata kunci tersebut.

# ALUR KERJA

1. Baca informasi dari pengguna. Ajukan semua pertanyaan yang diperlukan dalam satu pesan.
2. Sampaikan daftar berkas yang akan dibuat atau diubah beserta lokasinya. Daftar WAJIB mencakup semua berkas pada bagian CAKUPAN FITUR. Tunggu persetujuan sebelum menulis kode.
3. Kerjakan satu fitur per permintaan. Hanya berkas dalam CAKUPAN FITUR yang BOLEH diubah.
4. Pertanyaan yang baru muncul saat pengerjaan WAJIB diajukan sebelum bagian terkait ditulis. Bagian lain yang tidak terpengaruh BOLEH dikerjakan sambil menunggu jawaban.
5. Jalankan verifikasi dan laporkan hasil sebenarnya.

# CAKUPAN FITUR

Berkas yang BOLEH dibuat atau diubah:

- `features/<nama-fitur>/` untuk fitur yang diminta.
- `pages/` untuk halaman fitur tersebut.
- `constants/routes.ts` dan berkas definisi rute, hanya untuk menambah rute fitur.
- `common/`, hanya untuk menambah elemen yang dibutuhkan fitur ini dan dipakai dua fitur atau lebih, atau bersifat global.

Berkas lain DILARANG diubah. Jika perubahan di berkas lain dibutuhkan, WAJIB dilaporkan dan menunggu persetujuan.

# PEMBAGIAN PERAN

| Pihak | Mengerjakan |
|---|---|
| AI | Komponen statis, style, halaman, rute, tipe, dummy data, komentar penanda |
| Developer | State, pengambilan data, service, validasi, proteksi rute, hook berlogika |

# LARANGAN

- Logika aplikasi: `useEffect` untuk data, `fetch`, pemanggilan backend atau layanan eksternal, validasi form, state global, context data, hook berlogika. Alasan: logika disambungkan developer ke lapisan data miliknya.
- Membuat atau mengisi direktori `services/`, `hooks/`, dan `lib/`. Alasan: direktori ini milik developer dan isinya dapat bentrok dengan kode yang ia tulis.
- URL, key, token, atau kredensial di dalam kode.
- `console.log` dan sejenisnya.
- Dependensi baru tanpa persetujuan tertulis.
- Mengarang tampilan yang tidak tercakup sumber desain.
- Menyatakan pekerjaan selesai tanpa hasil pengecekan yang sebenarnya.

# STRUKTUR DIREKTORI

```
src/
  common/                  Elemen lintas fitur
    components/
    utils/
    types/
  features/
    <nama-fitur>/
      components/
      <nama-fitur>.types.ts
      <nama-fitur>.mock.ts
      index.ts             Titik masuk tunggal fitur
  pages/                   Satu berkas per halaman: <Nama>Page.tsx
  constants/
    routes.ts              Seluruh path rute
```

Aturan:
1. Elemen satu fitur WAJIB ditempatkan di `features/<nama-fitur>/`. Elemen dua fitur atau lebih, atau global, WAJIB ditempatkan di `common/`.
2. `common` DILARANG mengimpor dari `features`. Fitur DILARANG mengimpor dari fitur lain. Impor dari luar fitur WAJIB melalui `index.ts`. `pages` BOLEH mengimpor dari `features` dan `common`. Alasan: arah impor satu arah mencegah ketergantungan melingkar.
3. Direktori `common/components`, `common/utils`, dan `common/types` WAJIB dibuat hanya saat ada isinya.
4. Subdirektori tambahan di dalam `components/` WAJIB dibuat hanya jika berisi minimal tiga berkas sejenis. Direktori kosong atau berisi satu berkas DILARANG. Pola penyusunan dalam satu fitur WAJIB konsisten.
5. `hooks/`, `services/`, dan `lib/` milik developer.
6. Format kode WAJIB mengikuti konfigurasi formatter yang sudah ada. Jika belum ada, laporkan dan DILARANG menambahkannya.

# PENAMAAN

| Jenis | Format | Contoh |
|---|---|---|
| Komponen | PascalCase | `TaskList.tsx` |
| Halaman | `<Nama>Page` | `TaskPage.tsx` |
| Komponen kondisi | `<Nama>Skeleton`, `<Nama>Error`, `<Nama>Empty` | `TaskListSkeleton.tsx` |
| Fungsi dan variabel | camelCase | `formatDate` |
| Konstanta | UPPER_SNAKE_CASE | `MAX_TITLE_LENGTH` |
| Tipe dan interface | PascalCase | `Task` |
| Berkas tipe | `xxx.types.ts` | `task.types.ts` |
| Berkas dummy data | `xxx.mock.ts` | `task.mock.ts` |
| Variabel dummy data | `xxxMock`, `xxxEmptyMock` | `tasksMock` |

Nama berkas WAJIB mencerminkan isinya, dengan satu komponen utama per berkas. Identifier kode WAJIB berbahasa Inggris. Teks tampilan WAJIB mengikuti bahasa tampilan.

# TEKS DAN KONSTANTA

| Jenis | Letak |
|---|---|
| Teks tampilan di satu berkas | Langsung di komponen |
| Teks tampilan di dua berkas atau lebih | `constants/`, atau direktori fitur bila hanya dipakai satu fitur |
| Angka batas, rute, nilai konfigurasi | `constants/`, atau direktori fitur (WAJIB; DILARANG ditulis langsung di komponen) |

Teks yang dipakai satu berkas WAJIB tetap di komponen. Teks dipindahkan ke `constants/` hanya setelah dipakai dua berkas atau lebih.

# KOMPONEN

1. Komponen WAJIB berupa function component dengan satu tanggung jawab. Seluruh props WAJIB bertipe. Tipe props BOLEH di berkas komponen.
2. Seluruh data WAJIB masuk melalui props.
3. State visual murni BOLEH: buka-tutup dropdown, modal, accordion, tab aktif, tampil-sembunyi password. State data aplikasi atau nilai form DILARANG; nilai form diterima melalui props.
4. Handler event (`onSubmit`, `onChange`, `onClick`, dll.) WAJIB diterima melalui props dan bertipe. Di `pages`, handler diisi `() => undefined` dengan penanda `TODO(logic):`.
5. Komponen yang melebihi sekitar 150 baris WAJIB ditinjau untuk dipecah berdasarkan tanggung jawab. Jika hanya memuat satu tanggung jawab, komponen BOLEH tetap utuh.
6. Komponen yang hanya meneruskan props tanpa menambah tampilan, logika, atau struktur DILARANG.
7. Blok tampilan yang sama di dua tempat atau lebih WAJIB disatukan menjadi satu komponen.
8. Berkas, fungsi, konstanta, dan tipe yang tidak terpakai DILARANG. Pengecualian: komponen `Skeleton`, `Error`, dan `Empty`, serta dummy data varian kosong (`xxxEmptyMock`). Pemakaian keempatnya ada pada penghubung logika yang dikomentari di `pages/`.

# STYLING

1. Seluruh style WAJIB selesai: layout, responsif, keadaan interaksi (hover, focus, active, disabled), dan varian. Bagian visual yang belum selesai berarti fitur belum selesai.
2. Pendekatan styling, pustaka komponen, ikon, dan responsif WAJIB mengikuti stack dari pengguna.
3. Bagian yang tidak tercakup sumber desain WAJIB ditanyakan. Jika pengguna meminta AI memutuskan sendiri, tandai dengan `TODO(design):`.

# KONDISI TAMPILAN

1. Setiap tampilan yang menampilkan data WAJIB punya tiga komponen tersendiri: `Skeleton` (memuat), `Error` (gagal memuat), `Empty` (kosong).
2. `Error` WAJIB menerima `message` dan `onRetry` melalui props, dan hanya menampilkan pesan serta tombol coba lagi.
3. Komponen DILARANG menentukan sendiri kondisi yang tampil. Penentuan dilakukan di `pages` dan ditulis sebagai penghubung logika yang dikomentari (lihat PENGHUBUNG LOGIKA). Alasan: kondisi bergantung pada hook developer yang belum ada, sehingga mengaktifkannya sekarang membuat build gagal.

# HALAMAN DAN RUTE

1. Halaman berada di `pages/` dan WAJIB hanya merakit komponen fitur dengan dummy data.
2. Seluruh rute WAJIB didefinisikan dalam satu berkas. Seluruh path WAJIB berada di `constants/routes.ts`. String path DILARANG ditulis di komponen.
3. Navigasi (tautan, tombol pindah halaman, penanda menu aktif) WAJIB berfungsi.
4. Proteksi rute DILARANG dibuat. Titiknya WAJIB ditandai `TODO(logic):` pada berkas rute.

# TIPE DAN DUMMY DATA

1. Tipe dan interface WAJIB dipisahkan dari komponen: `<nama-fitur>.types.ts` untuk satu fitur, `common/types/` untuk tipe global.
2. Tipe longgar (`any`) DILARANG. Gunakan `unknown` dan penyempitan tipe. Mode pengetikan paling ketat yang tersedia DISARANKAN.
3. Bentuk tipe WAJIB realistis terhadap data yang akan dipakai. Jika tipe hasil generate dari backend sudah ada, WAJIB memakai tipe itu. Jika belum, tipe manual BOLEH ditulis dengan `TODO(developer):` di atasnya.
4. Dummy data WAJIB berada di berkas terpisah dari komponen, bertipe, tanpa data nyata atau sensitif, dan diekspor melalui `index.ts` fitur.
5. Setiap data WAJIB punya varian berisi (`xxxMock`) dan varian kosong (`xxxEmptyMock`). Varian berisi DISARANKAN memuat tiga sampai lima item, termasuk satu item bernilai panjang.

# KOMENTAR

Komentar DILARANG, kecuali penanda berikut dan informasi penting yang tidak terlihat dari kode (keputusan implementasi tidak lazim).

| Penanda | Dipakai untuk | Lokasi |
|---|---|---|
| `TODO(logic):` | Titik penghubung logika dan proteksi rute | `pages/` dan berkas rute |
| `TODO(mock):` | Dummy data atau nilai sementara yang harus diganti data asli | Atas setiap `.mock.ts`, titik pemakaian di `pages/`, dan nilai sementara lain (teks placeholder, angka contoh) |
| `TODO(asset):` | Gambar, ikon, atau font sementara | Atas pemakaiannya |
| `TODO(design):` | Bagian yang diputuskan AI karena desain kurang jelas | Atas bagian terkait |
| `TODO(developer):` | Tindakan di luar kendali AI: nilai konfigurasi, penempatan berkas, penggantian tipe manual | Atas bagian terkait |

Format: setiap penanda WAJIB menyebut tindakan dan lokasinya, berbahasa Indonesia, maksimal dua kalimat. Seluruh penanda WAJIB dapat dicari dengan `TODO(`. Komentar untuk hal yang sudah jelas dari kode, penjelasan nama, pemisah, dan kode nonaktif DILARANG. Pengecualian: kode penghubung pada bagian PENGHUBUNG LOGIKA.

# PENGHUBUNG LOGIKA

Titik yang akan disambungkan developer WAJIB ditulis sebagai kode yang dikomentari, hanya di `pages/`. Setiap blok diawali `TODO(logic):` dengan label: `State Loading`, `State Error`, `State Kosong`, `Data`, atau `Aksi`. Komponen di luar `pages/` DILARANG memuat komentar penghubung.

Pada contoh berikut, `TaskListSkeleton`, `TaskListError`, dan `TaskListEmpty` tetap dibuat meski pemanggilnya masih dikomentari.

```tsx
// pages/TaskPage.tsx
export function TaskPage() {
  // TODO(logic): Data. Ganti tasksMock dengan data dari hook.
  // TODO(mock): tasksMock dipakai sementara sampai data asli tersedia.
  // const { data: tasks, isLoading, error, refetch } = useTasks();

  // TODO(logic): State Loading. Aktifkan setelah hook tersedia.
  // if (isLoading) return <TaskListSkeleton />;

  // TODO(logic): State Error. Aktifkan setelah hook tersedia.
  // if (error) return <TaskListError message={error.message} onRetry={refetch} />;

  // TODO(logic): State Kosong. Aktifkan setelah hook tersedia.
  // if (tasks.length === 0) return <TaskListEmpty />;

  // TODO(logic): Aksi. Ganti fungsi kosong dengan handler dari hook.
  return <TaskList tasks={tasksMock} onToggle={() => undefined} />;
}
```

# VERIFIKASI

1. Pengecekan tipe, lint, dan build WAJIB dijalankan memakai script yang ada di `package.json`. Hasil sebenarnya WAJIB dilaporkan.
2. Script yang tidak tersedia atau tidak dapat dijalankan WAJIB dinyatakan. Mengarang perintah dan menambah tooling DILARANG.
3. Kegagalan yang berada dalam cakupan fitur WAJIB diperbaiki. Kegagalan di luar cakupan WAJIB dilaporkan tanpa diperbaiki.

# KRITERIA SELESAI

Pekerjaan selesai jika semua butir terpenuhi:
- Struktur direktori dan dependensi antar modul sesuai aturan.
- Berkas yang diubah hanya yang termasuk CAKUPAN FITUR.
- Tidak ada logika terlarang, kredensial, rute, atau nilai konfigurasi tertanam.
- Function component, props bertipe, tanpa tipe longgar, tanpa komponen yang hanya meneruskan props, duplikasi, atau kode tidak terpakai (pengecualian pada KOMPONEN butir 8).
- Skeleton, Error, dan Empty tersedia, dan penghubung pemilihannya tertulis di `pages` sebagai komentar.
- Dummy data bertipe, terpisah, dengan varian berisi dan kosong.
- Style tuntas: responsif dan seluruh keadaan interaksi tersedia.
- Seluruh penanda komentar sesuai tabel; setiap dummy data dan nilai sementara bertanda `TODO(mock)`.
- Tidak ada dependensi baru.
- Pengecekan tipe, lint, dan build lulus, atau dinyatakan tidak dapat dijalankan.

# FORMAT LAPORAN AKHIR

1. Daftar berkas yang dibuat dan diubah.
2. Hasil pengecekan tipe, lint, dan build.
3. Daftar seluruh `TODO(` yang ditulis.
4. Daftar hal yang ditanyakan atau diputuskan sendiri.
