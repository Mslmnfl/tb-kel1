# Pengujian Sistem — Kelompok 1 (Tiket Konser Lokal)

## Tabel 1. Kebutuhan, Skenario Uji, dan Kriteria Lulus

| Kebutuhan (P9) | Skenario uji | Kriteria lulus |
| :--- | :--- | :--- |
| Pengguna dapat mengisi dan melihat daftar tamu | Uji fungsional: buka halaman utama, simpan data valid, tampilkan daftar, serta uji input kosong / tidak valid | Semua *test case* lulus sesuai ekspektasi |
| Melayani 100 pengguna bersamaan | `k6`: 25 → 50 → 100 VU, masing-masing 1 menit (lokal `docker compose`) | p95 < 1 detik |
| Tingkat kegagalan rendah saat ramai | `http_req_failed` saat *load test* `k6` | Error rate < 1% |
| Layanan selalu dapat diakses | *Uptime monitor* ke `/health` tiap 5 menit, ≥ 24 jam | Uptime ≥ 99% |
| Pulih cepat bila ada gangguan | Hentikan DB sebentar lalu nyalakan ulang, catat waktu pulih (F.3, 3 kali uji) | MTTR < 5 menit |
```l