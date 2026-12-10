# Command Routing

## Formula

- **Pola perintah:** `<command|alias>[/<route>]` atau `<natural-intent>`
- **Aturan pemuatan:**
  - Jika `<route>` kosong atau `/` → muat `prompts/<command>/index.md`
  - Jika `<route>` diisi (misalnya `/postgres`) → muat `prompts/<command>/index.md` lalu tambahkan `prompts/<command><route>.md`
  - Jika dipicu lewat *intent* → petakan niat pengguna ke `<command>` dan `<route>` yang sesuai sebelum memuat file

## Command list

### `@challenge`

- **Alias:** `@ch`
- **Trigger:** `@challenge`, alias, *intent-based*

| Route | Load |
| :--- | :--- |
| `/` | `prompts/@challenge/index.md` |
| `/postgres` | `prompts/@challenge/index.md`, `prompts/@challenge/postgres.md` |

## Cara Pakai di Chat

- **Panggilan langsung:** Ketik `@challenge` untuk memulai sesi tantangan utama.
- **Panggilan dengan alias:** Ketik `@ch` sebagai bentuk singkat dari perintah utama.
- **Panggilan dengan topik lanjutan:** Ketik `@challenge/postgres` atau `@ch/postgres` untuk memuat aturan utama beserta spesifikasi lanjutan PostgreSQL.
- **Panggilan berbasis niat (*intent-based*):** Tuliskan maksud latihan secara alami (contoh: *"Mulai sesi tantangan SQL murni PostgreSQL"*).