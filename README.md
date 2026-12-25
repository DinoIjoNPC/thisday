# This Day — Untuk mu, Zayyan

Website ulang tahun statis, siap dipakai di GitHub Pages atau dijalankan lokal melalui Termux.

## Isi folder

- `index.html` — seluruh halaman, gaya, animasi, dan interaksi.
- `assets/` — tiga GIF beruang orisinal dengan latar transparan.
- `music/billie.mp3` — lagu yang dipasang sebagai musik latar dan mengulang otomatis.

## Menjalankan dari Termux

Pastikan ZIP `thisday.zip` berada di folder Download Android.

```bash
termux-setup-storage
cd ~/storage/downloads
unzip thisday.zip
cd thisday
python -m http.server 8080
```

Buka browser Android dan kunjungi `http://127.0.0.1:8080`.

Untuk menghentikan server, kembali ke Termux lalu tekan `Ctrl + C`.

## Memasang di GitHub Pages

1. Buat repository baru di GitHub.
2. Ekstrak `thisday.zip`.
3. Unggah **isi folder `thisday`** ke root repository, sehingga `index.html`, `assets/`, dan `music/` berada di tingkat paling atas.
4. Buka **Settings → Pages**.
5. Pada bagian Build and deployment, pilih **Deploy from a branch**, branch `main`, folder `/(root)`, lalu simpan.
6. Tunggu proses publikasi selesai dan buka alamat Pages yang ditampilkan GitHub.

Catatan: GitHub Pages membuat isi situs tersedia secara publik. Jangan mengunggah data pribadi atau rahasia ke repository.
