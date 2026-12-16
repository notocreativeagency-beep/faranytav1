# Website Faranyta Indonesia

Website statis (HTML, CSS, JavaScript). Tidak perlu server khusus atau proses build.

## Struktur
- `index.html`   : kerangka halaman, SEO (title, meta, schema.org), header dan footer
- `css/style.css`: semua gaya, warna ada di `:root` paling atas (mode terang dan gelap)
- `js/script.js` : data produk, artikel, halaman, keranjang, dan checkout WhatsApp
- `assets/`      : logo (`logo-full.jpg`, `logo-mark.jpg`)

## Cara menjalankan
Buka `index.html` di browser, atau upload seluruh folder ke hosting (Netlify, Vercel, GitHub Pages, cPanel).

## Yang perlu diganti
1. `js/script.js`, bagian `var C`: nomor WhatsApp (format 62xxxxxxxxxx) dan alamat toko.
2. `js/script.js`, bagian `var P`: produk (nama, kategori, harga, deskripsi, warna). Untuk foto asli, ganti blok `<svg>` pada fungsi `card()` dan `art()` dengan `<img src="assets/nama-foto.jpg" alt="...">`.
3. `js/script.js`, bagian `var A`: artikel SEO.
4. `index.html`: alamat, email, dan nomor di footer serta JSON-LD (`ClothingStore`).
5. Ganti `assets/logo-*.jpg` dengan file logo asli (PNG transparan atau SVG lebih tajam).

## Peta
Footer memakai tombol ke Google Maps. Untuk peta tertanam di hosting sendiri, ganti `<div class="map">` di `index.html` dengan:
`<iframe src="LINK_EMBED_GOOGLE_MAPS" width="100%" height="170" style="border:0;border-radius:20px" loading="lazy" title="Lokasi toko"></iframe>`

## Catatan
- Navigasi memakai hash (`#produk`, `#tentang`). Untuk URL bersih per halaman dan SEO lebih kuat, bisa dikembangkan ke Next.js atau Astro.
- Pembayaran masih lewat WhatsApp. Untuk payment gateway (Midtrans, Xendit) dibutuhkan backend.
