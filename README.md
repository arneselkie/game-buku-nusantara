# Game Buku Nusantara

Tiga buku cerita bergambar interaktif untuk anak, bisa dipasang sebagai aplikasi di HP.

## Mengunggah ke GitHub (dari HP Android)

1. Ekstrak file zip (di aplikasi File, ketuk zip lalu Ekstrak).
2. Buka repository `game-buku-nusantara` di github.com.
3. Ketuk **uploading an existing file** (atau menu Add file, lalu Upload files).
4. Ketuk **choose your files**, buka folder hasil ekstrak, lalu pilih **semua file** (ada 9).
5. Gulir ke bawah, ketuk **Commit changes**.

## Menayangkan

1. Buka **Settings**, lalu **Pages**.
2. Di **Build and deployment**, pilih **Deploy from a branch**.
3. Pilih branch **main** dan folder **/ (root)**, lalu **Save**.
4. Tunggu sekitar satu menit. Alamatnya: `https://USERNAME.github.io/game-buku-nusantara/`

## Memasang di HP

Buka alamat itu di Chrome, lalu ketuk **Pasang aplikasi** (atau menu ⋮, lalu **Pasang aplikasi**).

## Menjadi file APK

Tempel alamat di https://www.pwabuilder.com, lalu pilih **Package for stores > Android**.

## Memperbarui isi buku

Ganti file bukunya di repo, lalu ubah angka versi di `sw.js` (misalnya `buku-anak-v1` jadi `buku-anak-v2`).
