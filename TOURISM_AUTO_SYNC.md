# Sinkronisasi wisata gratis Kalbar Kite

Dokumen ini menjelaskan fitur sinkronisasi destinasi wisata menggunakan layanan terbuka. Tidak membutuhkan Google Places API, API key berbayar, atau langganan.

## Sumber data

- **OpenStreetMap (Overpass API):** mencari objek bernama di wilayah Kalimantan Barat dan mengambil koordinat. Data peta diberi atribusi © OpenStreetMap contributors.
- **Wikimedia Commons:** mencari kandidat foto berdasarkan nama destinasi dan lokasi dengan beberapa variasi kueri. Kandidat harus memiliki halaman sumber, URL gambar HTTPS, dan metadata lisensi. Pencocokan nama diperiksa dari judul maupun deskripsi foto; foto yang tidak cukup cocok tidak dipasang. Halaman sumber, nama kontributor, deskripsi, dan lisensi disimpan untuk ditampilkan pada halaman detail.

Layanan publik dapat membatasi permintaan. Jika Overpass sedang sibuk, pencarian koordinat dapat dilewati sementara, tetapi pencarian foto Wikimedia tetap dilanjutkan. Fitur ini tidak melakukan scraping Google Maps.

## Jelajah wilayah di aplikasi

Halaman Wisata Alam dan Wisata Budaya menyediakan filter **Semua Kalimantan Barat** dan 14 pilihan kabupaten/kota. Filter tidak bergantung pada GPS. Data seed kini berisi 40 destinasi awal dengan cakupan semua 14 wilayah administrasi; beberapa destinasi lintas wilayah dapat muncul di lebih dari satu pilihan wilayah.

Foto yang belum tersedia di Firestore akan dicari saat halaman wisata dibuka melalui endpoint `GET /api/tourism-photo` pada Cloudflare Worker. Hasil yang memiliki lisensi dan kecocokan nama memadai disimpan pada cache lokal aplikasi agar tidak dicari ulang setiap kali halaman dibuka. Jika Commons tidak memiliki foto yang cocok, aplikasi tetap menampilkan placeholder, bukan foto tempat lain.

## Cara menjalankan

1. Pastikan Cloudflare Worker admin Kalbar Kite sudah ter-deploy dengan konfigurasi Firebase yang sekarang digunakan.
2. Buka dashboard admin Kalbar Kite dan login menggunakan akun admin.
3. Buka menu **Wisata Alam & Budaya**.
4. Jika koleksi Firestore `tourism_places` masih kosong, tekan **Impor 40 destinasi awal** terlebih dahulu.
5. Tekan **Sinkronkan data & foto gratis**, lalu konfirmasi.
6. Tunggu ringkasan hasil. Aplikasi akan menampilkan peta mini di halaman detail destinasi bila koordinat berhasil ditemukan.

Sinkronisasi memperbarui dokumen yang sudah ada. Foto yang diunggah manual tidak ditimpa. Foto dari Wikimedia Commons boleh diperbarui saat sinkronisasi berikutnya agar sumber dan lisensinya tetap tercatat. Destinasi tanpa hasil foto yang cocok akan tetap tanpa foto, bukan diberi gambar acak. Label sumber lama `Wonderful Indonesia` pada data seed yang tidak memiliki rujukan tersebut akan diganti menjadi `Data awal Kalbar Kite · perlu verifikasi` ketika sinkronisasi dijalankan.

## Mengubah destinasi sendiri

Dari dashboard admin:
- Gunakan **Tambah destinasi wisata** untuk membuat entri baru.
- Tekan **Edit** pada destinasi untuk mengganti nama, kategori, lokasi, deskripsi, tautan peta, status tayang, atau foto manual.
- Isi nama dan lokasi sejelas mungkin. Pencocokan OpenStreetMap dan Commons memakai nama serta area/lokasi.
- Pilih status **Tayang di aplikasi** agar terlihat oleh pengguna. Pilih **Draft** untuk menyimpan tanpa menayangkan.
- Tekan sinkronisasi lagi setelah mengubah nama atau menambahkan destinasi agar sistem mencoba mencari koordinat dan foto.

Data yang diubah melalui dashboard tersimpan di Firestore. JSON seed di `assets/data/west_kalimantan_tourism_seed.json` tetap menjadi cadangan awal untuk instalasi baru.

## Catatan penting

- Tidak semua destinasi Kalimantan Barat sudah dipetakan di OpenStreetMap atau memiliki foto yang cocok di Wikimedia Commons.
- Overpass adalah layanan publik bersama. Hindari menekan tombol sinkronisasi berkali-kali. Jalankan saat daftar destinasi berubah atau ketika ingin melengkapi data.
- Foto Commons memiliki lisensi masing-masing. Pertahankan atribusi dan tautan lisensi saat menggunakan atau mengolah ulang foto.
- Peta mini menggunakan OpenFreeMap style yang sudah dipakai di aplikasi; akses tile membutuhkan koneksi internet.
- Tidak ada API key rahasia baru yang perlu ditambahkan ke APK atau repository.

## Troubleshooting

- **Sinkronisasi gagal / HTTP 429 atau 503:** Overpass sedang sibuk atau membatasi trafik. Tunggu beberapa menit lalu coba lagi.
- **Koordinat tidak berubah:** nama belum ada di OpenStreetMap, atau nama objek berbeda. Coba perbaiki nama/lokasi, lalu sinkronkan ulang.
- **Foto tidak ditemukan:** Wikimedia Commons belum memiliki file yang cocok atau lisensi tidak terbaca. Unggah foto sendiri melalui Edit, atau biarkan kosong.
- **Foto tidak tampil:** pastikan koneksi internet tersedia dan buka tautan sumber foto dari halaman detail untuk memeriksa apakah file masih tersedia.

## Atribusi

- Data peta: © OpenStreetMap contributors, https://www.openstreetmap.org/copyright
- Foto: Wikimedia Commons, dengan atribusi dan lisensi per gambar yang disimpan pada dokumen destinasi.
