# ADR-0001: Pemilihan Model Layanan, Region, dan Pendekatan Arsitektur Tiket Konser Lokal

- **Status:** Diusulkan / Ditetapkan
- **Konteks:** Sistem penjualan tiket konser dan festival lokal (Kelompok 1 — Kasus No. 8, ±10.000 tiket/acara, ±6 acara/tahun) dengan lonjakan trafik saat *ticket war*, tiket bernama berbasis NIK, dan pembayaran melalui *payment gateway*, pada lingkup privat dengan tim yang baru pertama kali mengerjakan proyek cloud.
- **Keputusan:**
  - Memilih model layanan **Container / PaaS terkelola** + **database terkelola** + **object storage** di **region Indonesia** (sesuaikan *provider* dan kode *region* agar sama persis dengan `docs/keputusan.md` dan `docs/arsitektur.md`)[cite: 8, 13].
  - Menggunakan skema pembayaran *on-demand* untuk menyesuaikan lonjakan trafik saat *ticket war* serta masa sepi di luar jadwal acara, lengkap dengan *budget alert*, MFA, dan prinsip *least privilege* (pembatasan hak akses sesuai kebutuhan)[cite: 8, 13].
  - Memperhatikan pendaftaran PSE untuk layanan daring serta tata kelola perlindungan data pribadi (UU PDP) untuk data pembeli/NIK, tanpa mencantumkan data pribadi asli maupun rahasia/kredensial di dokumen[cite: 8, 13].
- **Konsekuensi & Pertimbangan:**
  - Layanan terkelola/container mengurangi beban pengelolaan server bagi tim pemula, namun semakin praktis layanan yang diurus *provider*, semakin perlu menjaga agar tidak terjebak fitur khusus satu *provider* atau biaya keluar data (*egress*)[cite: 8, 13].
  - *Exit plan* dijalankan dengan memakai format/standar terbuka (*container* dan basis data standar), menjaga logika bisnis terpisah dari fitur khusus *provider*, melakukan *backup* ke lokasi terpisah, serta memastikan data dapat diekspor[cite: 8, 13].
  - Keputusan akan ditinjau ulang apabila kapasitas acara/tiket meningkat jauh dari perkiraan, biaya atau *egress* melampaui anggaran, atau terjadi perubahan regulasi/kebutuhan layanan[cite: 8, 13].