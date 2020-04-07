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