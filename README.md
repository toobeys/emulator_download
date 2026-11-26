Emulator [Tools]
Landing page sederhana untuk halaman download emulator NES untuk PC (Windows) dan Android.
Fitur
Tampilan responsif untuk desktop, tablet, dan mobile.
Tombol download emulator Windows dan Android.
Tombol Support Saya.
Panduan instalasi yang dapat dibuka/tutup.
HTML, CSS, dan JavaScript dalam satu file, tanpa framework atau dependensi eksternal.
File
`index.html` — landing page utama.
Konfigurasi tautan download
Buka `index.html`, lalu cari bagian konfigurasi di akhir file:
```js
const DOWNLOAD_PC = "#";
const DOWNLOAD_ANDROID = "#";
const SUPPORT_URL = "#";
```
Ganti setiap `#` dengan URL tujuan yang sesuai.
Deploy
GitHub Pages
Buat repository GitHub baru.
Upload `index.html` dan ubah namanya menjadi `index.html` (atau pastikan file landing page memang bernama `index.html`).
Upload `README.md`.
Buka Settings → Pages.
Pada Build and deployment, pilih Deploy from a branch.
Pilih branch `main` dan folder `/root`, lalu simpan.
Tunggu proses deploy selesai, kemudian buka URL Pages yang ditampilkan.
Cloudflare Pages
Buat project Pages baru.
Upload folder yang berisi `index.html` (dan `README.md` bila ingin disertakan).
Pilih deployment static tanpa build command.
Deploy, lalu buka alamat Pages.
Catatan
Pastikan tautan download sudah diisi sebelum halaman dipublikasikan.
README ini hanya menjelaskan landing page; file emulator dan ROM tidak termasuk di repository ini.
