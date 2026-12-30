# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Warga Pekalongan dan sekitarnya yang mencari tempat ngopi harian, pelajar/mahasiswa yang belajar atau berdiskusi, pekerja yang butuh kopi untuk kantor, serta pelanggan baru yang ingin mencoba sajian khas Kopi Nusa.

## Product Purpose

Situs profil dan katalog digital UMKM Kopi Nusa untuk memperkenalkan kedai, menampilkan menu dan harga, menerima pesanan ringkas via WhatsApp, serta membuka jalur kontak dan newsletter tanpa backend.

## Positioning

Kedai kopi lokal Pekalongan dengan racikan Nusantara yang berani — termasuk Kopi Duren Spesial — disajikan dalam suasana hangat untuk belajar, bekerja, dan berdiskusi.

## Operating Context

Buka setiap hari 09.00–22.00 WIB di Jl. Angkatan No. 66, Pekalongan. Pengunjung dapat melihat katalog, menambah menu ke ringkasan pesanan, lalu melanjutkan pesanan ke WhatsApp; kontak dan preferensi tersimpan di localStorage.

## Capabilities and Constraints

Lima halaman statis: Beranda, Tentang Kami, Produk, Galeri, Kontak. Katalog dinamis dari `data/products.json` dengan filter kategori dan stok. Keranjang ringkas + promo `KOPINUSA20` (diskon 20%), jam real-time WIB/WITA/WIT, mode gelap/terang, form kontak tervalidasi, newsletter, dan audio sapaan. Semua ID/class hook di `js/app.js`, `js/catalog-api.js`, `js/form.js`, `js/newsletter.js`, dan `js/script.js` wajib dipertahankan.

## Brand Commitments

Identitas warna navy-hitam dengan aksen emas pada mode terang dan gelap; hindari cokelat klise kedai kopi. Nada komunikasi membumi, autentik Pekalongan, tanpa emoji berlebihan di judul. Standar aksesibilitas WCAG 2.2 AA.

## Evidence on Hand

`assets/images/americano.jpeg`, `assets/images/kopi-duren.jpeg`, `assets/images/kopi-matcha.jpeg`, ilustrasi `assets/arsip/*.svg`, audio `assets/audio/sapaan-kedai.mp3`, serta data produk di `data/products.json`. Tidak ada testimoni, angka penjualan, atau klaim penghargaan yang boleh dikarang.

## Product Principles

- Tunjukkan menu dan suasana dengan jujur, bukan klaim kosong.
- Pesan harus terasa semudah datang langsung ke kedai.
- Bahasa dan visual membawa karakter Pekalongan tanpa jatuh ke klise.
- Semua fitur lama tetap berfungsi mulus di ponsel dan desktop.
