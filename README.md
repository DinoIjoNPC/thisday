# This Day — Untuk mu, Zayyan

Website kejutan ulang tahun statis untuk GitHub Pages.

## Isi proyek

- `index.html` — seluruh halaman, animasi, dan interaksi.
- `assets/` — GIF beruang ilustrasi.
- `music/billie.mp3` — audio MP3 penuh (sekitar 3 menit 29 detik).
- `.nojekyll` — menonaktifkan pemrosesan Jekyll pada GitHub Pages.

## Fitur

- Halaman pembuka putih dengan dekorasi beruang samar dan tombol pink.
- Nama Zayyan dengan animasi tulisan sambung.
- Hitung usia 0 sampai 15.
- Adegan surat di meja dan transisi menuju kue.
- Buku mini dengan navigasi tombol dan swipe.
- Setelah halaman terakhir buku, pengguna masuk ke adegan kue stroberi bergaya 3D.
- Ketuk kue tiga kali untuk memunculkan kertas ucapan dengan ilustrasi hati SVG bergaya sketsa pensil.
- Musik mulai setelah tombol pembuka disentuh dan mengulang secara native setelah seluruh trek selesai.

## Menjalankan lokal

Jalankan server dari folder proyek:

```bash
python -m http.server 8080
```

Buka `http://127.0.0.1:8080`.

## GitHub Pages

Unggah isi folder proyek ke root repository, lalu aktifkan GitHub Pages dari `Settings → Pages` dengan sumber `Deploy from a branch`, branch `main`, folder `/ (root)`.
