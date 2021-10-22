Hanya nginx, gunicorn, dan php-fpm.

Server HTTPD tidak dibutuhkan karena bentrok port 443 dengan nginx. 

Untuk memperbarui Let's Encrypt

```
$ sudo certbot renew --quiet
```

Hidupkan nginx.
```
$ sudo nginx
```

Hidupkan django app
```
$ gunicorn core.wsgi:application --bind localhost:11000 -w 2 --timeout 300
```

Cara menghidupkan php-fpm seperti di bawah. Tidak boleh langsung `sudo php-fpm`.
```
$ sudo systemctl start php-fpm
$ sudo systemctl start mariadb
```