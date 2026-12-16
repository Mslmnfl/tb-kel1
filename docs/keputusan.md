# Keputusan Solusi & Biaya — Sistem Tiket Konser Lokal (Kelompok 1 — Kasus No. 8)

## 1. Cek Regulasi & Penyaringan Awal (Sebelum Menghitung)
- **Kasus & lingkup:** Penjualan tiket konser dan festival lokal (±10.000 tiket per acara, ±6 acara per tahun) dengan lonjakan trafik ekstrem saat pembukaan tiket (*ticket war*) dan relatif sepi di luar periode acara, menggunakan tiket bernama berbasis NIK serta pembayaran melalui *payment gateway*. Sistem ini berada pada lingkup **Privat** (bukan instansi pemerintah/PP 71/2019, bukan fasilitas kesehatan/rekam medis/Permenkes 24/2022, dan bukan bank/POJK 11/2022).
- **Aturan regulasi pada kasus ini:**
  - **UU PDP (menyimpan data pribadi nama/NIK & transaksi):** Masuk ke **bobot kepatuhan** (memperhatikan dasar pemrosesan data, tata kelola keamanan/akses, serta rencana pelaporan insiden kegagalan pelindungan data maksimal 3×24 jam). Tidak ada data pribadi asli maupun kredensial/rahasia yang ditulis di dokumen ini.
  - **PSE (dibuka online untuk pengguna):** Menjadi **langkah wajib** (wajib terdaftar sebagai PSE lingkup privat sebelum layanan dibuka untuk pengguna).
- **Penyaringan region & kelayakan:**
  1. Memilih **region di Indonesia** agar data berada di dalam negeri, kepatuhan lebih mudah dijaga, dan latensi ke pengguna lokal rendah.
  2. Memastikan layanan yang dibutuhkan tersedia di region tersebut serta mendukung ketersediaan di **≥ 2 Availability Zone (AZ)** untuk komponen penting.
  3. Memastikan biaya dapat dihitung melalui **kalkulator harga resmi tanpa login/kartu** (acuan bulanan 730 jam/bulan, selaras dengan skenario 1.000 dan 10.000 pengguna di `docs/kebutuhan.md`).

## 2. Alternatif Solusi & Estimasi Biaya Bulanan
*Karena tim baru pertama kali mengerjakan proyek cloud dengan SDM terbatas, alternatif difokuskan pada opsi yang praktis dikelola (terutama Container/PaaS dan database terkelola) namun tetap menjaga portabilitas lewat container/standar terbuka. Ganti `[ISI ANGKA KALKULATOR RESMI]` dengan hasil kalkulator harga resmi.*

| Alternatif | Spektrum Layanan & Deployment | Region / Lokasi | Komponen Utama (Compute, DB, Storage, Egress) | Cara Bayar | Estimasi / Bulan |
| --- | --- | --- | --- | --- | --- |
| **Alternatif 1 (Rekomendasi Mudah Dikelola)** | Public Cloud · Container / PaaS terkelola + DB terkelola | Region Indonesia (`[ISI KODE REGION, mis. ap-southeast-3 / asia-southeast2]`, ≥ 2 AZ) | Container/App PaaS + DB relasional terkelola + Object storage + Egress | *On-demand* (skala sesuai beban; pantau *budget alert*) | `[ISI ANGKA KALKULATOR RESMI]` |
| **Alternatif 2** | Public Cloud · VM / IaaS + DB terkelola | Region Indonesia (`[ISI KODE REGION]`, ≥ 2 AZ) | VM/Compute instance + DB relasional terkelola + Object storage + Egress | *On-demand* (atau kombinasi *reserved* untuk basis stabil) | `[ISI ANGKA KALKULATOR RESMI]` |
| **Alternatif 3** | Provider Lokal Indonesia · VM / Container di DC RI | Data Center Indonesia | VM/Container di DC lokal + DB + Storage + Egress | Bulanan / *on-demand* sesuai paket provider | `[ISI ANGKA KALKULATOR RESMI]` |

## 3. Kriteria, Bobot (Total 100), & Matriks Keputusan (Skor 1–5)
*Skala skor: `1` = sangat kurang, `2` = kurang, `3` = cukup, `4` = baik, `5` = sangat baik. Nilai terbobot = `Skor × Bobot` (total bobot = 100).*

| Kriteria | Bobot | Alasan Bobot untuk Kasus Tiket Konser Lokal & Tim Pemula | Alternatif 1 (Skor → Nilai) | Alternatif 2 (Skor → Nilai) | Alternatif 3 (Skor → Nilai) |
| --- | --- | --- | --- | --- | --- |
| **Skalabilitas & Kemudahan Kelola (*Ticket War* + SDM Pemula)** | `25` | Lonjakan mendadak saat *ticket war*, sementara tim baru pertama kali pakai cloud | `5` → **125** | `3` → **75** | `3` → **75** |
| **Kepatuhan & Keamanan Data (UU PDP / PSE / Region RI)** | `25` | Mengelola NIK & data pribadi pembeli serta layanan online untuk pengguna | `4` → **100** | `4` → **100** | `4` → **100** |
| **Biaya Total & Efisiensi Cara Bayar** | `20` | Beban puncak musiman (±6 acara/tahun) & sepi di luar acara; hindari tagihan tak terduga | `4` → **80** | `3` → **60** | `4` → **80** |
| **Keandalan & Ketahanan (≥ 2 AZ / Backup)** | `15` | Menjaga transaksi & tiket tetap aman saat trafik tinggi dan mencegah satu titik gagal | `4` → **60** | `4` → **60** | `3` → **45** |
| **Portabilitas & Minim Lock-In (*Exit Plan*)** | `15` | Memudahkan migrasi lewat *container* & standar DB/format data bila perlu pindah | `4` → **60** | `4` → **60** | `4` → **60** |
| **Total** | **100** | — | **425** | **355** | **360** |

### Alasan Singkat Tiap Skor (1–5)
- **Alternatif 1:** Skalabilitas & kemudahan kelola `5` karena layanan *container*/PaaS terkelola mengurangi beban urusan server/OS bagi tim pemula saat lonjakan *ticket war*; kepatuhan `4` karena menempatkan data di region Indonesia & mendukung pengamanan/audit; biaya `4` karena *on-demand* cocok untuk beban yang tidak selalu ramai; keandalan `4` dengan ≥ 2 AZ; portabilitas `4` karena tetap memakai *container* & standar terbuka.
- **Alternatif 2:** Skalabilitas & kemudahan kelola `3` karena VM/IaaS menuntut pengaturan *server*/kapasitas yang lebih banyak diurus sendiri oleh tim pemula; biaya `3` jika VM dibiarkan menyala terus saat sepi tanpa pengaturan hemat.
- **Alternatif 3:** Kepatuhan `4` dan portabilitas `4` karena berada di Indonesia dan mendukung *container*/VM standar, namun skalabilitas & keandalan `3` bergantung pada ketersediaan fitur *autoscaling* dan multi-AZ pada paket layanan yang dipilih.

## 4. Uji Kepekaan (Sensitivitas ±10 Poin)
Pengujian dilakukan dengan menggeser **10 poin bobot** antar-kriteria sambil menjaga total bobot tetap **100**:

- **Uji 1 (+10 poin ke *Skalabilitas & Kemudahan Kelola* [25 → 35], -10 poin ke *Biaya Total* [20 → 10]):**
  - Alternatif 1: `(5×35) + (4×25) + (4×10) + (4×15) + (4×15)` = `175 + 100 + 40 + 60 + 60` = **435**
  - Alternatif 2: `(3×35) + (4×25) + (3×10) + (4×15) + (4×15)` = `105 + 100 + 30 + 60 + 60` = **355**
  - Alternatif 3: `(3×35) + (4×25) + (4×10) + (3×15) + (4×15)` = `105 + 100 + 40 + 45 + 60` = **350**
  - *Hasil:* **Alternatif 1** tetap berada di peringkat teratas.
- **Uji 2 (-10 poin ke *Skalabilitas & Kemudahan Kelola* [25 → 15], +10 poin ke *Biaya Total* [20 → 30]):**
  - Alternatif 1: `(5×15) + (4×25) + (4×30) + (4×15) + (4×15)` = `75 + 100 + 120 + 60 + 60` = **415**
  - Alternatif 2: `(3×15) + (4×25) + (3×30) + (4×15) + (4×15)` = `45 + 100 + 90 + 60 + 60` = **345**
  - Alternatif 3: `(3×15) + (4×25) + (4×30) + (3×15) + (4×15)` = `45 + 100 + 120 + 45 + 60` = **370**
  - *Hasil:* **Alternatif 1** tetap unggul sebagai pilihan terbaik.

## 5. Keputusan Final, Risiko Lock-In & Exit Plan, serta Kondisi Peninjauan Ulang
- **Keputusan final:** Memilih **Alternatif 1** — model layanan **Container / PaaS terkelola** + **Database terkelola** + **Object storage** di **region Indonesia** (`[ISI PROVIDER FINAL]` — `[ISI KODE REGION FINAL, samakan persis dengan docs/arsitektur.md]`), dengan cara bayar **on-demand** serta mengaktifkan *budget alert* dan pengaturan keamanan akun (*least privilege*/MFA).
- **Risiko *vendor lock-in* & *exit plan*:**
  - *Risiko:* Semakin praktis layanan yang diurus *provider*, semakin besar potensi ketergantungan pada fitur khusus *provider* dan biaya keluar data (*egress*) saat trafik besar atau migrasi.
  - *Exit plan:* Memakai **container & DB standar**, menjaga **logika bisnis terpisah** dari fitur spesifik *provider*, menyimpan **backup di tempat lain**, serta memastikan **data bisa diekspor** dalam format standar.
- **Kondisi peninjauan ulang (*review trigger*):** Keputusan ini ditinjau ulang jika jumlah acara atau tiket naik jauh dari perkiraan awal, biaya bulanan atau *egress* melampaui batas anggaran, terjadi perubahan regulasi (UU PDP / PSE), atau muncul kebutuhan performa/ketersediaan baru.

edit