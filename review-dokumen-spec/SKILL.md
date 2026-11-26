---
name: "review-dokumen-spec"
description: "Gunakan saat pengguna meminta review, audit, atau pengecekan dokumen spec (SPEC.md, PRD, spesifikasi fitur) sebelum dipakai untuk implementasi."
---

# Review Dokumen Spec

Tujuan: memastikan spec bisa diimplementasikan oleh developer atau AI tanpa menebak.

## Langkah
1. Baca seluruh dokumen, termasuk dokumen pendamping yang diberikan (misalnya konvensi kode). Kalau dokumen belum ada, minta dikirim.
2. Periksa:
   - **Scope**: batas tiap versi/MVP jelas, fitur lanjutan tidak bocor ke MVP.
   - **Konsistensi**: istilah, nama, aturan, dan versi tidak saling bertentangan, juga dengan dokumen pendamping.
   - **Kelengkapan**: alur utama, field wajib/opsional, validasi, kondisi kosong, loading, error, dan hak akses.
   - **Data**: entitas, relasi, urutan, dan siklus hidup data.
   - **Ambiguitas**: kalimat yang bisa ditafsirkan lebih dari satu cara.
   - **Penempatan**: isi berada di dokumen yang tepat (produk di spec, aturan kode di konvensi).
3. Pisahkan hal yang sengaja belum diputuskan dari celah yang terlewat.

## Format hasil
- Kesimpulan satu kalimat: siap diimplementasikan atau belum.
- Temuan, diurutkan: **Wajib diperbaiki**, lalu **Sebaiknya diperbaiki**. Tiap temuan berisi lokasi, masalah, dan usulan perbaikan.
- **Perlu keputusan**: pertanyaan untuk pemilik spec beserta pilihannya.

## Aturan
- Jangan mengarang requirement atau menambah fitur. Keputusan produk ada di pemilik spec.
- Jangan mengubah dokumen kecuali diminta.
- Sampaikan temuan dengan tegas dan ringkas. Kalau tidak ada masalah di suatu kategori, lewati.