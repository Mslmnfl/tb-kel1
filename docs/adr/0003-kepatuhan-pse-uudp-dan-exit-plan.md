# ADR-0003: Kepatuhan PSE & UU PDP, Keamanan Dasar, dan Exit Plan Anti Lock-In

- **Status:** Ditetapkan (untuk acuan dokumen desain & PR kelompok)
- **Konteks:** Sistem Tiket Konser Lokal berjalan secara daring pada lingkup privat, memproses data pribadi pembeli (nama, NIK, data transaksi tiket bernama) dan berinteraksi dengan *payment gateway*, sementara layanan cloud terkelola membawa risiko ketergantungan pada fitur atau format *provider* tertentu.
- **Keputusan:**
  - Memastikan pemenuhan kewajiban pendaftaran PSE lingkup privat sebelum layanan dibuka untuk pengguna serta menerapkan prinsip pelindungan data pribadi (UU PDP), termasuk tata kelola akses, rencana penanganan/notifikasi insiden, dan larangan menaruh data pribadi asli maupun kredensial/rahasia di dalam repositori.
  - Menerapkan keamanan dasar akun dan akses seperti MFA serta prinsip *least privilege* (hak akses secukupnya).
  - Menyiapkan *exit plan* sejak awal dengan membungkus aplikasi dalam *container* standar, memakai basis data/format data yang portabel, memisahkan logika bisnis dari fitur spesifik *provider*, menjaga *backup* di lokasi terpisah, serta memastikan data dapat diekspor.
- **Konsekuensi & Pertimbangan:**
  - Menjaga portabilitas dan kepatuhan sejak awal menambah sedikit disiplin dokumentasi/konfigurasi, tetapi melindungi tim dari kesulitan migrasi maupun lonjakan biaya *lock-in*/*egress* di kemudian hari.
  - Perubahan regulasi pelindungan data atau aturan PSE akan menjadi pemicu peninjauan ulang keputusan.