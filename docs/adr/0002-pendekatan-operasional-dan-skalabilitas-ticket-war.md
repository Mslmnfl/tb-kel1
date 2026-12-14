# ADR-0002: Pendekatan Operasional, Skalabilitas Ticket War, dan Skema Biaya On-Demand

- **Status:** Ditetapkan (untuk acuan dokumen desain & PR kelompok)
- **Konteks:** Sistem Tiket Konser Lokal (Kelompok 1 — Kasus No. 8) menangani penjualan tiket konser/festival lokal (±10.000 tiket per acara, ±6 acara per tahun) dengan pola lonjakan trafik ekstrem saat *ticket war* dan periode relatif sepi di luar jadwal acara, serta dikerjakan oleh tim dengan SDM terbatas dan pengalaman awal di cloud.
- **Keputusan:**
  - Menggunakan layanan *container* / PaaS terkelola yang dikombinasikan dengan basis data terkelola dan penyimpanan objek (*object storage*) secara terpisah namun tetap berada di **region Indonesia yang sama** (≥ 2 AZ) agar pemisahan peran berjalan rapi tanpa menambah latensi lintas negara.
  - Menggunakan model pembayaran *on-demand* (sesuai skala beban) untuk menghindari biaya kapasitas menganggur saat sepi, dilengkapi *budget alert* serta perhitungan awal memakai kalkulator harga resmi.
  - Menghindari arsitektur yang terlalu kompleks untuk dikelola tim kecil/pemula pada tahap awal.
- **Konsekuensi & Pertimbangan:**
  - Beban pemeliharaan infrastruktur/OS bagi tim pemula menjadi lebih ringan, namun biaya dapat naik saat *ticket war* atau *egress* meningkat sehingga pemantauan anggaran wajib aktif.
  - Jika jumlah acara/tiket atau biaya bulanan/egress melampaui batas wajar, keputusan ini masuk dalam pemicu peninjauan ulang (*review trigger*).