Menurut [dokumentasi Laravel](https://laravel.com/docs/5.8/frontend), Javascript dan CSS sebaiknya ditulis di `[core]/resources/js` dan di `[core]/resources/sass`. Yang nanti setelah di-compile, code JS dan CSS akan ditaruh di `[core]/public/js` dan `[core]/public/css`.

Laravel sudah menyiapkan Webpack sehingga tidak perlu lagi ada konfigurasi Webpack secara manual. Dengan demikian, penulisan kode JS sudah dapat menggunakan ES2015 atau ES6. Penulisan dengan ES5 yang digunakan selama ini tidak disarankan karena tidak bisa melakukan import dan export class/function/variable.

Untuk menghilangkan Vue.js yang secara otomatis terinstal di Laravel:

```
$ php artisan preset none
```

Ketika clone repo pertama kali, file `.env` tidak ada, lakukan hal berikut:

```
$ cp .env.example .env
$ php artisan key:generate
```

Untuk menginstal package.json yang sudah otomatis terinstal di Laravel:

```
$ npm install
```

Untuk meng-compile file JS dan CSS di `[core]/resources/js` dan di `[core]/resources/sass`:

```
$ npm run dev
```

Untuk meng-compile hot reloading (disarankan menggunakan ini selama development):

```
$ npm run watch
```

DRAFT
=====

By default, Apache sudah terinstall di Mac OS X. Bisa dicek di `/etc/apache2´´. Dua file yang perlu diperhatikan untuk dikonfigurasi ada di `/etc/apache2/httpd.conf` dan `/etc/apache2/users/[USERNAME].conf`.

Konfigurasi di `/etc/apache2/users/[USERNAME].conf`:

```
<Directory "/Users/winnuayi/Projects/udata/public">
    Options Indexes MultiViews FollowSymLinks
    AllowOverride All

    # just for Apache 2.4
    Require all granted
</Directory>
```

Konfigurasi di httpd.conf

Yang perlu di-uncomment
```
mod_userdir.so
libphp5.so
mod_rewrite.so
```

Yang mungkin perlu diganti
```
User _www
Group _www

User winnuayi
Group staff
```