# Redesign UI/UX Kopi Nusa — Rencana Eksekusi

**Tujuan:** Mengubah seluruh situs Kopi Nusa menjadi pengalaman editorial yang berkelas, modern, dan autentik khas Pekalongan tanpa merusak hook JavaScript, data, maupun aset yang ada.

## 5 Poin Rencana

1. **Fondasi visual & token tema** — Pertahankan palet navy-hitam dengan aksen emas, susun ulang token light/dark, tipografi display `clamp()`, ritme spasi, focus ring, dan komponen dasar yang konsisten lintas lima halaman.
2. **Hero dan beranda editorial** — Ganti hero kotak menjadi komposisi asimetris berlapis: judul display besar, foto americano sinematik, badge promo `KOPINUSA20` menyatu dengan CTA katalog, lalu menu board interaktif dan blok kunjungan kedai.
3. **Halaman pendukung berkarakter** — Rombak `tentang.html`, `produk.html`, `galeri.html`, dan `kontak.html` dengan ritme asimetris, menu list, galeri masonry, formulir dua kolom, serta copywriting Indonesia yang membumi; pertahankan Bootstrap hanya sebagai fondasi grid/accordion.
4. **Aksesibilitas, kebersihan CSS, dan debugging** — Pastikan kontras AA di dua tema, `:focus-visible`, label/alt, heading berurutan, reduced motion, tanpa horizontal overflow; tulis ulang `css/style.css` dari nol untuk membuang aturan mati dan konflik Bootstrap.
5. **Verifikasi browser & laporan** — Jalankan server lokal dan Playwright pada desktop serta mobile 375px untuk seluruh halaman, uji katalog/filter, keranjang WhatsApp, form, newsletter, tema, jam WIB/WITA/WIT, cek error konsol dan overflow, lalu laporkan hasil ringkas.
