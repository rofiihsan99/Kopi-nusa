# Kopi Nusa

Website profil usaha dan katalog menu statis untuk **Kopi Nusa**, kedai kopi lokal di Jl. Angkatan No. 66, Pekalongan. Dibangun menggunakan HTML5 semantik, CSS3, Bootstrap 5.3.8, dan Vanilla JavaScript tanpa ketergantungan backend.

- **Repositori:** https://github.com/rofiihsan99/Kopi-nusa
- **Live Demo:** https://rofiihsan99.github.io/Kopi-nusa/

## Fitur Utama

- **Navigasi 5 Halaman:** Beranda (`index.html`), Tentang Kami (`tentang.html`), Produk (`produk.html`), Galeri (`galeri.html`), dan Kontak (`kontak.html`).
- **Katalog Produk (`data/products.json`):** Memuat daftar menu kopi via `fetch()` lengkap dengan filter kategori, indikator ketersediaan stok, serta informasi harga promo (`KOPINUSA20`).
- **Tema Dark/Light & Jam Lokal:** Pengaturan mode gelap (navy-hitam aksen emas) dan mode terang yang tersimpan di `localStorage`, dilengkapi jam operasional real-time (**WIB**, **WITA**, **WIT**).
- **Keranjang Ringkas & Order WhatsApp:** Ringkasan pesanan langsung dari halaman katalog yang diteruskan otomatis ke pesan WhatsApp kedai.
- **Form Kontak & Newsletter:** Validasi input sisi klien, pratinjau pesan sebelum dikirim, dan penyimpanan riwayat lokal di `localStorage`.

## Struktur Proyek

- `assets/` — Foto menu kopi (`images/`), ilustrasi vektor (`arsip/`), dan audio sapaan kedai (`audio/`).
- `css/style.css` — Stylesheet kustom, variabel tema Dark/Light mode, dan penyesuaian tata letak responsif.
- `data/products.json` — Sumber data katalog menu, kategori, status stok, dan harga.
- `js/` — Modul JavaScript (`app.js`, `catalog-api.js`, `form.js`, `newsletter.js`, `script.js`).
- `index.html`, `tentang.html`, `produk.html`, `galeri.html`, `kontak.html` — Halaman utama situs.

## Menjalankan Secara Lokal

1. Clone repositori:
   `git clone https://github.com/rofiihsan99/Kopi-nusa.git`
2. Masuk ke folder proyek:
   `cd Kopi-nusa`
3. Jalankan melalui server lokal agar `fetch()` pada `data/products.json` berjalan normal:
   `python3 -m http.server 8000`
4. Buka `http://localhost:8000` di browser.
