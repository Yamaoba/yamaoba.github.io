# Rakama Website

Website pribadi [rakama.my.id](https://rakama.my.id), dibangun dengan Jekyll dan di-host di GitHub Pages.

## Menulis diary

Buka [rakama.my.id/admin/](https://rakama.my.id/admin/) dan masuk dengan tombol **Sign In with Token**. Buat token fine-grained di GitHub yang hanya mengakses repo ini, dengan izin **Contents: Read and write**. Token tersimpan di local storage browser, jadi hanya masuk dari perangkat sendiri dan jangan pernah membagikan tokennya.

Setiap tulisan yang diterbitkan dari CMS menjadi file Markdown di `_posts/` dengan nama `YYYY-MM-DD-judul.md`, lalu GitHub Pages membangun ulang situsnya. Gambar yang diupload masuk ke `assets/images/`, jadi kompres dulu gambar besar sebelum diupload.

Menulis manual juga bisa: tambahkan file Markdown ke `_posts/` dengan front matter `title` dan `date`, lalu commit ke `main`.
