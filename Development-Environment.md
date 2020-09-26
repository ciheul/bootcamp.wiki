Dalam menentukan tool apa saja yang digunakan, ingat bahwa dalam menyelesaikan pekerjaan berbentuk project-based, faktor kecepatan menjadi penting. Pilihan tool yang digunakan di sini berdasarkan pengalaman mengerjakan berbagai macam project.

Perlu diingat:

> Semakin banyak teknologi yang digunakan, mahal!

> Semakin canggih teknologi yang digunakan, mahal!

## tl;dr

| Item             | Tool           |
|------------------|----------------|
| Web Framework    | Django         |
| Database         | PostgreSQL     |
| Styling          | CSS            |
| Javascript       | VanillaJS ES6  |
| Text Editor      | Sublime Text 3 |
| Desktop OS       | Ubuntu 18.04   |
| Server OS        | Centos 7       |

## Web Framework
Web framework penting untuk mempercepat software development. Tidak disarankan untuk tidak menggunakan web framework. Ciheul Technologies menggunakan 3 web framework, yaitu Django (Python), Laravel (PHP), dan Spring (Java). Dapat dikatakan **We love Python** so much! 

Jika klien tidak menentukan programming language, maka gunakan Django (Python). Gunakan Laravel jika klien minta menggunakan PHP. Spring hanya digunakan oleh klien yang memiliki tim IT yang jago sehingga Spring hanya digunakan di beberapa project saja. Spring adalah pilihan terakhir. Jika masalah dapat diselesaikan dengan Django atau Laravel, gunakan saja kedua web framework tersebut.

Mempelajari kedua web framework, baik Django dan Laravel, cukup penting untuk memahami kelebihan dan kekurangan. Ada beberapa cara coding di Laravel yang digunakan di Django dan ada beberapa cara coding di Laravel yang digunakan di Django.

Kenapa tidak menggunakan NodeJS, golang, atau lainnya? Programming language ini cukup advanced dan belum mature sehingga sulit dipelajari oleh karyawan baru dan sulit juga di-maintain oleh software engineer lainnya. Selain itu, klien hanya butuh teknologi yang basic sehingga investasi waktu mempelajari state-of-the-art (teknologi terkini) tidak sesuai dengan return yang akan diterima.


### Django
Django cocok digunakan untuk project-based. Sesuai dengan motonya: _The web framework for perfectionists with deadline_. Web framework ini terus di-maintain oleh banyak kontributor. 

Beberapa fitur Django yang terasa untuk mempercepat development:
- Admin. Halaman admin dapat di-generate secara programming. Tidak perlu membuat from scratch seperti Laravel.
- Database migration. Adanya mekanisme migration ini mempermudah untuk sinkronisasi database model antarsoftware engineer.
- Error output. Jika ada bug, error ditampilkan di console.
- API yang lengkap. Django memiliki banyak sekali API untuk menyelesaikan berbagai macam problem.
- Dokumentasi lengkap. Memudahkan untuk mempelajari django. Selain itu, banyak problem telah di-solve di internet (contoh: Stack Overflow)

### Laravel
Di antara banyak web framework PHP, Laravel menjadi pilihan yang digunakan di Ciheul Technologies. Zend Technologies pernah digunakan ketika diminta oleh salah satu divisi Telkom Grup. Akan tetapi, web framework ini terasa sulit untuk digunakan. CodeIgniter juga tidak dipilih karena terkesan jadul dan tidak di-maintain di tahun 2019. Jika dilihat di internet, Codeigniter telah kembali aktif diperbarui.

Fitur Laravel yang cukup bagus:
- Seeder. Laravel memaksa software engineer untuk menyiapkan seeder.
- .editorconfig dan webpack configuration. By default sudah ada, sehingga coding style bisa di-enforce dan konfigurasi coding javascript ES6 lebih cepat.

### Spring
Jangan digunakan jika tidak terpaksa.