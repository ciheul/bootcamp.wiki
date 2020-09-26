## Coding Standard

### Import

* Wajib untuk ditulis rapi berdasarkan abjad

* Jika melebihi 80 karakter, pecah menjadi 2 baris atau lebih. Jika diperlukan, 1 library hanya di setiap 1 baris

* Library yang di-import untuk dipisahkan oleh satu baris kosong berdasarkan sumber dengan urutan sebagai berikut: built-in python, third-party python, built-in django, third-party django, apps. Beri comment tentang sumber library di paling atas untuk setiap bagian.

* Library yang di-import dan code dipisahkan oleh 2 baris kosong

Bad
```
from django.http import HttpResponse, Http404, HttpResponseRedirect, HttpResponseForbidden

# salah karena hanya dipisahkan oleh 1 baris kosong
class A:
    pass
```

Good
```
# built-in django
from django.http import Http404, HttpResponseForbidden, HttpResponseRedirect, HttpResponse


# dipisahkan oleh 2 baris kosong
class A:
    pass
```

Bad
```
from django.http import HttpResponse, Http404, HttpResponseRedirect, HttpResponseForbidden
from django.shortcuts import render, get_object_or_404
from django.template import loader
from django.urls import reverse
from django.views.generic import View
from laplakgar.models import LaplakgarOpsStructure, LaplakgarMonthlyReport, LaplakgarSatkerStructureType, LaplakOpsStructureType, LaplakgarRekapDataKotama
import logging
from laplakgar.apis.account_manager import AccountManager
import json
from laplakgar.apis.auth_apis import BaseLogin
import simplejson as json
from django.db.models import Q
from django.utils import timezone
from django.db import connections
from laplakgar.apis.dropdown_apis import DropDownHelper
```

Good
```
# built-in python
import logging

# third-party python
import simplejson as json

# built-in django
from django.db import connections
from django.db.models import Q
from django.http import Http404, HttpResponseForbidden, HttpResponseRedirect, HttpResponse
from django.template import loader
from django.shortcuts import get_object_or_404, render
from django.urls import reverse
from django.views.generic import View
from django.utils import timezone

# apps
from laplakgar.apis.account_manager import AccountManager
from laplakgar.apis.auth_apis import BaseLogin
from laplakgar.apis.dropdown_apis import DropDownHelper
from laplakgar.models import LaplakgarMonthlyReport, LaplakgarOpsStructure, \
    LaplakgarOpsStructureType, LaplakgarRekapDataKotama, LaplakgarSatkerStructureType
```

### Function & Class Method

* Function dan method ditulis secara c_style. Contoh: `get_data`. Dan tidak menggunakan camelCase (seperti di PHP)

* Hindari penulisan semua huruf besar.

* Penulisan selalu diawali dengan kata kerja (verb). Dilarang keras penulisan diawali dengan kata benda (noun).

* Penulisan kata benda jamak di dalam function atau class method dapat diakhiri dengan kata `list` selain menggunakan `s` karena lebih memperjelas return.

* Penulisan parameter kedua harus dipisahkan oleh SATU SPASI dari parameter pertama

* Penulisan code di dalam function langsung di bawah `def`. Tidak boleh ada spasi kosong yang memisahkan `def` dan code.

* Penulisan antarmethod di dalam class dipisahkan hanya oleh 1 baris.

* Penulisan antarfunction di luar class dipisahkan oleh 2 baris.

Bad
```
class DashboardView(View):
    def kotamaCheck(self,user):
        pass

def count():

    # salah karena dipisahkan oleh satu baris kosong
    pass

# salah karena dipisahkan oleh satu baris kosong
def satuans():
    pass
```

Good
```
class DashboardView(View):
    def check_kotama(self, user):
        pass


def count():
    # tidak ada baris kosong antara def dan code
    pass


# dipisahkan oleh 2 baris kosong
def get_satuan_list():
    pass
```