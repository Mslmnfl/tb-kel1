# Sistem Tiket Konser Lokal
Kelompok 1 (Kasus No. 8)

Platform penjualan tiket konser dan festival lokal (±10.000 tiket per acara, ±6 acara per tahun) yang menangani lonjakan trafik ekstrem saat pembukaan tiket (*ticket war*), pencatatan tiket bernama berbasis NIK, serta integrasi *payment gateway*.

## Anggota
| NIM | Nama | Peran (Tabel 0) |
|---|---|---|
| 24161562050 | Laily Ane Trihapsari | Analis Kebutuhan (`docs/kebutuhan.md`) |
| 24161562052 | M. Aslam Naufal | Analis Solusi & Biaya (`docs/keputusan.md` + *spreadsheet* matriks) + 1 ADR utama (`docs/adr/`) |
| 24161562060 | Atha Yahabibi | Perancang Diagram (`docs/arsitektur.md` + `README.md`) |

## Aplikasi dasar
Buku tamu dari repo `cc-NIM-app` milik `[MOHAMMAD ASLAM NAUFAL]`, dipilih karena struktur kodenya paling rapi, sudah berjalan lancar dengan `docker compose` (P7), dan manifest `k8s/app.yaml`-nya sudah teruji di klaster `kind` (P8).

## Cara menjalankan
- Docker compose (P7): `docker compose up -d --build`, buka `localhost:8080`
- Kubernetes (P8): manifest di `k8s/app.yaml`

## Dokumen desain
- [Kebutuhan](docs/kebutuhan.md)
- [Arsitektur](docs/arsitektur.md)
- [Keputusan](docs/keputusan.md)
- [ADR](docs/adr/)