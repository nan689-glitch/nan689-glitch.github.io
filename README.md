# CV & Portofolio — Nanda Rahma Ayu Cahyaningtyas

Website CV dan portofolio statis siap tayang menggunakan **GitHub Pages**.

## Struktur File

- `index.html` — Halaman utama portofolio (HTML, CSS, dan JavaScript dalam satu file agar mudah di-hosting).
- `.nojekyll` — Menandakan situs ini statis murni tanpa pemrosesan Jekyll di GitHub Pages.
- `project mini.html` — Salinan awal sebelum diubah menjadi `index.html` (boleh dihapus sebelum upload jika ingin repositori lebih rapi).

## Cara Upload ke GitHub Pages (Tanpa Install Git)

1. Buka [GitHub](https://github.com/) dan login ke akun Anda (`nan689-glitch`).
2. Klik tombol **+** di kanan atas → **New repository**.
3. Isi nama repositori, misalnya `cv-portofolio` (atau `nan689-glitch.github.io` jika ingin alamat utamanya langsung `https://nan689-glitch.github.io/`), pilih **Public**, lalu klik **Create repository**.
4. Di halaman repositori baru, klik **uploading an existing file**.
5. Seret dan lepas file `index.html` dan `.nojekyll` dari folder project `cv-portofolio` Anda, lalu klik **Commit changes**.
6. Masuk ke tab **Settings** → menu **Pages** (di sisi kiri).
7. Pada bagian **Build and deployment**:
   - **Source**: pilih `Deploy from a branch`
   - **Branch**: pilih `main` dan folder `/ (root)`, lalu klik **Save**.
8. Tunggu 1–3 menit lalu refresh halaman **Settings → Pages**. Link website online Anda akan muncul di bagian atas (contoh: `https://nan689-glitch.github.io/cv-portofolio/`).

## Catatan Penyesuaian

Anda dapat menambahkan proyek baru di array `projects` pada bagian `<script>` di `index.html` atau memperbarui riwayat organisasi/kepanitiaan pada bagian **Pengalaman** kapan saja.
