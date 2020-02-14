**Sorting daftar isi (Array Multidimensional) berdasarkan numbering (tipe string) menggunakan SORT_NATURAL**

```
$headings = Heading::join('sequence',
                          'heading.id', '=', 'sequence.heading_id')
                   ->select('heading.text',
                            'sequence.numbering',
                            'sequence.is_kpi')
                   ->where('sequence.year', $request->year)
                   ->get();

// extract informasi numbering ke dalam array baru untuk array_multisort
$keys = $headings->map(function ($item) {
    return $item->numbering;
});

$headings = $headings->toArray();

// sorting $headings secara sort natural (human way) berdasarkan
// array yang berisi numbering (hasil extract dari $headings)
array_multisort($keys->toArray(), SORT_NATURAL, $headings);
```

**Penggunaan library Auth**

Hindari penggunaan `Cookie` dan `Crypt`. Gunakan mekanisme built-in authentication yang telah disediakan Laravel, seperti `Auth::user()` atau `auth()->user()`. Fitur ini sangat terkait erat dengan `Session`.

Session berfungsi ketika route terkait memiliki middleware `web`. Perhatikan bahwa route di dalam middleware `api` tidak menggunakan Session. Untuk mengecek route, gunakan

`$ php artisan route:list`.

Dalam kasus Mitratel yang menggunakan nik sebagai pengganti default AuthIdentifier `email` (yang berpasangan dengan `password`) ketika login, untuk membuat custom Login controller:

* tidak perlu menggunakan `trait AuthenticatesUsers`. 
* tidak perlu melakukan override `public function username() { return 'nik' };`
* tidak perlu menambahkan `protected $primaryKey = 'nik';` di model Users.

Gunakan:

`Auth::attempt(['nik' => $request->nik, 'password' => $request->password])`.

(Sepertinya) `Auth::attempt()` akan menyimpan informasi tersebut ke Session.

Cukup memastikan `Session` bekerja dengan baik. Tes dapat dilakukan dengan menambahkan code berikut di file login:

```
$request->session()->put('nik', 12345);
```

Kemudian, coba dapatkan informasi nik tersebut di halaman lain (misal Dashboard) dengan code berikut:

```
$request->session()->get('nik');
```

Jika session berfungsi dengan semestinya, `Auth::user()` dapat menampilkan informasi user yang telah terautentikasi di halaman route manapun.

Jika session tidak berfungsi, lakukan hal berikut di `app/Http/Kernel.php`:

* Pindahkan `\Illuminate\Session\Middleware\StartSession::class` dari `$middlewareGroups` ke ´$middleware`. Dengan demikian, session akan selalu ada di semua halaman dan API.

**Data Type**

| Data Type   | Bytes   | Range (signed)                              | Range (unsigned)          |
| ----------- |:-------:|:-------------------------------------------:|:--------------------------|
| tinyint     | 1 byte  | -128 to 127                                 | 0 to 255                  |
| smallint    | 2 bytes | -32768 to 32767                             | 0 to 65535                |
| mediumint   | 3 bytes | -8388608 to 8388607                         | 0 to 16777215             |
| int         | 4 bytes | -2147483648 to 2147483647                   | 0 to 4294967295           |
| bigint      | 8 bytes | -9223372036854775808 to 9223372036854775807 | 0 to 18446744073709551615 |

Dalam menyusun file migration disarankan untuk bijak dalam memilih data type. Dalam menentukan primary key `id` tidak disarankan menggunakan biginteger.

Misal:
* Table `role`. Gunakan `unsigned tinyint`. Jumlahnya sangat sedikit disarankan menggunakan.
* Table `user`. Gunakan `unsigned mediumint` untuk perusahaan skala nasional. `unsigned smallint` untuk UMKM.
* Table `user_role`. Gunakan `unsigned bigint`.
