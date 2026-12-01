# Koleksi Bruno KodeKembara

Koleksi [Bruno](https://www.usebruno.com/) untuk menguji API KodeKembara versi Forward Chaining + Certainty Factor. Isinya skenario black box BB-01 sampai BB-40 dan 20 data uji akurasi DU-01 sampai DU-20 (folder `09 Uji akurasi`). Skenario dan hasil yang diharapkan tertulis di tab **Docs** setiap request BB dan DU.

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

## Uji akurasi (folder 09)

Folder `09 Uji akurasi` berisi 20 data uji dari Lampiran 5 skripsi, yaitu DU-01 sampai DU-20. Setiap request mengirim jawaban satu data uji ke `POST /v1/consultations` sebagai tamu, tanpa riwayat pendidikan. Test-nya mengecek karir peringkat 1 dan peringkat 2 beserta persentasenya, sesuai kolom Hasil sistem pada Lampiran 5 dan Tabel 4.13. Karir menurut pakar tidak diuji di sini, karena berasal dari wawancara pembobotan, bukan dari API.

Folder ini tidak bergantung pada request lain. Jalankan sendiri pada basis data yang baru di-seed, supaya basis pengetahuannya persis sama dengan basis pengetahuan final:

1. Jalankan `node ace migration:fresh --seed`.
2. Di Bruno app, buka menu folder `09 Uji akurasi`, lalu pilih **Run**. Lewat CLI, jalankan `bru run "09 Uji akurasi" --env Local`.

Kalau semua test hijau, hasil sistem pada Lampiran 5 dan Tabel 4.13 sesuai dengan respons API. Kalau ada yang gagal, cek dulu apakah jawaban di request sama dengan Lampiran 5, sebelum mengubah angka di skripsi.

## Penamaan request

- **BB-xx**: skenario black box testing. BB-35 terdiri dari dua request: pengiriman jawaban dan pengecekan data yang tersimpan.
- **DU-xx**: data uji akurasi dari Lampiran 5.
- **Persiapan**: menyiapkan token, id, atau data untuk request lain.
- **Pembersihan**: mengembalikan data yang diubah atau menghapus data uji. Akun dan konsultasi hasil pengujian tidak ikut dihapus.
