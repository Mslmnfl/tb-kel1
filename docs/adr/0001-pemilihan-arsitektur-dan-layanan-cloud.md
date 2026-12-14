# ADR-0001: Pemilihan Model Layanan, Region, dan Pendekatan Arsitektur Tiket Konser Lokal

- **Status:** Ditetapkan (untuk acuan dokumen desain & PR kelompok)
- **Konteks:** Sistem penjualan tiket konser dan festival lokal (Kelompok 1 — Kasus No. 8, ±10.000 tiket per acara, ±6 acara per tahun) yang menghadapi lonjakan trafik saat *ticket war*, tiket bernama berbasis NIK, serta pembayaran melalui *payment gateway*, pada lingkup privat dan dikerjakan oleh tim yang baru pertama kali menggunakan layanan cloud.
- **Keputusan:**
  - Menggunakan pendekatan berbasis *container* (selaras dengan paket aplikasi dan manifest yang ada di repositori) dipadukan dengan layanan terkelola dan penyimpanan/basis data yang terpisah di **region Indonesia** (disamakan persis dengan *provider*, kode *region*, dan komponen pada `docs/keputusan.md` dan `docs/arsitektur.md`).
  - Menggunakan skema pembayaran *on-demand* untuk menyesuaikan lonjakan trafik saat *ticket war* serta masa sepi di luar jadwal acara, dilengkapi *budget alert*, MFA, dan prinsip *least privilege* (pembatasan hak akses sesuai kebutuhan).
  - Memperhatikan pendaftaran PSE untuk layanan daring serta tata kelola pelindungan data pribadi (UU PDP) untuk data pembeli/NIK, tanpa mencantumkan data pribadi asli maupun rahasia/kredensial di dokumen atau kode.
- **Konsekuensi & Pertimbangan:**
  - Penggunaan layanan terkelola dan *container* membantu mengurangi beban pengelolaan server bagi tim dengan SDM terbatas, namun semakin praktis layanan yang dikelola *provider*, semakin penting untuk menjaga agar tidak terjebak fitur khusus satu *provider* atau biaya keluar data (*egress*).
  - *Exit plan* dijalankan dengan memakai *container* dan basis data/format data yang standar, menjaga logika bisnis terpisah dari fitur khusus *provider*, menyimpan *backup* di lokasi yang sesuai, serta memastikan data dapat diekspor.
  - Keputusan akan ditinjau ulang apabila kapasitas acara/tiket meningkat jauh di atas asumsi awal, biaya bulanan atau *egress* melewati batas anggaran, terjadi perubahan regulasi pelindungan data, atau muncul kebutuhan ketersediaan/latensi baru.