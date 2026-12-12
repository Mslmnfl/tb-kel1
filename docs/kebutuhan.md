# Kebutuhan Sistem – Sistem Tiket Konser Lokal (Kasus No. 8)

## 1. Workload

- **Jenis workload:** Web, karena sistem digunakan untuk mengakses informasi konser, melakukan pembelian tiket, dan pembayaran secara online.
- **Pola beban:** Lonjakan (*spike*), karena trafik meningkat secara drastis ketika penjualan tiket dibuka dan menurun setelah tiket habis terjual.
- **Waktu puncak:** Saat pembukaan penjualan tiket (*ticket war*), ketika puluhan ribu pengguna mengakses sistem secara bersamaan.
- **Sumber daya yang paling berpotensi habis:** CPU, RAM, dan jaringan karena banyaknya permintaan akses dalam waktu singkat.
- **Strategi kapasitas:** Menggunakan auto scaling untuk menyesuaikan kapasitas server, antrean atau virtual waiting room untuk mengatur pengguna, serta load balancing untuk membagi trafik.

## 2. Asumsi

| Asumsi | Nilai | Sumber / Alasan |
|---|---|---|
| Pengguna bersamaan saat puncak | 10% | Asumsi simulasi |
| Jeda antar-request | 5 detik | Asumsi |
| Waktu CPU per request | 50 ms | Asumsi jika hasil P8 belum tersedia |
| RAM aplikasi saat dibebani | Diisi sesuai hasil P8 | Pengukuran docker stats |
| Data per pengguna per bulan | 2 MB | Asumsi kebutuhan penyimpanan |
| Headroom | 30% | Cadangan kapasitas |

## 3. Tabel Kebutuhan

| Kebutuhan | 1.000 Pengguna | 10.000 Pengguna |
|---|---:|---:|
| Bersamaan saat puncak | 100 pengguna | 1.000 pengguna |
| Request per detik | 20 RPS | 200 RPS |
| vCPU (+ headroom) | 2 vCPU | 16 vCPU (4 × 4 vCPU) |
| RAM | Berdasarkan hasil P8 | Berdasarkan hasil P8 dan jumlah server |
| Disk 1 tahun (+ backup) | 48 GB | 480 GB |
| Bandwidth puncak | 32 Mbps | 320 Mbps |

### Langkah Perhitungan

**1. Pengguna bersamaan**
- 1.000 × 10% = 100 pengguna.
- 10.000 × 10% = 1.000 pengguna.

**2. Request per detik (RPS)**
- 100 ÷ 5 = 20 RPS.
- 1.000 ÷ 5 = 200 RPS.

**3. Kebutuhan vCPU**
- 1.000 pengguna: 20 × 0,05 = 1 vCPU.
- Setelah headroom: 1 × 1,3 = 1,3 → 2 vCPU.
- 10.000 pengguna: 200 × 0,05 = 10 vCPU.
- Setelah headroom: 10 × 1,3 = 13 → 16 vCPU (4 × 4 vCPU).

**4. Kebutuhan RAM**

RAM dihitung berdasarkan RAM aplikasi saat dibebani dari hasil pengukuran P8, ditambah RAM sistem operasi sebesar 500 MB, kemudian ditambah headroom 30%.

Rumus:

RAM = (RAM aplikasi + 500 MB) × 1,3.

**5. Kebutuhan disk selama satu tahun**
- 1.000 pengguna: 1.000 × 2 MB × 12 = 24 GB. Dengan backup = 48 GB.
- 10.000 pengguna: 10.000 × 2 MB × 12 = 240 GB. Dengan backup = 480 GB.

**6. Kebutuhan bandwidth**
Dengan asumsi ukuran halaman sebesar 200 KB:
- 1.000 pengguna: 20 × 200 KB × 8 = 32 Mbps.
- 10.000 pengguna: 200 × 200 KB × 8 = 320 Mbps.

## 4. Target Layanan

- **Uptime:** 99,9% untuk menjaga ketersediaan sistem.
- **Latency:** p95 halaman utama di bawah 2 detik.
- **Keandalan transaksi:** Sistem harus mencegah terjadinya penjualan tiket ganda.
- **Keamanan:** Data pribadi pembeli, termasuk nama dan NIK, harus dilindungi.
- **Pembayaran:** Status pembayaran harus tercatat secara akurat sesuai konfirmasi payment gateway.

## 5. Kebutuhan Fungsional

1. Sistem menyediakan fitur registrasi dan login pengguna.
2. Sistem menampilkan informasi konser, jadwal, harga, dan ketersediaan tiket.
3. Pengguna dapat melakukan pemesanan tiket dengan mengisi identitas berupa nama dan NIK.
4. Sistem menyediakan integrasi payment gateway untuk memproses pembayaran tiket.
5. Sistem menghasilkan tiket digital dengan identitas pemilik setelah pembayaran berhasil.
