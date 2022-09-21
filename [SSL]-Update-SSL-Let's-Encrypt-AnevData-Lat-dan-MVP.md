AnevData Lat dan MVP menggunakan SSL Let's Encrypt untuk memastikan informasi terkirim dengan lebih aman. Setiap 3 bulan sekali SSL Let's Encrypt harus di-update. Kedua server ini menggunakan service Cloudkilat sehingga langkah untuk melakukan update SSL sama untuk keduanya.

### Langkah-langkah

1. Lakukan SSH ke dalam server yang akan di-update melalui console / command prompt (untuk Windows)

```
$ ssh { username }@{ host }
```

2. Masukan password pengguna jika diminta

3. Masukan perintah untuk update SSL

```
$ sudo certbot renew --quiet
```

4. Masukan password pengguna jika diminta kemudian tunggu beberapa saat hingga proses renew selesai.

5. Cek kembali certificate pada alamat web aplikasi untuk memastikan tanggal jatuh tempo sertifikat telah diperbarui.
