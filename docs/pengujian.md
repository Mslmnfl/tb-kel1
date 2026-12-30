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

## Tabel 4. Availability dan Reliability (F.1–F.3)

| Pengukuran | Hasil | Bukti |
| :--- | :--- | :--- |
| Lama monitor (jam) dan total cek | `[ISI SETELAH 24-48 JAM]` jam, `[ISI]` cek (interval 5 menit) | Screenshot UptimeRobot/Better Stack (F.1–F.2) |
| Cek berhasil / gagal; uptime (%) | `[ISI]` berhasil / `[ISI]` gagal; `[ISI]%` | Hitungan F.2: cek berhasil ÷ total cek × 100% |
| Waktu pulih uji 1 / 2 / 3 (detik) | 20 detik / 22 detik / 21 detik | Uji 1: `11:26:53` → `11:27:13`; Uji 2: `11:31:06` → `11:31:28`; Uji 3: `11:36:37` → `11:36:58` |
| MTTR lokal (detik) | **21 detik** | `(20 + 22 + 21) ÷ 3 = 21 detik` |
| Deploy/Restart SnapDeploy: kode selain 200 (jumlah, jam) | HTTP `503` selama **58 detik** (`13:16:50` – `13:17:48`) | Screenshot `pantau.sh` ke `https://tb-kel1-783ca.containers.snapdeploy.app` |

## G.1 Tabel Target vs Hasil

### Tabel 5. Target vs Hasil

| Kriteria | Target | Hasil | Status | Catatan |
| :--- | :--- | :--- | :---: | :--- |
| Fungsional (F-01 s.d. F-07) | Semua *test case* lulus | 7 dari 7 lulus | Lulus | F-04 sempat gagal (`500`), lulus setelah perbaikan validasi tipe data |
| Kinerja (`k6`, 100 VU) | `p95 < 1000 ms` | `p95 = 40.43 ms` | Lulus | `throughput = 84.87 req/s`, titik lutut belum terlihat sampai 100 VU |
| Error rate (`k6`, 100 VU) | `< 1%` | `0.00%` | Lulus | Tidak ada permintaan gagal selama *load test* |
| Availability (`/health`, ≥ 24 jam) | Uptime ≥ 99% | `[ISI SETELAH 24-48 JAM]` | `[Lulus / Belum]` | Menunggu hasil monitor UptimeRobot/Better Stack (F.1–F.2) |
| Reliability (MTTR lokal) | `< 5 menit` (300 detik) | **21 detik** | Lulus | Rata-rata dari 3 kali uji pulih lokal (20, 22, 21 detik) |
| Restart/Redeploy SnapDeploy | Tidak ada gangguan / `< 5 menit` | `503` selama **58 detik** | Lulus | Masih di bawah 5 menit, tetapi sempat *downtime* saat container restart |

### Tabel 6. Usulan SLO Awal (Bahan P11)

| Yang diukur (SLI) | Hasil P10 | Usulan SLO awal |
| :--- | :--- | :--- |
| Uptime `/health` per bulan | `[ISI]`% (jendela 24–48 jam) | **≥ 99%** (boleh mati ±7 jam 18 menit/bulan) |
| `p95` halaman utama pada 100 VU | `40.43 ms` | **`p95 < 1000 ms`** (bisa diperketat ke `< 200 ms` pada P11) |
| Error rate saat *load test* | `0.00%` | **`< 1%`** |

## G.2 Jawaban Pertanyaan Diskusi Kelompok

1. **Dari B.6 (Pipeline menolak versi rusak):** Saat langkah `Test` gagal (merah), langkah sesudahnya yaitu `Push ke GHCR` dan `Deploy` otomatis dihentikan (tidak dijalankan), dan tombol merge PR terkunci oleh ruleset. Hal ini melindungi pengguna karena kode yang rusak atau gagal `/health` tidak akan pernah di-deploy ke lingkungan produksi.
2. **Tag hash commit + `imgURL` dan cara rollback:** Tag hash commit 7 karakter (dipasangkan dengan `imgURL`) memastikan image yang di-deploy benar-benar sama dengan image yang lolos uji di CI, tidak tertimpa oleh tag `latest` yang berubah-ubah. Jika versi baru ternyata rusak, *rollback* cukup dilakukan dengan men-deploy ulang tag hash commit sebelumnya yang sudah terbukti sehat (misalnya dengan mengubah tag image di platform deploy atau me-*revert* commit dan menjalankan pipeline kembali).
3. **OIDC tanpa kunci:** Jika menggunakan OIDC ke cloud provider, kita tidak lagi perlu menyimpan access key/secret jangka panjang di GitHub Secrets (cukup konfigurasi non-rahasia seperti role ARN / project ID / region). Klaim `sub` di dalam token OIDC mencantumkan identitas pemilik, nama repo, dan branch spesifik sehingga repo atau branch lain tidak bisa menukar token tersebut untuk mengakses kredensial cloud.
4. **Mengapa `p95` lebih tepat sebagai target daripada rata-rata:** Nilai rata-rata dapat menyembunyikan lonjakan latensi pada sebagian kecil permintaan yang sangat lambat. Sebagai contoh pada Tabel 3, saat 100 VU rata-ratanya `143.75 ms` namun pada pengujian 25 VU dan 50 VU terdapat nilai `max` hingga `4.21s` dan `5.32s` meski `p95` hanya `44.77 ms` dan `49.23 ms`. Metrik `p95` memastikan 95% pengguna mendapatkan pengalaman di bawah batas waktu yang ditentukan.
5. **Efek Neon mati 2 menit terhadap `/health` vs `/healthz`:** Karena `/health` melakukan pengecekan dalam ke database (deep health check), saat Neon mati 2 menit maka `/health` akan mengembalikan `503` sehingga monitor mendeteksi gangguan dan trafik bisa ditahan agar pengguna tidak mendapat error 500. Keuntungannya adalah deteksi kegagalan dependensi lebih akurat; kerugiannya adalah container bisa dianggap tidak sehat/di-restart berulang kali padahal masalahnya ada di database. Sebaliknya, `/healthz` (shallow check) hanya memastikan proses web masih hidup, sehingga tidak memicu restart yang tidak perlu tetapi gagal mendeteksi putusnya koneksi database.
6. **Kriteria yang belum lulus dan dugaan penyebabnya:** Untuk pengujian yang sudah selesai (fungsional setelah perbaikan F-04, performa `k6`, dan MTTR lokal 21 detik), seluruhnya sudah lulus target. Catatan khusus yang perlu diinvestigasi pada P11 adalah munculnya beberapa permintaan lambat (`max` 4–5 detik pada 25–50 VU) serta terjadinya *downtime* `503` selama 58 detik saat proses *restart/redeploy* di SnapDeploy. Sementara itu, status availability (F.1–F.2) akan ditetapkan setelah monitor berjalan 24–48 jam.