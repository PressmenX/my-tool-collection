# Project Domain Bank

Scenario seeds for generating realistic client projects. Each domain includes level-calibrated scenario ideas and the type of engineering challenge it naturally produces.

Use these as inspiration — always generate fresh, specific scenarios. Never reuse a scenario verbatim.

---

## E-Commerce & Retail

**Core challenges:** Cart logic, inventory sync, order state management, pricing rules.

| Level | Scenario Seed |
|-------|--------------|
| Pemula | Toko online kecil butuh sistem manajemen pesanan sederhana: input pesanan, update status (pending/proses/selesai), dan rekap harian |
| Mid | Marketplace dengan 2 role (seller & buyer): seller bisa upload produk & stok, buyer bisa checkout, sistem hitung total + validasi stok |
| Senior | Flash sale system: ribuan user checkout bersamaan, stok harus akurat, tidak boleh oversell, ada antrian checkout |

---

## HR & Payroll

**Core challenges:** Calculation logic, org hierarchy, leave balances, audit trails.

| Level | Scenario Seed |
|-------|--------------|
| Pemula | Sistem absensi karyawan: check-in/check-out, rekap kehadiran per bulan, export ke tabel |
| Mid | Sistem pengajuan cuti: karyawan ajukan cuti, manager approve/reject, saldo cuti terpotong otomatis, notifikasi |
| Senior | Sistem penggajian: hitung gaji + tunjangan + potongan (BPJS, pajak, keterlambatan), slip gaji per karyawan, audit log tiap perubahan |

---

## SaaS & Subscription

**Core challenges:** Multi-tenancy, billing logic, role-based access, feature gating.

| Level | Scenario Seed |
|-------|--------------|
| Pemula | Aplikasi note-taking dengan akun: user bisa register/login, buat/edit/hapus catatan pribadi |
| Mid | Task manager multi-user: workspace bisa punya banyak member, role owner/member berbeda permission, task bisa di-assign |
| Senior | Sistem subscription dengan tiers: Free/Pro/Enterprise punya limit fitur berbeda, billing monthly, upgrade/downgrade harus prorated |

---

## Fintech & Payments

**Core challenges:** Transaction integrity, balance accuracy, idempotency, audit trail.

| Level | Scenario Seed |
|-------|--------------|
| Pemula | Sistem pencatatan pengeluaran pribadi: tambah transaksi, kategorikan, lihat total per kategori bulan ini |
| Mid | Dompet digital sederhana: deposit, transfer antar user, cek saldo & histori transaksi, validasi saldo cukup |
| Senior | Sistem split-bill: buat tagihan grup, tandai siapa sudah bayar, hitung utang antar member, handle partial payment |

---

## Logistics & Delivery

**Core challenges:** Status tracking, routing, SLA enforcement, driver assignment.

| Level | Scenario Seed |
|-------|--------------|
| Pemula | Sistem tracking pengiriman: input resi, update status (diterima/proses/dikirim/sampai), tampilkan riwayat |
| Mid | Sistem dispatch kurir: order masuk → assign ke kurir → kurir update status → customer lihat tracking |
| Senior | Optimasi rute pengiriman: kurir punya kapasitas, pesanan punya deadline, sistem harus assign + urutan efisien |

---

## HealthTech

**Core challenges:** Appointment logic, role-based access, scheduling conflicts, record integrity.

| Level | Scenario Seed |
|-------|--------------|
| Pemula | Sistem booking jadwal dokter: pasien pilih dokter & waktu, sistem cek slot kosong, konfirmasi booking |
| Mid | Rekam medis sederhana: dokter bisa tambah catatan per kunjungan pasien, riwayat tersimpan, pasien bisa lihat sendiri |
| Senior | Sistem rujukan antar faskes: dokter rujuk pasien ke spesialis, sistem track status rujukan, ada batas waktu tindak lanjut |

---

## EdTech

**Core challenges:** Progress tracking, content gating, cohort management, completion logic.

| Level | Scenario Seed |
|-------|--------------|
| Pemula | Platform kuis online: admin buat soal, siswa jawab, sistem koreksi otomatis dan tampilkan skor |
| Mid | LMS sederhana: kursus punya banyak modul, siswa harus selesaikan modul sebelumnya untuk unlock berikutnya, track progress |
| Senior | Sistem sertifikasi: siswa harus lulus semua modul + ujian akhir dengan nilai minimum, sertifikat digenerate otomatis dengan data unik |

---

## Internal Tooling & DevOps

**Core challenges:** Automation, pipeline logic, configuration management, observability.

| Level | Scenario Seed |
|-------|--------------|
| Pemula | Dashboard monitoring sederhana: tampilkan status beberapa service (up/down), refresh otomatis, alert jika ada yang down |
| Mid | Sistem deployment sederhana: push trigger → jalankan test → jika pass, deploy ke staging → manual approve untuk production |
| Senior | Cost tracking infrastruktur: monitor resource usage per service, alert jika ada anomali, laporan mingguan ke tim |

---

## GovTech & Public Service

**Core challenges:** Permit workflows, audit compliance, multi-approver chains, deadline enforcement.

| Level | Scenario Seed |
|-------|--------------|
| Pemula | Sistem pengaduan warga: warga submit laporan, petugas update status, warga bisa cek status dengan nomor tiket |
| Mid | Sistem perizinan usaha: pengusaha submit dokumen, petugas verifikasi bertahap, ada deadline per tahap, notifikasi tiap update |
| Senior | Sistem lelang pengadaan: vendor submit penawaran, sistem validasi syarat, evaluasi otomatis berdasarkan kriteria, audit log lengkap |

---

## AgriTech

**Core challenges:** Time-based logic, external data integration, yield calculation, supply chain.

| Level | Scenario Seed |
|-------|--------------|
| Pemula | Catatan kebun: petani catat aktivitas harian (tanam, siram, pupuk), lihat histori per lahan |
| Mid | Sistem distribusi hasil panen: petani input stok panen, tengkulak ajukan pembelian, petani approve, stok berkurang |
| Senior | Prediksi kebutuhan stok distributor: berdasarkan data panen historis + musim, sistem rekomendasikan berapa yang perlu disiapkan distributor |

---

## Media & Content

**Core challenges:** Content moderation pipeline, recommendation logic, rights management, creator payouts.

| Level | Scenario Seed |
|-------|--------------|
| Pemula | Blog platform sederhana: user bisa publish artikel, artikel bisa di-tag, tampilkan daftar artikel terbaru |
| Mid | Platform konten dengan moderasi: konten harus di-review admin sebelum live, bisa di-reject dengan alasan, creator dapat notifikasi |
| Senior | Sistem monetisasi kreator: hitung revenue berdasarkan views + engagement, ada pembagian % platform vs kreator, disbursement bulanan |

---

## Selection Rules

When generating a 5-project list:
1. Pick 5 domains that are meaningfully different from each other
2. Calibrate each scenario to the user's declared level
3. Ensure the 5 projects cover a mix of: data management, workflow/state, user interaction, calculation/logic, and access control
4. Never present scenarios verbatim from this file — always adapt to a specific company/persona context
