# KALAPAR — fondasi katalog dan rencana implementasi

Tagline: **Lapar? Kite Antar!**

## Status implementasi

Aplikasi memiliki entry point KALAPAR pada halaman Layanan Publik, katalog toko yang membaca Firestore, pencarian, filter kategori, menu toko, dan keranjang lokal. Data toko hanya ditampilkan jika dokumen memiliki `status: approved`. Produk dibaca dari subkoleksi toko. UI tidak membuat toko, produk, harga, rating, atau estimasi fiktif.

Keranjang saat ini hanya tersimpan selama halaman aktif. Tombol checkout sengaja belum aktif. Transaksi belum dapat dibuat sampai backend pesanan dan aturan keamanan selesai.

## Skema Firestore untuk katalog

`kalapar_merchants/{merchantId}`
- `status`: `pending | approved | rejected | suspended`
- `isActive`: boolean
- `isOpen`: boolean
- `storeName`: string
- `district`: string
- `address`: string
- `coverImageUrl`, `logoUrl`: HTTPS URL
- `description`: string
- `rating`: number yang dihitung dari ulasan terverifikasi
- `deliveryEstimate`: string yang diatur backend/admin

Subkoleksi `kalapar_merchants/{merchantId}/products/{productId}`
- `name`: string
- `description`: string
- `price`: integer rupiah
- `imageUrl`: HTTPS URL
- `category`: string
- `isAvailable`: boolean
- `isActive`: boolean
- `stock`: integer bila stok dilacak

Jangan menaruh data pribadi pemilik toko, dokumen verifikasi, nomor rekening, atau secret di dokumen publik merchant.

## Tahap backend sebelum transaksi COD diaktifkan

1. Firebase Authentication dan RBAC untuk customer, merchant, courier, dan admin. Role admin hanya dari proses administratif.
2. Cloudflare Worker TypeScript memverifikasi Firebase ID token, status merchant, kepemilikan produk, harga, stok, dan transisi status pesanan.
3. Endpoint pembuatan pesanan menghitung subtotal dan ongkir di backend; harga dari aplikasi tidak dipercaya.
4. Pesanan satu toko per transaksi, idempotency key, transaksi Firestore, audit log, dan pencegahan stok negatif.
5. Status pesanan tervalidasi: pending, accepted, rejected, searching_courier, courier_assigned, preparing, ready_for_pickup, picked_up, on_delivery, completed, cancelled.
6. COD: cash_on_delivery, unpaid sebelum diterima, dan paid hanya setelah konfirmasi kurir yang tervalidasi backend.
7. Pendaftaran merchant/kurir, unggah dokumen privat ke Firebase Storage, approval admin, dan pembatasan akses dokumen.
8. Lokasi, jarak, dan ongkir: koordinat tervalidasi, penyedia routing yang dapat dikonfigurasi, tarif di server, serta fallback bila layanan peta gagal.
9. FCM untuk perubahan status; aturan Firestore dan Storage diuji dengan Firebase Emulator.
10. Logging, rate limit, audit, monitoring, kebijakan privasi, penghapusan akun, dan pengujian integrasi.

## Aturan keamanan

- Jangan pernah membuat transaksi dari Flutter langsung ke koleksi pesanan.
- Jangan percaya harga, ongkir, total, status pembayaran, atau role yang dikirim klien.
- Merchant hanya boleh mengubah toko/produk miliknya sendiri setelah approved.
- Courier hanya boleh memperbarui pengantaran yang ditugaskan kepadanya.
- Dokumen verifikasi hanya bisa diakses pemilik dan admin yang berwenang.
- Data demo tidak boleh tampil sebagai merchant atau produk nyata.
