# WINDOWS

Python 2 dan Python 3 dapat berjalan bersama di Windows 10.

Download installer python 2 dan python 3 dari official web. Install mengikuti installer kedua versi python dan disarankan untuk menginstall Python 3 terlebih dahulu agar menjadi default python.

Virtual Environment di Python 3
-------------------------------

Modul `venv` by default sudah terinstall bersama instalasi python 3.

```
$ py -m venv env
$ .\env\Scripts\activate
(env) $
```

Jika perintah di atas tidak bisa, gunakan perintah berikut:
```
$ py -m virtualenv env
(env) $

$ py -3 -m virtualenv env
(env) $
```


Virtual Environment di Python 2
-------------------------------

Modul `virtualenv` tidak terinstall by default saat instalasi python 2.

```
$ py -2 -m pip install virtualenv
$ py -2 -m virtualenv env
$ .\env\Scripts\activate
(env) $
```

Salah satu cara untuk eksekusi python secara explisit terhadap versi python

```
# python 3
$ py -3

# python 2
$ py -2
```

# LINUX

```
$ python3 -m venv env

$ virtualenv -p python3 env
```