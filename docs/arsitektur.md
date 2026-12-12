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
```

## 2. C4 Container Diagram
```mermaid
C4Container
  title Container Diagram - Sistem Tiket Konser Lokal

  Person(pembeli, "Pembeli Tiket", "Mengakses aplikasi lewat browser web atau mobile")

  Container_Boundary(platform, "Platform Tiket Konser") {
    Container(webApp, "Web / Mobile App", "Frontend", "Antarmuka katalog konser, ruang tunggu/antrean ticket war, dan checkout")
    Container(apiGateway, "API Gateway & Queue Guard", "Routing & Rate Limiting", "Menyaring lonjakan request saat ticket war dan meneruskan ke layanan inti")
    Container(orderSvc, "Ticket & Order Service", "Backend Service", "Mengelola antrean/hold kuota tiket, pembuatan order, dan validasi pembayaran")
    Container(cacheStore, "In-Memory Cache & Lock", "Redis", "Menyimpan antrean virtual, token akses ticket war, dan lock kuota sementara (TTL)")
    Container(mainDb, "Primary Database", "Relational DB", "Menyimpan data event, tiket terbit, user, dan riwayat transaksi final")
    Container(msgBroker, "Message Broker", "Event Queue", "Memproses event pembayaran sukses, penerbitan e-ticket, dan release hold expired")
  }

  System_Ext(paymentGw, "Payment Gateway", "Pemrosesan pembayaran eksternal")
  System_Ext(notifSvc, "Layanan Notifikasi", "Pengiriman e-ticket")

  Rel(pembeli, webApp, "Menggunakan", "HTTPS")
  Rel(webApp, apiGateway, "Mengirim request & status antrean", "HTTPS/JSON")
  Rel(apiGateway, orderSvc, "Meneruskan permintaan yang lolos guard", "HTTPS/gRPC")
  Rel(orderSvc, cacheStore, "Membaca/menulis antrean & lock kuota cepat", "TCP")
  Rel(orderSvc, mainDb, "Menyimpan data order & status tiket", "SQL")
  Rel(orderSvc, msgBroker, "Mempublikasikan event order / pembayaran", "AMQP/Kafka")
  Rel(orderSvc, paymentGw, "Membuat tagihan & verifikasi webhook", "HTTPS")
  Rel(msgBroker, notifSvc, "Memicu pengiriman e-ticket", "Async")
```