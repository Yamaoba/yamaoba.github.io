# Rakama Website

Website pribadi [rakama.my.id](https://rakama.my.id), dibangun dengan Jekyll dan di-host di GitHub Pages.

## Menulis

Buka [rakama.my.id/admin/](https://rakama.my.id/admin/) dan masuk dengan tombol **Sign In with Token**. Buat token fine-grained di GitHub yang hanya mengakses repo ini, dengan izin **Contents: Read and write** dan masa berlaku terbatas. Token tersimpan di local storage browser, jadi hanya masuk dari perangkat sendiri dan jangan pernah membagikan tokennya.

Koleksi di CMS:

- **Blog**: tulisan diary di `_posts/` dengan nama `YYYY-MM-DD-judul.md`, tampil di `/blog/`.
- **Notes**: catatan singkat di `_notes/`, tampil di `/notes/`.
- **Halaman**: isi halaman About (`about.md`) dan Contact (`contact.md`).

Setiap perubahan dari CMS menjadi commit di repo ini, lalu GitHub Pages membangun ulang situsnya. Gambar yang diupload masuk ke `assets/images/`, jadi kompres dulu gambar besar sebelum diupload.

Menulis manual juga bisa: tambahkan file Markdown ke `_posts/` atau `_notes/` dengan front matter `title` dan `date`, lalu commit ke `main`.
