# Kopi Nusa — Website Profil & Katalog Digital UMKM

Platform profil usaha dan katalog produk digital berbasis web untuk **Kopi Nusa**, UMKM kedai kopi lokal asal Pekalongan. Dibangun dengan antarmuka modern yang responsif, mendukung mode gelap/terang, serta dilengkapi fitur pemesanan langsung ke WhatsApp tanpa ketergantungan backend.

- **Repositori:** https://github.com/rofiihsan99/Kopi-nusa
- **Live Demo:** https://rofiihsan99.github.io/Kopi-nusa/

---

## Fitur Utama

- **Navigasi 5 Halaman Terpadu:** Beranda (`index.html`), Tentang Kami (`tentang.html`), Produk (`produk.html`), Galeri (`galeri.html`), dan Kontak (`kontak.html`).
- **Katalog Produk Dinamis (`data/products.json`):** Memuat daftar menu kopi dan produk unggulan menggunakan `fetch()` dengan filter kategori, indikator ketersediaan stok, serta informasi harga promo.
- **Tema Adaptif & Jam Operasional Real-Time:** Pengaturan *Dark/Light Mode* yang tersimpan otomatis di `localStorage` serta penunjuk waktu operasional Indonesia (**WIF**, **WITA**, **WIT**).
- **Keranjang Ringkas & Order WhatsApp:** Ringkasan pesanan interaktif yang meneruskan detail pesanan pelanggan langsung ke WhatsApp kedai.
- **Form Kontak & Newsletter:** Validasi input sisi klien, pratinjau pesan sebelum dikirim, dan penyimpanan riwayat lokal melalui `localStorage`.

---

## Teknologi yang Digunakan

- **Struktur & Gaya:** HTML5 Semantik, CSS3 (Custom Properties), Bootstrap 5.3.8
- **Interaktivitas & Data:** Vanilla JavaScript (ES6+), JSON, Web Storage API (`localStorage`)

---

## Struktur Direktori

- `assets/` - Gembar produk (JPEG), ilustrasi Vektor (SVG), dan audio sapaan kedai (MP3)
- `css/style.css` - Stylesheet utama & variabel tema
- `data/products.json` - Data katalog menu & harga produk
- `js/` - Modul JavaScript (`app.js`, `catalog-api.js`, `form.js`, `newsletter.js`, `script.js`)
- `*.html` - Home, Tentang Kami, Produk, Galeri, dan Kontak

---

## Cara Menjalankan Secara Lokal

1. `git clone https://github.com/rofiihsan99/Kopi-nusa.git`
2. `cd Kopi-nusa`
3. Jalankan via Live Server VS Code atau `python3 -m http.server 8000` lalu buka `http://localhost:8000`
