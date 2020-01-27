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

* File tidak boleh dimulai dengan kata kerja (verb), harus dimulai dengan kata benda (noun). Kecuali file blade diperbolehkan menggunakan kata verb.

* Untuk View Controller, gunakan penamaan file sebagai berikut dan semua diakhir dengan `View`:

  * Membuat sebuah resource, gunakan `CreateView`. Hindari `AddView`.

  * Mengubah sebuah resource, gunakan `UpdateView`. Hindari `EditView`.

  * Menghapus sebuah resource, gunakan `DeleteView`. Hindari `RemoveView`.

  * Membaca sebuah resource, gunakan `DetailView`.

  * Membaca kumpulan resource, gunakan `ListView`.

* Untuk API Controller, gunakan penamaan file sebagai berikut:

  * Tidak diakhiri `CreateApi`, `UpdateApi`, atau `DeleteApi` untuk file API Controller. Jika ada salah satu dari 3 kata tersebut, besar kemungkinan salah. Lihat panduan penyusunan API (belum disusun) atau Coding Standard.

  * CRUD sebuah resource, cukup menggunakan nama resource dan diakhir dengan `Api`. Kemudian, di dalamnya memiliki method `get`, `post`, `put`, dan/atau `delete`.

  * Membaca kumpulan resource, gunakan `ListApi` dan hanya memiliki method `get`.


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
        - Qim
          - Apis
            - Activity
              - ActivityApi.php
            - Category
              - CategoryListApi.php
            - Component
              - ComponentApi.php
            - Employee
              - EmployeeApi.php
              - EmployeeFetchApi.php
            - Event
              - EventApi.php
            - Evidence
              - EvidenceApi.php
          - Views
            - Activity
              - ActivityCreateView.php
              - ActivityDetailView.php
              - ActivityListView.php
              - ActivityUpdateView.php
        - Satgas
          - Apis
            - Satgas
              - SatgasApi.php
              - SatgasFileApi.php
              - JabatanListApi.php
              - PersonilListApi.php
              - SatgasUploadFileApi.php
          - Views
            - Satgas
              - SatgasCreateView.php
              - SatgasDetailView.php
              - SatgasListView.php
              - SatgasUploadFileView.php
    - Models
      - Hcm
        - Okr
          - Bobot.php
          - Interact.php
          - InteractInfo.php
          - KeyResult.php
          - Okr.php
          - OkrComment.php
          - OkrOutput.php
          - OkrRating.php
        - Auth
          - Pegawai.php
          - Role.php
        - Performance
          - PerformanceReview.php
        - Question
          - Question.php
          - QuestionCategory.php
      - Qim
        - Activity
          - Activity.php
          - Category.php
          - Component.php
          - Event.php
          - Evidence.php
        - Auth
          - Employee.php
      - Satgas
        - Satgas
          - Jabatan.php
          - Personil.php
          - Satgas.php
          - Structures.php
  - public
    - css
    - images
    - js
    - uploads
      - profile
      - data
  - resources
    - js
      - hcm
        - dashboard
          - Dashboard.js
          - DashboardEmployee.js
          - DashboardInteraction.js
        - okr
          - OkrApprove.js
          - OkrAssign.js
          - OkrCreate.js
          - OkrDetail.js
          - OkrList.js
          - OkrRating.js
        - performance
          - PerformanceCreate.js
          - PerformanceList.js
          - PerformanceReview.js
        - question
          - QuestionAdd.js
          - QuestionList.js
      - qim
        - activity
          - ActivityCreate.js
          - ActivityList.js
          - ActivityUpdate.js
        - employee
          - Employee.js
          - EmployeeList.js
      - satgas
        - satgas
          - SatgasCreate.js
          - SatgasDetail.js
          - SatgasList.js
    - views
      - hcm
        - admin
          - index.blade.php
          - register.blade.php
          - update.blade.php
        - dashboard
          - dashboard.blade.php
          - employee.blade.php
          - interaction.blade.php
        - interaction
          - data.blade.php
          - list.blade.php
        - okr
          - create.blade.php
          - assign.blade.php
          - detail.blade.php
          - list.blade.php
          - rating.blade.php
        - performance
          - create.blade.php
          - list.blade.php
          - review.blade.php
        - question
          - create.blade.php
          - list.blade.php
      - qim
        - activity
          - create.blade.php
          - list.blade.php
          - update.blade.php
        - employee
          - detail.blade.php
          - list.blade.php
      - base.blade.php
    - satgas
      - satgas
        - create.blade.php
        - detail.blade.php
        - list.blade.php
  - routes
    - api.php
    - web.php
  - semantic
    - src
    - tasks
    - gulpfile.js
```