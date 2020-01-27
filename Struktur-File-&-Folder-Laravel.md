## Ringkasan

Panduan ini menjelaskan bagaimana cara menyusun file dan folder dalam sebuah Laravel project.

Dalam sebuah project terdiri dari app. Di dalam sebuah project terdiri dari module (page). Di dalam sebuah module terdiri dari file resource.

```
Project > App > Module > Resource
```

Beberapa app yang selalu ada adalah `Auth` dan `Admin`. Jika project hanya memiliki 1 app, tetap harus diberikan nama. Salah satu rekomendasi nama app adalah `Core`.

# Rules

* Nama app 

* Jika ada folder yang tidak tercantum di bawah dan terdiri dari beberapa app, ikuti aturan `Project > App > Module > Resource`.

```
- [project]
  - app
    - Http
      - Controllers
        - [app]
          - Apis
            - [module]
              - [resource]
          - Views
            - [module]
              - [resource]
    - Models
      - [app]
        - [module]
          - [resource]
```

Sebagai contoh digunakan project dengan nama `mitratel-hcm`. Project ini memiliki 3 macam app, yaitu HCM, QIM, dan Satgas. 