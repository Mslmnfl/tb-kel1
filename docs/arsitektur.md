# Arsitektur Sistem — Sistem Tiket Konser Lokal (Kelompok 1 — Kasus No. 8)

## 1. Ringkasan Keputusan & Keselarasan Arsitektur
Dokumen ini merancang arsitektur **Sistem Tiket Konser Lokal** (Kelompok 1 — Kasus No. 8: penjualan tiket konser/festival lokal ±10.000 tiket per acara, ±6 acara per tahun, lonjakan trafik saat pembukaan tiket/*ticket war*, tiket bernama berbasis NIK, serta pembayaran melalui *payment gateway*).

- **Cakupan saluran pengguna:** Berfokus pada **aplikasi berbasis Website** (tanpa aplikasi *mobile* terpisah) dan menggabungkan tampilan antarmuka serta pemrosesan logika bisnis di dalam satu aplikasi web berbasis *container* agar ringkas, mudah diuji, dan realistis diselesaikan tepat waktu oleh tim pemula dengan SDM terbatas.
- **Provider & kode region final:** `[ISI PROVIDER FINAL]` — `[ISI KODE REGION FINAL, mis. ap-southeast-3 atau asia-southeast2]` *(wajib sama persis dengan `docs/keputusan.md` dan `docs/adr/`)*
- **Model layanan & pembayaran:** *Container* / PaaS terkelola + *database* relasional terkelola + *object storage* di **region Indonesia** (≥ 2 Availability Zone / AZ) dengan skema pembayaran **on-demand** (menyesuaikan lonjakan *ticket war* dan masa sepi di luar acara).

---

## 2. Diagram Kontainer (C4 Container — Arsitektur Web Terpadu)

```mermaid
C4Container
  title Container Diagram - Sistem Tiket Konser Lokal (Web Terpadu)

  Person(pembeli, "Pembeli Tiket & Panitia", "Mengakses katalog konser, antrean, pemesanan tiket (NIK), dan verifikasi lewat browser web")

  Container_Boundary(platform, "Platform Tiket Konser (Region Indonesia · ≥ 2 AZ)") {
    Container(lb, "Load Balancer / Entry Point", "Managed HTTPS Entry", "Membagi trafik masuk ke instans aplikasi web di ≥ 2 AZ dan menjaga koneksi HTTPS")
    Container(webApp, "Web Application (Monolith Container)", "PHP / Container PaaS (Multi-AZ)", "Menangani tampilan web, katalog konser, validasi NIK & kuota tiket, serta webhook pembayaran dalam satu aplikasi terpadu")
    Container(mainDb, "Primary Relational Database", "Managed PostgreSQL (Multi-AZ)", "Menyimpan data acara, kuota tiket, pesanan, tiket terbit (NIK), dan riwayat transaksi")
    Container(objStorage, "Object Storage & Backup", "Managed Object Storage", "Menyimpan poster konser, berkas e-ticket/arsip ekspor, dan cadangan data secara terpisah")
  }

  System_Ext(paymentGw, "Payment Gateway", "Pemrosesan pembayaran eksternal & pengiriman notifikasi status bayar (webhook)")

  Rel(pembeli, lb, "Mengakses website", "HTTPS")
  Rel(lb, webApp, "Meneruskan permintaan ke instans sehat di AZ A / AZ B", "HTTPS/HTTP")
  Rel(webApp, mainDb, "Membaca/menulis data tiket, kuota, dan transaksi", "SQL (TLS)")
  Rel(webApp, objStorage, "Mengunggah/mengambil aset acara & arsip ekspor", "HTTPS")
  Rel(webApp, paymentGw, "Membuat tagihan pembayaran", "HTTPS")
  Rel(paymentGw, lb, "Mengirim konfirmasi status pembayaran (webhook)", "HTTPS")