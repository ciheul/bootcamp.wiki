# Module More Header dan GeoIP

Module More Header diperlukan untuk menyimpan keterangan Server yang digunakan oleh suatu aplikasi pada Response.
Module GeoIP digunakan untuk membatasi negara-negara yang dapat mengakses suatu WEB. Dalam kasus ini, WEB hanya dapat diakses dari Indonesia. Cara kerja GeoIP sederhananya hanya melihat daftar pemetaan sumber IP dengan daftar di negara mana IP tsb terdaftar.

## Menambahkan modul More Header dan GeoIP 
Penambahan module hanya dapat dilakukan melalui _compile_ src nginx manual. Sehingga perlu untuk meng-_install_ nginx baru dengan cara _compile_ secara manual.


### Instalasi Nginx dengan _compile_ manual
Instalasi akan dilakukan pada `/usr/local/src/`. Untuk mempermudah, gunakan user root
```
# ganti akses menjadi root
$ sudo su
(masukkan password std)

# arahkan ke folder tujuan
$ cd /usr/local/src/

# opt : jika belum ada wget
# yum install wget

# unduh nginx yg compatible dgn modules
$ wget https://nginx.org/download/nginx-1.21.4.tar.gz 
$ tar -zxvf nginx-1.21.4.tar.gz 

# unduh module geoip2
$ git clone https://github.com/leev/ngx_http_geoip2_module.git --depth=1

# unduh module more header
$ git clone https://github.com/openresty/headers-more-nginx-module.git

# persiapan compile
# masuk ke dalam folder nginx-1.21.4
$ cd nginx-1.21.4

# configure dgn settingan
$ ./configure --error-log-path=/var/log/nginx/error.log \
--http-log-path=/var/log/nginx/access.log \
--pid-path=/var/run/nginx.pid \
--lock-path=/var/run/nginx.lock \
--http-client-body-temp-path=/var/cache/nginx/client_temp \
--http-proxy-temp-path=/var/cache/nginx/proxy_temp \
--http-fastcgi-temp-path=/var/cache/nginx/fastcgi_temp \
--http-uwsgi-temp-path=/var/cache/nginx/uwsgi_temp \
--http-scgi-temp-path=/var/cache/nginx/scgi_temp \
--add-dynamic-module=/usr/local/src/ngx_http_geoip2_module \
--add-dynamic-module=/usr/local/src/headers-more-nginx-module \
--with-compat \
--with-debug \
--with-file-aio \
--with-google_perftools_module \
--with-http_addition_module \
--with-http_auth_request_module \
--with-http_dav_module \
--with-http_degradation_module \
--with-http_flv_module \
--with-http_gunzip_module \
--with-http_gzip_static_module \
--with-http_mp4_module \
--with-http_random_index_module \
--with-http_realip_module \
--with-http_secure_link_module \
--with-http_slice_module \
--with-http_ssl_module \
--with-http_stub_status_module \
--with-http_sub_module \
--with-http_v2_module \
--with-mail=dynamic \
--with-mail_ssl_module \
--with-pcre \
--with-pcre-jit \
--with-stream=dynamic \
--with-stream_ssl_module \
--with-stream_ssl_preread_module \
--with-cc-opt='-O2 -g -pipe -Wall -Wp,-D_FORTIFY_SOURCE=2 -fexceptions -fstack-protector-strong --param=ssp-buffer-size=4 -grecord-gcc-switches -m64 -mtune=generic -fPIC' --with-ld-opt='-Wl,-z,relro -Wl,-z,now -pie'

# setelah configure selesai lanjut proses make
$ make 

# setelah make selesai lanjut proses make install
$ make install
```

Jika tidak ada kendala, maka nginx yang baru akan terinstall pada `/usr/local/nginx/sbin/nginx`.
Untuk memastikan, dapat diperiksa versi nginx dengan perintah `/usr/local/nginx/sbin/nginx -V`.
Versi yang muncul seharusnya versi yang sama dgn versi nginx yang diunduh sebelumnya (1.21.4) dan muncul module More Header dan GeoIP pada list modul. 


### Unduh dan install Peta GeoIP
Peta GeoIP akan disimpan pada folder `/opt/GeoLite`
```
# tetap sebagai root

# apabila belum ada folder GeoLite
# mkdir /opt/GeoLite

# arahkan ke folder tujuan
$ cd /opt/GeoLite

# unduh peta 
$ wget https://git.io/GeoLite2-ASN.mmdb
$ wget https://git.io/GeoLite2-City.mmdb
$ wget https://git.io/GeoLite2-Country.mmdb

# install GeoIP
$ yum install GeoIP-devel libmaxminddb libmaxminddb-devel

```


### Konfigurasi nginx
Pada sistem terdapat 2 app nginx yaitu `/usr/sbin/nginx` (default) dan `/usr/local/nginx/sbin/nginx` (baru).
Kita akan menggunakan nginx baru agar support penggunaan GeoIP. Secara default konfigurasi menggunakan file `/etc/nginx/nginx.conf`.
Pada file tsb, ditambahkan beberapa baris konfigurasi.

```
# buka file nginx.conf 
$ vi /etc/nginx/nginx.conf

# load module geoip dan more headers
load_module modules/ngx_http_geoip2_module.so;
load_module modules/ngx_http_headers_more_filter_module.so;

...

http {

    ...

    # more header conf
    more_clear_headers Server;

    ...

    # GeoIP2 conf
    geoip2 /opt/GeoLite/GeoLite2-Country.mmdb {
        $geoip2_data_country_iso_code country iso_code;
    }

    map $geoip2_data_country_iso_code $allowed_country {
        default no;
        ID yes;
    }

    ...

    # Jika blok 'location /' tidak terdapat pada file nginx.conf silakan ditambahkan pada file di dalam folder conf.d
    location / {
        if ($allowed_country = no) {
            return 444;
        }

        ...

    }
}
# simpan dan keluar dari file, jika proses edit sudah selesai
# pada vim editor
> :wq

# pastikan konfigurasi file sudah sesuai dgn perintah
$ /usr/local/nginx/sbin/nginx -t -c /etc/nginx/nginx.conf
```


### Stop NGINX lama, Jalankan NGINX baru
```
# tetap sebagai root
# stop nginx existing
$ service nginx stop

# pastikan tidak ada process nginx yang berjalan
$ ps ax | grep nginx

# jika masih ada nginx yang berjalan (kolom paling kiri dari hasil $ps ax | grep nginx)
$ kill PID PID1 PID2 dst

# jika nginx sudah berhenti, jalankan nginx baru dgn menggunakan file konfigurasi existing
$ /usr/local/nginx/sbin/nginx -c /etc/nginx/nginx.conf
```

Buka webapp, apabila tidak ada kendala, maka konfigurasi nginx dgn module More Header dan GeoIP sudah berjalan dengan baik.


### Aktifkan dan NonAktifkan GeoIP
Untuk mengaktifkan atau menonaktifkan GeoIP dapat menambah atau menghapus komen pada baris pada file nginx.conf
```
# buka file nginx.conf
$ vi /etc/nginx/nginx.conf

# untuk menonaktifkan beri komen pada baris dgn kode `return 444;`
if ($allowed_country = no) {
    #return 444;
}

# simpan dan keluar dari file, jika proses edit sudah selesai
# pada vim editor
> :wq

# pastikan konfigurasi file sudah sesuai dgn perintah
$ /usr/local/nginx/sbin/nginx -t -c /etc/nginx/nginx.conf

# reload nginx agar konfigurasi baru segera diimplementasikan
$ /usr/local/nginx/sbin/nginx -s reload
```
