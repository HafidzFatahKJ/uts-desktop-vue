# Data Penjualan

Dasbor satu halaman untuk membaca data transaksi penjualan: ringkasan per kategori, grafik per tahun, dan tabel yang bisa dicari. Dibuat dengan Vue 3.

![Tampilan dasbor data penjualan](docs/gambar/tampilan.png)

## Fitur

- **Kartu kategori:** jumlah transaksi tiap kategori, dihitung dari data.
- **Grafik transaksi per tahun:** tahun diambil dari tanggal berformat `DD-MM-YYYY`.
- **Tabel:** 10 baris per halaman, bisa diurutkan lewat judul kolom.
- **Pencarian:** menyaring tabel menurut nama produk, pelanggan, atau kategori.

## Teknologi

| Bagian | Dipakai |
|---|---|
| Antarmuka | Vue 3, Vite |
| Tabel | Tabulator |
| Grafik | Chart.js, vue-chartjs |

## Menjalankan

Butuh Node.js 22.18 atau lebih baru.

```sh
npm install
npm run dev
```

Buka alamat yang muncul di terminal. Untuk versi produksi, jalankan `npm run build`.

## Data

Aplikasi membaca `public/data/penjualan.json`, berisi 120 transaksi contoh yang dibuat otomatis. Versi awalnya mengambil data dari API kampus yang sekarang sudah tidak aktif. Untuk memakai data lain, ganti berkas itu dengan susunan yang sama:

```json
{
  "ID": 1,
  "pelanggan": "Pelanggan Eko",
  "produk": { "nama": "Pulpen gel", "kategori": "Alat Tulis", "Harga": { "Jumlah": 4, "harga_satuan": 9000, "Total": 36000 } },
  "Penjualan": { "status": "Selesai", "Tanggal": "02-11-2023" }
}
```

## Tentang

Dibuat oleh Hafidz Fatah Kamaluddin Jabbar untuk UTS Pemrograman Platform Desktop, semester 3.
