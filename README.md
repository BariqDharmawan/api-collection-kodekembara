# Koleksi Bruno KodeKembara

Koleksi [Bruno](https://www.usebruno.com/) untuk menguji API KodeKembara versi Forward Chaining + Certainty Factor. Isinya skenario black box BB-01 sampai BB-40. Skenario dan hasil yang diharapkan tertulis di tab **Docs** setiap request BB.

## Prasyarat

1. Isi ulang basis data dari folder proyek API:

   ```bash
   node ace migration:fresh --seed
   ```

   **Perintah ini menghapus semua data lama.** Jalankan hanya pada basis data pengujian.

2. Pastikan API berjalan di `http://localhost:3333`. Kalau alamat atau akun adminnya berbeda, ubah `environments/Local.bru`. Tulis `APP_DOMAIN` tanpa `/v1`.

Koleksi harus dijalankan pada basis data yang baru di-seed, karena BB-24 mendaftarkan email tetap (`budi@mail.com`). Ulangi langkah 1 setiap kali koleksi akan dijalankan lagi. Kalau tidak, BB-24 gagal karena email itu sudah terdaftar, dan request lain bisa ikut gagal.

## Menjalankan lewat Bruno app

1. Pilih **Open Collection**, lalu buka folder ini.
2. Pilih environment **Local**.
3. Buka menu koleksi, pilih **Run**, lalu jalankan seluruh koleksi secara rekursif.

Jalankan seluruh koleksi dari atas ke bawah. Banyak request memakai token dan id yang disimpan oleh request sebelumnya, jadi request atau folder yang dijalankan sendiri bisa gagal.

## Menjalankan lewat CLI

Pasang Bruno CLI sekali saja:

```bash
npm i -g @usebruno/cli
```

Lalu jalankan dari folder koleksi ini:

```bash
bru run --env Local
```

## Penamaan request

- **BB-xx**: skenario pengujian. BB-35 terdiri dari dua request: pengiriman jawaban dan pengecekan data yang tersimpan.
- **Persiapan**: menyiapkan token, id, atau data untuk request lain.
- **Pembersihan**: mengembalikan data yang diubah atau menghapus data uji. Akun dan konsultasi hasil pengujian tidak ikut dihapus.
