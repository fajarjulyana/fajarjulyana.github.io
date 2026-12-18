# fajarjulyana.github.io

Repositori situs portofolio pribadi **Fajar Julyana**, berisi profil singkat, perjalanan profesional, keahlian, daftar proyek terbaru dari GitHub, serta informasi kontak.

## Ringkasan Proyek

* Situs statis berbasis HTML, CSS, dan JavaScript yang dirancang untuk di-hosting di GitHub Pages.
* Mendukung multi-bahasa (`id`, `en`, `ru`, `pl`, `ar`, `su`) termasuk tata letak RTL untuk bahasa Arab.
* Menampilkan linimasa pengalaman, bilah keahlian, dan integrasi pengambilan 10 repositori terbaru dari GitHub API.
* Menyertakan entri **Perintis Software Umum — George Syntax** (mulai November 2026) yang mengarah ke toko digital di `https://georgesyntax.site/toko`.

## Struktur Berkas

* `index.html`: Kerangka halaman, navigasi, pemilih bahasa, dan bagian konten utama.
* `style.css`: Tata letak responsif, animasi, gaya *timeline*, serta dukungan RTL.
* `script.js`: Logika pergantian bahasa, *render* pengalaman/keahlian, dan pengambilan proyek dari GitHub.
* `translations.js`: Kamus terjemahan antarmuka dan konten dinamis.
* `photo.png` dan `wavemaster.png`: Aset gambar pendukung di repositori.
* `assets/public/`: Lokasi berkas ikon dan manifes web bila digunakan.

## Menjalankan Secara Lokal

1. *Clone* atau ekstrak repositori ini ke direktori lokal.
2. Jalankan server statis sederhana (misalnya `python -m http.server` atau Live Server di editor).
3. Buka alamat lokal yang muncul di browser.

## Lisensi

Lihat berkas [LICENSE](LICENSE) di repositori ini untuk ketentuan penggunaan.
