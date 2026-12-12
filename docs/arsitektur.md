# Arsitektur Sistem Tiket Konser Lokal (Kelompok 1 - Kasus No. 8)

## 1. C4 Context Diagram
```mermaid
C4Context
  title System Context Diagram - Sistem Tiket Konser Lokal (Ticket War)

  Person(pembeli, "Pembeli Tiket", "Pengguna yang mencari jadwal, antre ticket war, memilih kursi/kuota, dan membayar tiket")
  Person(admin, "Admin / Penyelenggara", "Mengatur event konser, kuota tiket, harga, dan memantau penjualan")

  System(ticketSystem, "Sistem Tiket Konser Lokal", "Menangani antrean ticket war tinggi, reservasi kuota/kursi, dan manajemen pesanan")

  System_Ext(paymentGw, "Payment Gateway", "Memproses pembayaran digital / VA / e-wallet dan mengirim status transaksi")
  System_Ext(notifSvc, "Layanan Notifikasi", "Mengirim e-ticket, kode booking, dan konfirmasi pembayaran via email/WA")

  Rel(pembeli, ticketSystem, "Menjelajah konser, masuk antrean ticket war, reservasi & bayar")
  Rel(admin, ticketSystem, "Mengelola event, kuota tiket, dan laporan")
  Rel(ticketSystem, paymentGw, "Meminta transaksi & menerima callback pembayaran")
  Rel(ticketSystem, notifSvc, "Mengirim e-ticket dan notifikasi status pesanan")
a
