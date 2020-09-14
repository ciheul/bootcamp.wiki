### Get Model dari Database Kedua
```
$ python manage.py inspectdb —database={{ nama_database }} > models.py
```

### Buat app Baru
App baru ini digunakan untuk menyimpan `models.py` dari database kedua
```
$ python manage.py startapp {{ nama_app }}
$ mv models.py {{ nama_app }}
```

### Setting Tabel
Tabel yang diambil dari database kedua dapat berjumlah lebih dari satu. Silahkan comment code tabel yang tidak digunakan pada file `models.py`. Jangan lupa tambahkan related_name untuk attribute ForeignKey.

### Menambahkan setup nama app pada file `settings.py`
Tambahkan nama app yang baru dibuat pada bagian `app` di file `settings.py`

### Get Data dari Database Kedua
import setting database kedua
```
from {{ nama_app }}.models import {{ nama_tabel }} as {{ nama_alias }}
```
get all data
```
{{ nama_alias }}.objects.using('{{ nama_app }}').all()
```