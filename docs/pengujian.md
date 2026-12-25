# Pengujian Sistem — Kelompok 1 (Tiket Konser Lokal)

## Tabel 1. Kebutuhan, Skenario Uji, dan Kriteria Lulus

| Kebutuhan (P9) | Skenario uji | Kriteria lulus |
| :--- | :--- | :--- |
| Pengguna dapat mengisi dan melihat daftar tamu | Uji fungsional: buka halaman utama, simpan data valid, tampilkan daftar, serta uji input kosong / tidak valid | Semua *test case* lulus sesuai ekspektasi |
| Melayani 100 pengguna bersamaan | `k6`: 25 → 50 → 100 VU, masing-masing 1 menit (lokal `docker compose`) | p95 < 1 detik |
| Tingkat kegagalan rendah saat ramai | `http_req_failed` saat *load test* `k6` | Error rate < 1% |
| Layanan selalu dapat diakses | *Uptime monitor* ke `/health` tiap 5 menit, ≥ 24 jam | Uptime ≥ 99% |
| Pulih cepat bila ada gangguan | Hentikan DB sebentar lalu nyalakan ulang, catat waktu pulih (F.3, 3 kali uji) | MTTR < 5 menit |

## Tabel 2. Hasil Uji Fungsional (D.2–D.3)

| ID | Langkah | Diharapkan | Aktual | Status |
| :--- | :--- | :--- | :--- | :--- |
| F-01 | Buka halaman utama (`/`) | 200, judul tampil | 200 | Lulus |
| F-02 | Simpan nama "Ani" (`POST /tamu`) | 302, Ani muncul di daftar | 302 | Lulus |
| F-03 | Simpan nama kosong (`nama=`) | ditolak, 400 | 400 | Lulus |
| F-04 | Kirim `nama[]=x` (`POST /tamu`) | ditolak, 400 | 500 (sebelum perbaikan); 400 (sesudah perbaikan) | Gagal; lulus setelah PR #... |
| F-05 | Buka `/tidak-ada` | 404 | 404 | Lulus |
| F-06 | `/health` saat DB normal | 200, `{"status":"ok","db":"ok"}` | 200, `{"status":"ok","db":"ok"}` | Lulus |
| F-07 | `/health` saat DB mati (lokal) | 503, tanpa detail rahasia | 503, `{"status":"error","db":"gagal"}` | Lulus |

## Tabel 3. Hasil Load Test (`k6` ke `docker compose` Lokal)

| VU | Rata-rata (ms) | p95 (ms) | Throughput (req/s) | Error rate (%) | THRESHOLDS |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 (smoke) | 19.87 | 23.20 | 0.94 (0.938919/s) | 0.00% | ✓ `'p(95)<1000'` p(95)=23.2ms; `'rate<0.01'` rate=0.00% |
| 25 | 66.68 | 44.77 | 22.64 (22.643871/s) | 0.00% | ✓ `'p(95)<1000'` p(95)=44.77ms; `'rate<0.01'` rate=0.00% |
| 50 | 78.76 | 49.23 | 44.40 (44.402341/s) | 0.00% | ✓ `'p(95)<1000'` p(95)=49.23ms; `'rate<0.01'` rate=0.00% |
| 100 | 143.75 | 40.43 | 84.87 (84.87065/s) | 0.00% | ✓ `'p(95)<1000'` p(95)=40.43ms; `'rate<0.01'` rate=0.00% |

### Catatan Kewajaran & Titik Lutut (E.4)
- **THRESHOLDS:** Seluruh tingkat beban lulus (`p(95) < 1000 ms` dan `http_req_failed < 1%`).
- **Cek kewajaran (`req/s ≈ VU ÷ (1 + avg detik)`):**
  - 1 VU: $1 \div (1 + 0.01987) \approx 0.98\text{ req/s}$ (terukur: `0.94/s`).
  - 25 VU: $25 \div (1 + 0.06668) \approx 23.44\text{ req/s}$ (terukur: `22.64/s`).
  - 50 VU: $50 \div (1 + 0.07876) \approx 46.35\text{ req/s}$ (terukur: `44.40/s`).
  - 100 VU: $100 \div (1 + 0.14375) \approx 87.43\text{ req/s}$ (terukur: `84.87/s`).
- **Titik lutut:** *Throughput* masih naik sebanding dengan jumlah VU (`0.94 → 22.64 → 44.40 → 84.87 req/s`), `p95` tetap jauh di bawah `1000 ms`, dan *error rate* tetap `0.00%`, sehingga **titik lutut belum terlihat sampai 100 VU**.
- **Perbandingan `max` vs `p95`:** Pada 25 VU (`max=4.21s`, `p95=44.77ms`) dan 50 VU (`max=5.32s`, `p95=49.23ms`) terlihat beberapa permintaan menunggu cukup lama meski mayoritas sangat cepat — disimpan sebagai bahan investigasi untuk P11.