# Overview

![](https://imgix.datadoghq.com/img/blog/nginx-502-bad-gateway-errors-php-fpm/nginx-php-fpm-flow.png?fit=max)

Ketika deployment Laravel di server production dan menggunakan nginx sebagai web server, FastCGI digunakan untuk mengeksekusi Laravel. Analogi di Django, FastCGI sama seperti Gunicorn yang menjadi application server. Jika menggunakan Apache Web Server, nginx dan FastCGI

Alasan utama menggunakan nginx ketimbang Apache adalah lebih ringan dan lebih cepat. 

Langkah-langkah di sini sudah berhasil dicoba di Mac OS X. Jika diterapkan di Centos atau pun Ubuntu, semestinya tidak jauh berbeda.

# nginx

Lakukan konfigurasi pada `/usr/local/etc/nginx/nginx.conf`.

```
user              _www;
worker_processes  1;

events {
    worker_connections  1024;
}                                                                                   

http {                                                                             
    include      mime.types;                                                      
    default_type application/octet-stream;                                        
                                                                                   
    access_log   /var/log/nginx/access.log;                                         
    error_log    /var/log/nginx/error.log;                                          
                                                                                   
    sendfile     on;                                                            
                                                                                   
    keepalive_timeout     65;                                                         
    proxy_connect_timeout 330s;                                                  
    proxy_read_timeout    330s;                                                  
                                                                                   
    gzip  on;                                                                      
                                                                                   
    server {                                                                       
        listen 80;                                                                 
                                                                                   
        root /Users/winnuayi/Projects/hris/public;                                 
                                                                                   
        add_header X-Frame-Options "SAMEORIGIN";                                   
        add_header X-XSS-Protection "1; mode=block";                               
        add_header X-Content-Type-Options "nosniff";                               
                                                                                   
        index index.html index.htm index.php;

        charset utf-8;                                                          
                                                                                
        location / {                                                            
            try_files $uri $uri/ /index.php?query_string;                       
        }                                                                       
                                                                                
        location = /favicon.ico { access_log off; log_not_found off; }          
        location = /robots.txt  { access_log off; log_not_found off; }          
                                                                                
        error_page 404 /index.php;                                              
                                                                                
        location ~ \.php$ {                                                     
            fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;                     
                                                                                
            fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;   
                                                                                
            fastcgi_index index.php;

            fastcgi_split_path_info ^(.+\.php)(/.+)$;
            fastcgi_buffers 16 16k;
            fastcgi_buffer_size 32k;

            include fastcgi_params;
        }

        location ~ /\.(?!well-known).* {
            deny all;
        }
    }
}
```

User `_www` ini spesifik untuk Mac OS. Untuk Linux penulisan baris ini semestinya berbeda.

`access_log` dan `error_log` untuk menampilkan error pada nginx. Perlu di-setup untuk memudahkan troubleshooting jika web belum berhasil ditampilkan. Jika folder belum dibuat, dapat dibuat secara manual sesuai path di atas. `$ sudo mkdir /var/log/nginx`.

`root` diisi dengan folder `public` pada Laravel project.

`fastcgi_pass` di sini berfungsi untuk jalur komunikasi antara nginx dan php-fpm. Komunikasi menggunakan unix socket.

Untuk restart nginx:

```
$ sudo nginx -s reload
```

Untuk stop dan start nginx:

```
$ sudo nginx -s stop
$ sudo nginx
```

Jika masih konfigurasi nginx pertama kali, disarankan untuk menggunakan stop dan start nginx karena ada beberapa line yang tidak akan berubah jika menggunakan reload.

# FastCGI

Fast CGI merupakan application server yang dijalankan menggunakan php-fpm.

Dokumentasi ini menggunakan PHP v7.2

Ketika melakukan instalasi PHP dengan brew, php-fpm juga akan terinstal bersama.

```
$ brew install php@7.2
```

Untuk test apakah php-fpm sudah terinstall:

```
$ php-fpm
[19-Apr-2020 06:33:28] NOTICE: [pool www] 'user' directive is ignored when FPM is not running as root
[19-Apr-2020 06:33:28] NOTICE: [pool www] 'group' directive is ignored when FPM is not running as root
```

Lakukan konfigurasi php-fpm pada file `/usr/local/etc/php/7.2/php-fpm.d/www.conf`.

Beberapa perubahan yang harus dilakukan.

```
user = _www
group = _www
listen = /var/run/php/php7.2-fpm.sock
listen.owner = _www
listen.group = _www
listen.mode = 0660
```

Buat folder `/var/run/php` (jika belum ada):

```
$ mkdir -p /var/run/php`
```

Jalankan php-fpm (ini perlu untuk dilakukan):

```
$ sudo php-fpm
[19-Apr-2020 06:39:56] NOTICE: fpm is running, pid 5828
[19-Apr-2020 06:39:56] NOTICE: ready to handle connections
```

# Laravel

Sama seperti Apache, tidak perlu `php artisan serve` karena itu hanya untuk development.

Ubah permission dan ownership pada `[core]/storage`:

```
$ chmod -R 775 storage
$ sudo chown -R $USER:_www storage
```

Kedua perintah ini diperlukan agar Laravel dapat melakukan operasi `write` logging ke disk.

# END OF FILE

Buka browser pada `http://localhost` dan aplikasi akan berjalan.

Semua langkah-langkah ini semestinya sudah cukup menjalankan Laravel menggunakan nginx dan FastCGI.