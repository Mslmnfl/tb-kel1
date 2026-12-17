# Kebutuhan Sistem – Tiket Konser Lokal (Kasus No.8)

## 1. Workload

- **Jenis workload:** Web, karena sistem diakses pengguna melalui browser untuk melihat informasi konser, melakukan pemesanan tiket, pembayaran, dan mendapatkan tiket digital.

- **Pola beban:** Lonjakan (spike), karena jumlah pengguna meningkat secara drastis ketika penjualan tiket konser mulai dibuka.

- **Waktu puncak:** Beban tertinggi terjadi ketika penjualan tiket baru dibuka, terutama saat konser populer mulai dijual. Untuk perencanaan awal, diasumsikan beban puncak mencapai 10 kali beban normal. Angka ini merupakan asumsi desain yang perlu divalidasi menggunakan data trafik sebenarnya.

- **Sumber daya yang paling dahulu terbebani:** CPU dan jaringan, karena banyak pengguna mengakses halaman konser, melakukan pemesanan, serta mengirim permintaan pembayaran secara bersamaan. RAM juga perlu diperhatikan untuk menjaga kestabilan aplikasi.

- **Strategi kapasitas:** Menggunakan auto scaling untuk menyesuaikan jumlah replika aplikasi ketika trafik meningkat, load balancing untuk membagi permintaan pengguna, serta virtual waiting room dan antrean untuk mengendalikan lonjakan akses ketika penjualan tiket dimulai.

## 2. Asumsi

| Asumsi | Nilai | Sumber / Alasan |
|---|---|---|
| Pengguna bersamaan saat puncak | 10% | Asumsi perencanaan pengguna aktif |
| Jeda antar request | 5 detik | Asumsi rata-rata jeda permintaan pengguna |
| Waktu CPU per request | 50 ms | Asumsi karena pengukuran CPU per request P8 belum tersedia |
| RAM aplikasi saat dibebani | 23,84 MiB (≈25 MB) | Hasil pengukuran docker stats Praktikum 8 |
| RAM sistem operasi | 500 MB | Mengikuti ketentuan modul |
| Data per pengguna per bulan | 2 MB | Asumsi penyimpanan data pengguna dan transaksi |
| Ukuran satu halaman | 200 KB | Asumsi ukuran halaman untuk estimasi bandwidth |
| Headroom | 30% | Cadangan kapasitas untuk mengantisipasi peningkatan beban |

## 3. Tabel Kebutuhan

| Kebutuhan | 1.000 pengguna | 10.000 pengguna |
|---|---:|---:|
| Bersamaan saat puncak | 100 pengguna | 1.000 pengguna |
| Request per detik | 20 RPS | 200 RPS |
| vCPU (+ headroom 30%) | 2 vCPU | 4 × 4 vCPU (16 vCPU) |
| RAM | 1 GB | 4 GB (4 × 1 GB) |
| Disk 1 tahun (+ backup) | 48 GB | 480 GB |
| Bandwidth puncak | 32 Mbps | 320 Mbps |

### Langkah Perhitungan

**1. Pengguna Bersamaan**

Rumus:
Pengguna bersamaan = Total pengguna × 10%

- 1.000 pengguna: 1.000 × 10% = 100 pengguna.
- 10.000 pengguna: 10.000 × 10% = 1.000 pengguna.

**2. Request per Detik (RPS)**

Rumus:
RPS = Pengguna bersamaan ÷ Jeda antar request

- 1.000 pengguna: 100 ÷ 5 = 20 RPS.
- 10.000 pengguna: 1.000 ÷ 5 = 200 RPS.

**3. Kebutuhan vCPU**

Rumus:
vCPU kerja = RPS × Waktu CPU per request

- 1.000 pengguna: 20 × 0,05 = 1 vCPU.
- Setelah headroom: 1 × 1,3 = 1,3 → 2 vCPU.

- 10.000 pengguna: 200 × 0,05 = 10 vCPU.
- Setelah headroom: 10 × 1,3 = 13 → 16 vCPU (4 × 4 vCPU).

**4. Kebutuhan RAM**

Berdasarkan hasil pengukuran menggunakan docker stats pada Praktikum 8, penggunaan RAM aplikasi saat dibebani adalah 23,84 MiB atau sekitar 25 MB.

Rumus:
RAM = (RAM aplikasi + RAM OS) × 1,3

Perhitungan:
- RAM aplikasi = 25 MB.
- RAM OS = 500 MB.
- Headroom = 30%.

RAM = (25 + 500) × 1,3
RAM = 525 × 1,3
RAM = 682,5 MB.

Hasil tersebut dibulatkan menjadi 1 GB per mesin.

- 1.000 pengguna:
  1 mesin × 1 GB = 1 GB RAM.

- 10.000 pengguna:
  4 mesin × 1 GB = 4 GB RAM.

Dengan demikian, kebutuhan RAM adalah 1 GB untuk skenario 1.000 pengguna dan total 4 GB untuk skenario 10.000 pengguna.

Catatan: Perhitungan ini merupakan estimasi kapasitas aplikasi dan sistem operasi. Kebutuhan RAM database dihitung secara terpisah.

**5. Kebutuhan Disk**

Rumus:
Disk 1 tahun = Data awal + (Jumlah pengguna × Data per pengguna per bulan × 12)

Kemudian kapasitas digandakan untuk kebutuhan backup.

Diasumsikan data awal sebesar 0 GB untuk perhitungan pertumbuhan data selama satu tahun.

- 1.000 pengguna:
  1.000 × 2 MB × 12 = 24.000 MB ≈ 24 GB.
  Dengan backup: 24 × 2 = 48 GB.

- 10.000 pengguna:
  10.000 × 2 MB × 12 = 240.000 MB ≈ 240 GB.
  Dengan backup: 240 × 2 = 480 GB.

**6. Kebutuhan Bandwidth**

Rumus:
Bandwidth = RPS × Ukuran halaman × 8

Dengan asumsi ukuran halaman sebesar 200 KB.

- 1.000 pengguna:
  20 × 200 KB × 8 = 32.000 Kbps = 32 Mbps.

- 10.000 pengguna:
  200 × 200 KB × 8 = 320.000 Kbps = 320 Mbps.

## 4. Target Layanan

- **Uptime:** 99,9% per bulan, sehingga sistem ditargetkan memiliki ketersediaan layanan yang tinggi dan gangguan seminimal mungkin.

- **Latency:** p95 halaman utama di bawah 2 detik, artinya 95% permintaan untuk membuka halaman utama ditargetkan selesai dalam waktu kurang dari 2 detik.

Target tersebut digunakan sebagai acuan untuk mengukur performa dan ketersediaan sistem.

## 5. Kebutuhan Fungsional

1. Pengguna dapat melakukan registrasi dan login untuk mengakses layanan pemesanan tiket.
2. Pengguna dapat melihat daftar konser, informasi acara, jadwal, lokasi, dan harga tiket.
3. Pengguna dapat memilih kategori tiket dan melakukan pemesanan sesuai ketersediaan stok.
4. Sistem dapat memproses pembayaran melalui payment gateway dan memperbarui status transaksi.
5. Pengguna dapat memperoleh tiket digital setelah pembayaran berhasil, sedangkan admin dapat mengelola informasi konser dan ketersediaan tiket.
