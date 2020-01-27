## Ringkasan

Panduan ini menjelaskan bagaimana cara menyusun file dan folder dalam sebuah Laravel project.

Dalam sebuah project terdiri dari app. Di dalam sebuah project terdiri dari module (page). Di dalam sebuah module terdiri dari file.

```
Project > App > Module > File
```

Beberapa app yang selalu ada adalah `Auth` dan `Admin`. Jika project hanya memiliki 1 app, tetap harus diberikan nama. Salah satu rekomendasi nama app adalah `Core`.

## Rules

* Jika ada folder yang tidak tercantum di bawah dan terdiri dari beberapa app, ikuti aturan `Project > App > Module > File`.

* Pada folder `app > Http > Controllers`:

  * Nama app dan module diawali dengan huruf besar, sisanya huruf kecil. Jika terdiri dari beberapa kata, penulisan digabung tanpa spasi dan setiap kata diawali huruf besar.

  * Nama file ditulis persis dengan nama Class di dalam file tersebut.

* Pada folder `resources > js`:

  * Nama app dan module ditulis dengan huruf kecil semua.

  * Nama file ditulis persis dengan nama Class di dalam file tersebut.

  * Jika terdapat beberapa class di dalam file js, nama Class ditulis persis dengan class yang di-export menggunakan `export default class [name]`.

* Pada folder `resources > views`:

  * Nama app dan module ditulis dengan huruf kecil semua.

  * Nama file ditulis menggunakan huruf kecil semua. Jika terdiri dari beberapa kata, dipisahkan oleh tanda strip `-`.

* Untuk View Controller, gunakan penamaan file sebagai berikut:

  * Membuat sebuah resource, gunakan `Create` atau `create`. Hindari `Add`.

  * Mengubah sebuah resource, gunakan `Update` atau `update`. Hindari `Edit`.

  * Menghapus sebuah resource, gunakan `Delete` atau `delete. Hindari `Remove`.

  * Membaca sebuah resource, gunakan `Detail`.

  * Membaca kumpulan resource, gunakan `List`.

* Untuk API Controller, gunakan penamaan file sebagai berikut:

  * Tidak ada kata `Create`, `Update`, atau `Delete` untuk file API Controller. Lihat panduan penyusunan API atau Coding Standard 

```
- [project]
  - app
    - Http
      - Controllers
        - [app]
          - Apis
            - [module]
              - [file]
          - Views
            - [module]
              - [file]
    - Models
      - [app]
        - [module]
          - [file]
  - public
    - css
    - images
    - js
    - uploads
      - profile
      - data
  - resources
    - js
      - [app]
        - [module]
          - [file]
    - views
      - [app]
        - [module]
          - [file]
      - base.blade.php
  - routes
    - api.php
    - web.php
  - semantic
    - src
    - tasks
    - gulpfile.js
```

## Contoh

Sebagai contoh digunakan project dengan nama `mitratel-hcm`. Project ini memiliki 3 macam app, yaitu HCM, QIM, dan Satgas.

```
- mitratel-hcm
  - app
    - Http
      - Controllers
        - Admin
        - Auth
        - Hcm
          - Apis
            - Dashboard
              - DashboardInteractionApi.php
              - DashboardEmployeeApi.php
            - Okr
              - OkrApi.php
              - OkrDashboardApi.php
              - OkrApproveApi.php
              - OkrRateApi.php
              - OkrUploadApi.php
            - Performance
              - PerformanceApi.php
              - PerformanceReviewApi.php
          - Views
            - Dashboard
              - DashboardEmployeeView.php
              - DashboardInteractionView.php
              - DashboardView.php
            - Okr
              - OkrApproveView.php
              - OkrAssignView.php
              - OkrCreateView.php
              - OkrDetailView.php
              - OkrRatingDetailView.php
              - OkrListView.php
            - Performance
              - PerformanceCreateView.php
              - PerformanceReviewView.php
    - Models
      - [app]
        - [module]
          - [resource]
  - public
    - css
    - images
    - js
    - uploads
      - profile
      - data
  - resources
    - js
      - [app]
        - [module]
          - [resource]
    - views
      - [app]
        - [module]
          - [resource]
      - base.blade.php
  - routes
    - api.php
    - web.php
  - semantic
    - src
    - tasks
    - gulpfile.js
```