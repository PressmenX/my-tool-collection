# Spesifikasi Command

Dokumen ini mendefinisikan struktur, pola penulisan, dan nilai yang berlaku pada berkas konfigurasi *command*. Seluruh istilah dan simbol pada berkas terkait ditafsirkan sesuai ketentuan dalam dokumen ini.

## 1. Command

*Command* adalah instruksi berawalan simbol `@` yang diketik pengguna untuk menjalankan fungsi tertentu. Setiap *command* memiliki nama utama, serta dapat dilengkapi dengan nama singkat (*alias*) dan jalur cabang (*route*). Perilaku yang dijalankan mengikuti definisi *command* tersebut pada berkas *routing*.

### 1.1 Formula Dasar (*Base Formula*)

Format ini digunakan untuk *command* dengan fungsi tunggal atau sederhana.

```markdown
Name : @<cmd-name>
- Alias : @<alias-name>
- Trigger : <trigger-value> (default : allow-all)
- Load : <instruction>
- Inherit : <boolean> (default : true)
```

### 1.2 Properti (*Property*)

Pengaturan yang membentuk perilaku eksekusi *command*.

- **Name** : Memberikan nama utama sebagai identitas *command*.
- **Alias** : Memberikan nama singkat atau alternatif untuk memanggil *command*.
- **Trigger** : Menentukan mekanisme pemicu aktifnya *command*.
    
    Nilai yang valid :
    
    - command-based : Diaktifkan berdasarkan `Name` dan `Alias` saja.
    - intent-based : Diaktifkan berdasarkan maksud atau tujuan di balik teks pengguna saja.
    - allow-all : Diaktifkan melalui keduanya.
- **Load** : Instruksi yang menentukan fungsi *command*. Nilainya dapat berupa *path* berkas maupun teks perintah langsung.
- **Inherit** : Menentukan apakah *sub-command* mewarisi instruksi utama (`/`).
    
    Nilai yang valid :
    
    - *true* : Setiap *sub-command* memuat instruksi utama terlebih dahulu, lalu dilanjutkan instruksi miliknya.
    - *false* : *Sub-command* hanya memuat instruksi pada `Load` miliknya sendiri. Instruksi utama dimuat hanya jika didaftarkan di sana.

### 1.3 Load & Router

`Router` adalah `Load` lanjutan yang memisahkan fungsi dan tujuan ke dokumen atau instruksi tertentu, dan digunakan apabila *command* memiliki *sub-command*.

- Bentuk List :

```markdown
Router :
- route : /, load : <main-instruction>
- route : /<sub-command>, load : <sub-instruction>
```

- Bentuk Tabel :

```markdown
Router :
| Route          | Load                                   |
| :------------- | :----------------------------------    |
| /              | <main-instruction>                     |
| /<sub-command> | <sub-instruction>                      |
```

- **Route** : Bagian setelah nama *command* yang diawali tanda `/` dan menentukan varian pemuatan. Route `/` atau kosong memuat instruksi utama saja , sedangkan `/<sub-command>` memuat instruksi tambahannya.
- **Load** : Berisi berkas atau instruksi langsung yang menentukan fungsi *command* tersebut. Apabila `<main-instruction>` berupa berkas, nama berkasnya biasanya `index.md`.

### 1.4 Cara Akses Command di Chat

- Cara langsung :
    
    Ketik di chat dengan pola `@<command>` atau `@<command>/<sub-command>`.
    
- Cara dengan Alias :
    
    Ketik di chat dengan pola `@<alias-command>` atau `@<alias-command>/<alias-sub-command>`.
    
- Cara dengan kalimat biasa (*Intent-based*) :
    
    Ketik teks biasa dengan bahasa alami agar merujuk atau mengaktifkan *command* terkait (sesuai pengaturan `Trigger`).
    

### 1.5 Jenis-jenis Command

- **Utility:** command serbaguna yang menyediakan fungsi siap pakai dalam konteks percakapan apa pun. Pengaruhnya terbatas pada tugas yang diminta. Contoh: `@context`.
- **Module:** command yang menetapkan kerangka percakapan, meliputi arah pembahasan, peran AI, dan aturan yang wajib dipatuhi. Kerangka tersebut berlaku hingga diganti atau dihentikan. Contoh: `@challenge`.