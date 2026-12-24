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

## 4. Contoh

### Contoh Setup

```sql
-- Reset tabel jika sudah ada
DROP TABLE IF EXISTS order_items CASCADE;
DROP TABLE IF EXISTS orders CASCADE;
DROP TABLE IF EXISTS products CASCADE;
DROP TABLE IF EXISTS customers CASCADE;

-- 1. Tabel customers
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    city VARCHAR(50),
    is_active BOOLEAN DEFAULT TRUE
);

-- 2. Tabel products
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    category VARCHAR(50),
    price NUMERIC(12, 2) NOT NULL
);

-- 3. Tabel orders
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INT REFERENCES customers(customer_id),
    order_date DATE NOT NULL,
    status VARCHAR(20) NOT NULL -- 'completed', 'pending', 'cancelled'
);

-- 4. Tabel order_items
CREATE TABLE order_items (
    item_id SERIAL PRIMARY KEY,
    order_id INT REFERENCES orders(order_id),
    product_id INT REFERENCES products(product_id),
    quantity INT NOT NULL
);

-- Insert Data Awal
INSERT INTO customers (full_name, city, is_active) VALUES
('Budi Santoso', 'Jakarta', TRUE),
('Siti Aminah', 'Bandung', TRUE),
('Andi Wijaya', 'Surabaya', TRUE),
('Rina Marlina', 'Jakarta', FALSE),
('Dedi Kurniawan', 'Yogyakarta', TRUE); -- Belum pernah order

INSERT INTO products (product_name, category, price) VALUES
('Laptop Pro', 'Elektronik', 15000000),
('Mouse Wireless', 'Elektronik', 250000),
('Meja Kerja', 'Furnitur', 2000000),
('Kursi Ergonomis', 'Furnitur', 3500000),
('Lampu Meja', 'Furnitur', 300000); -- Belum pernah terjual

INSERT INTO orders (customer_id, order_date, status) VALUES
(1, '2026-01-10', 'completed'),
(1, '2026-01-15', 'cancelled'),
(2, '2026-01-12', 'completed'),
(3, '2026-01-14', 'pending'),
(4, '2026-01-16', 'completed');

INSERT INTO order_items (order_id, product_id, quantity) VALUES
(1, 1, 1),
(1, 2, 2),
(2, 3, 1),
(3, 3, 1),
(3, 4, 1),
(4, 2, 3),
(5, 1, 1);
```

### Soal

#### Contoh Soal Building

Tampilkan detail seluruh transaksi yang sudah selesai (*status = 'completed'*), mencakup informasi ID pesanan, nama pelanggan, tanggal pesanan, nama produk, jumlah beli, dan total harga per item (*subtotal = quantity * price*). Urutkan hasil berdasarkan `order_id` menaik, lalu `product_name` secara alfabetis.

**Target Output** *(urutan sesuai)*

| order_id | full_name | order_date | product_name | quantity | subtotal |
| :-: | :-- | :-- | :-- | :-: | --: |
| 1 | Budi Santoso | 2026-01-10 | Laptop Pro | 1 | 15000000.00 |
| 1 | Budi Santoso | 2026-01-10 | Mouse Wireless | 2 | 500000.00 |
| 3 | Siti Aminah | 2026-01-12 | Kursi Ergonomis | 1 | 3500000.00 |
| 3 | Siti Aminah | 2026-01-12 | Meja Kerja | 1 | 2000000.00 |
| 5 | Rina Marlina | 2026-01-16 | Laptop Pro | 1 | 15000000.00 |

#### Contoh Soal Dengan Batasan

Tampilkan semua pelanggan aktif (*is_active = TRUE*) beserta jumlah transaksi berstatus *'completed'* yang pernah mereka lakukan (*total_completed_orders*). Pelanggan aktif yang belum pernah memiliki transaksi *'completed'* tetap wajib muncul dengan nilai **0**. Urutkan berdasarkan `full_name` secara alfabetis.

**Batasan**

- Dilarang menggunakan SUBQUERY (baik di dalam SELECT, FROM, maupun WHERE).
- Dilarang menggunakan UNION atau UNION ALL.

**Target Output** *(urutan sesuai)*

| full_name | city | total_completed_orders |
| :-- | :-- | :-: |
| Andi Wijaya | Surabaya | 0 |
| Budi Santoso | Jakarta | 1 |
| Dedi Kurniawan | Yogyakarta | 0 |
| Siti Aminah | Bandung | 1 |

#### Contoh Soal Fixing

Query di bawah ini bertujuan menampilkan total pendapatan (*total_revenue*) per kategori produk hanya untuk transaksi berstatus *'completed'*, termasuk kategori yang belum terjual sama sekali. Namun, query ini menghasilkan data yang salah atau tidak sesuai harapan.

```sql
SELECT
    p.category,
    SUM(p.price * oi.quantity) AS total_revenue
FROM products p
LEFT JOIN order_items oi ON p.product_id = oi.product_id
LEFT JOIN orders o ON oi.order_id = o.order_id
WHERE o.status = 'completed'
GROUP BY p.category;
```

**Tugas Anda**

Perbaiki query tersebut agar akurat (nilai pendapatan menjadi **0.00** jika tidak ada penjualan *'completed'*). Urutkan berdasarkan `category` secara alfabetis.

**Target Output** *(urutan sesuai)*

| category | total_revenue |
| :-- | --: |
| Elektronik | 30500000.00 |
| Furnitur | 5500000.00 |

#### Contoh Soal Optimizing 

Query di bawah ini sudah berjalan dengan benar dan menghasilkan output sesuai target, tetapi strukturnya kurang efisien karena memanggil dan memfilter tabel karyawan berulang kali serta menggunakan subquery bertumpuk. Rapikan dan optimalkan query ini menggunakan **Multiple CTEs** agar lebih bersih dan mudah dibaca.

```sql
SELECT d.nama_departemen, sub.total_karyawan, sub.rata_gaji
FROM departemen d
JOIN (
    SELECT id_departemen,
           COUNT(*) AS total_karyawan,
           (SELECT AVG(gaji) FROM karyawan k2
            WHERE k2.id_departemen = k1.id_departemen AND k2.status = 'aktif') AS rata_gaji
    FROM karyawan k1
    WHERE k1.status = 'aktif'
    GROUP BY id_departemen
) sub ON d.id_departemen = sub.id_departemen
ORDER BY sub.rata_gaji DESC;
```

**Target Output** *(urutan sesuai)*

| nama_departemen | total_karyawan | rata_gaji |
| :-- | :-: | --: |
| Teknologi Informasi | 2 | 13500000 |
| Keuangan | 1 | 11000000 |
| Pemasaran | 1 | 10000000 |

#### Contoh Soal Extending 

Saat ini sudah ada query untuk menampilkan nama dan gaji seluruh karyawan:

```sql
SELECT nama, gaji
FROM karyawan
ORDER BY gaji DESC;
```

Perluas query di atas agar memenuhi tiga kebutuhan baru berikut:

- Tambahkan kolom *peringkat_gaji* menggunakan **RANK() OVER**.
- Tampilkan hanya tiga karyawan dengan gaji tertinggi.
- Urutkan hasil berdasarkan *peringkat_gaji* menaik.

**Target Output** *(urutan sesuai)*

| nama | gaji | peringkat_gaji |
| :-- | --: | :-: |
| Dina | 18000000 | 1 |
| Budi | 16000000 | 2 |
| Sari | 15000000 | 3 |
