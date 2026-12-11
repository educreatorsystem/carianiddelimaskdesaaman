# PWA Sistem Carian ID DELIMa — SK Desa Aman

Pakej ini boleh terus dimuat naik ke GitHub Pages dan dipasang sebagai PWA pada Android serta iPhone/iPad.

## Maklumat sistem
- **Sekolah:** SEKOLAH KEBANGSAAN DESA AMAN
- **URL CSV:** `https://docs.google.com/spreadsheets/d/e/2PACX-1vQU8D4G9TUr9yZ3LK_go1whLsgIELxc4UkHGKXINvTxJ7OCpMBKoPf7CCwygNxhCQhn1pphzz6VrPWt/pub?gid=824754415&single=true&output=csv`
- **Susunan kolum:** `Emel | Nama | Tahun/Tingkatan | Kelas`
- **Lencana:** `https://iili.io/oI0FqYX.md.png`

Sistem ini menyokong struktur 4 kolum di atas. Kolum No. KP dan Password tidak diperlukan; bahagian pengesahan akan disembunyikan apabila data tersebut tiada.

## Fail utama
- `index.html`
- `manifest.webmanifest`
- `service-worker.js`
- `offline.html`
- `.nojekyll`

## Deploy ke GitHub Pages
1. Ekstrak ZIP.
2. Muat naik semua fail ke root repository GitHub.
3. Settings → Pages → Deploy from a branch.
4. Pilih `main` dan `/ (root)`.

## Android
Buka URL GitHub Pages dalam Chrome/Edge dan pilih **Install app / Pasang**.

## iPhone/iPad
Buka URL dalam Safari → **Share / Kongsi → Add to Home Screen / Tambah ke Skrin Utama**.

## Keselamatan
Service worker tidak cache Google Sheets/CSV murid. Carian memerlukan internet.
