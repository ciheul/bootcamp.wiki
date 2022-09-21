AnevData menggunakan SSL Let's Encrypt untuk memastikan informasi terkirim dengan lebih aman. Setiap 3 bulan sekali SSL Let's Encrypt harus di-update. Karena AnevData tidak dapat diakses dari luar negeri dan dibutuhkan akses ke luar negeri saat update, proses update SSL dilakukan secara manual dan berkala.

### Instalasi

Bagi pengguna Windows, dapat mengunduh software [Mikrotik Winbox](https://mikrotik.com/download).

Bagi pengguna Mac OS, dapat mengunduh software [WinBox4Mac](http://joshaven.com/resources/tools/winbox-for-mac/).

### Langkah-langkah

1. Pastikan akses data dilakukan menggunakan port 80. Comment satu line di dalam `/etc/nginx/sites-available/default` agar paket data yang melalui port 80 (HTTP) tidak di-redirect ke port 443 (HTTPS). Command `certbot-auto` Let's Encrypt hanya bisa menggunakan port 80

```
File: /etc/nginx/sites-available/default

# return 301 https://anevdata.net$request_uri
```

2. Update konfigurasi nginx

```
$ sudo nginx -s reload
```

3. Buka jaringan internasional AnevData menggunakan software Mikrotik Winbox (seperti dijelaskan pada sesi "Konfigurasi Firewall VPS dengan Mikrotik Winbox" di bawah). Dengan demikian, server Let's Encrypt yang berada di luar negeri dapat memperbaharui SSL AnevData di Indonesia. Secara default, akses AnevData dari dan ke luar negeri diblok demi alasan keamanan.

4. Update let's encrypt

```
$ cd /opt/letsencrypt/
$ ./certbot-auto --config /etc/letsencrypt/configs/anevdata.net.conf certonly
```

5. Setelah SSL Let's Encrypt berhasil di-update, tutup kembali jaringan internasional lewat Mikrotik Winbox agar AnevData tidak bisa diakses dari luar.

6. Uncomment satu line nginx agar paket data dari port 80 (HTTP) kembali di-redirect ke port 443 (HTTPS).

```
File: /etc/nginx/sites-available/default

return 301 https://anevdata.net$request_uri
```

7. Update konfigurasi nginx seperti semula

```
$ sudo nginx -s reload
```

### Konfigurasi Firewall VPS dengan Mikrotik Winbox

* Koneksi ke Firewall

```
Connect to: 202.173.80.51:8285
Login: [username]
Password: [password]
```

* Menampilkan Firewall Rules

```
1. Klik IP di sisi kiri
2. Klik Firewall
3. Klik Tab NAT
```

* Buka koneksi dari luar negeri di Firewall Rules

```
1. Disable rule dengan tulisan iix only dengan cara klik kanan pilih Disable.
2. Enable rule dengan tulisan int dengan cara klik kanan pilih Enable.
```

* Buka koneksi hanya dari dalam negeri saja di Firewall Rules

```
1. Enable rule dengan tulisan iix only dengan cara klik kanan pilih Disable.
2. Disable rule dengan tulisan int dengan cara klik kanan pilih Enable.

```