# Gerabah Sendang – Kasongan, Bantul (Galeri & Toko Keramik 3D)

Katalog sekaligus galeri 3D interaktif untuk kerajinan gerabah buatan tangan dari Dusun Kajen, Kasongan, Bantul, Yogyakarta. Seluruh halaman dibangun dalam satu file HTML mandiri berbasis Three.js (WebGL) dengan skala ukuran sentimeter asli, material PBR prosedural, serta pemesanan keranjang yang langsung terhubung ke WhatsApp.

Demo: https://web-gerabahku-3d.netlify.app/

## Fitur Utama

- **Studio Galeri 3D Interaktif (Three.js r128)**
  - **Mode Inspeksi 3D:** Menampilkan gerabah di atas meja putar kayu jati dan batu kapur lengkap dengan kontrol putar 360°, zoom, tombol putar otomatis, serta garis ukur tinggi (`T`) dan diameter (`Ø`) dalam sentimeter.
  - **Mode Rak Skala Asli 3D:** Menjajarkan seluruh gerabah pada rak kayu jati sesuai perbandingan ukuran aslinya (`1 unit = 10 cm`). Setiap model dapat diklik langsung di ruang 3D menggunakan *raycasting*.
  - **3 Preset Pencahayaan Studio:** Pilihan pencahayaan *Cahaya Pagi*, *Tungku Sore*, dan *Galeri* dengan pantulan softbox (`PMREMGenerator`) serta *ACES Filmic Tone Mapping*.
  - **Animasi Tutup Periuk Nasi:** Tombol buka-tutup untuk menggerakkan tutup kubah periuk secara langsung pada mode Inspeksi 3D.
- **8 Model 3D & Siluet 2D Proporsional:** Setiap item dibentuk sesuai kontur aslinya—mulai dari celengan ayam utuh hingga anglo arang berlubang angin—disertai filter kategori (*Semua*, *Dapur*, *Taman*, *Hiasan*) dan navigasi tombol panah keyboard (`←` / `→`).
- **Tekstur Keramik PBR Prosedural:** Tekstur tanah liat merah bergurat, tanah liat asap hitam, tanah tahan api, glasir celadon dengan efek *craquelure*, hingga glasir abu kayu di-render langsung lewat HTML5 Canvas tanpa file tekstur eksternal.
- **Tema Terang & Gelap:** Terbuka dalam tema terang secara default dengan tombol pengalih ke mode gelap di header yang otomatis menyesuaikan warna latar panggung 3D.
- **Keranjang Belanja & Checkout WhatsApp:** Laci keranjang dengan pengaturan jumlah barang, kalkulasi subtotal otomatis, formulir penerima, dan format pesan siap kirim ke WhatsApp.

## Katalog Produk (Skala Asli)

| No | Nama Gerabah | Kategori | Ukuran (Ø × T) | Bahan / Finishing | Harga | Detail Model 3D |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Kendi Jawa | Dapur | 18 × 27 cm | Tanah liat merah, bakar biasa | Rp85.000 | Badan kendi berongga, cincin leher, dan cerat miring |
| 2 | Cobek Bulat | Dapur | 22 × 8 cm | Tanah liat hitam, diasap | Rp55.000 | Mangkuk cobek tebal lengkap dengan ulekan (muntu) |
| 3 | Pot Tanam Lurik | Taman | 26 × 30 cm | Tanah liat merah, guratan tangan | Rp120.000 | Guratan lurik melingkar, bibir pot, dan lubang drainase |
| 4 | Anglo Arang | Dapur | 24 × 24 cm | Tanah liat tahan api | Rp95.000 | Pintu angin melengkung, sarangan arang, bongkahan arang, 3 tungku, dan pegangan |
| 5 | Periuk Nasi | Dapur | 24 × 18 cm | Tanah liat hitam, diasap | Rp105.000 | 2 kuping pegangan dan tutup kubah animasi buka-tutup |
| 6 | Celengan Ayam | Hiasan | 18 × 16 cm | Glasir celadon | Rp35.000 | Pahatan ayam utuh (jengger, pial, paruh, sayap, ekor kipas, dan celah koin) |
| 7 | Vas Leher Panjang | Hiasan | 20 × 40 cm | Glasir abu, bakar dua kali | Rp175.000 | Leher jenjang, kaki tanah mentah, dan kilau glasir abu |
| 8 | Mangkuk Sayur | Dapur | 16 × 8 cm | Glasir celadon, aman untuk makanan | Rp45.000 | Mangkuk berdinding tebal dengan kaki tanah liat mentah |

## Teknologi

- **HTML5 & CSS3:** CSS Grid, Flexbox, Custom Properties, *safe-area* layar ponsel, dan dukungan `prefers-reduced-motion`.
- **Vanilla JavaScript:** Manajemen state katalog, filter kategori, keranjang belanja, notifikasi *toast*, dan generator tautan WhatsApp.
- **Three.js (r128 via CDN):** WebGL rendering, `LatheGeometry` berdinding tebal, `MeshStandardMaterial` (PBR), `PCFSoftShadowMap`, serta proyeksi label dimensi 3D ke koordinat layar 2D.
- **Font:** Bricolage Grotesque & Literata (Google Fonts).

## Menjalankan Secara Lokal

Seluruh kode HTML, CSS, JavaScript, dan aset 3D berada dalam satu file sehingga tidak memerlukan proses instalasi *dependency* atau *build tools*:

1. Unduh atau salin file `gerabah-sendang-3d.html`.
2. Buka langsung di browser modern (Chrome, Edge, Firefox, atau Safari), atau jalankan server lokal:

```bash
python -m http.server 8000
