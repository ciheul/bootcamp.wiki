# OVERVIEW
Flutter adalah SDK UI Toolkit untuk mengembangkan mobile app, baik Android, iOS, Web, dan Desktop, menggunakan bahasa Dart. Kompetitor langsungnya adalah React Native.

Desain Flutter SDK terinspirasi oleh React Native yang berdasarkan `Component`, di Flutter disebutnya `Widget`, secara konsep ini hal yang sama. Pengembangan dengan konsep Component/Widget ini seperti lego, membangun sebuah fitur lebih mudah dan intuitif karena sudah siap building block nya.

Ini salah satu inovasi yang bisa ditiru dalam pengembangan web app untuk mempercepat development. Tahun lalu sudah dicoba dengan standar `Web Components` tapi learning curve terlalu tinggi. Mesti dicari cara lain penggunaan konsep `Component` yang lebih simpel untuk Django, CSS, HTML, dan/atau Javascript. 

Penyusunan dokumentasi (termasuk: standar `Component`) di Ciheul Technologies itu juga salah satu inovasi lainnya. Inovasi tidak harus bleeding-edge.

## Environment
Text editor yang dapat digunakan adalah Android dan VS Code. Plugin Flutter untuk VS Code sudah bagus, layak untuk digunakan. Ketika external dependencies ditambahkan, plugin mampu download dependencies secara otomatis. Informasi device smartphone juga muncul di VS Code untuk memudahkan mengecek smartphone.

Dengan menggunakan smartphone (tanpa perlu emulator) dan VS Code, laptop dengan RAM 4GB sudah cukup untuk development mobile app.

# TUTORIAL
## Konfigurasi 
Untuk konfigurasi, silakan ikuti offical web Flutter.

## Setup Smartphone over WiFi
Jika smartphone tidak terdeteksi, sangat mungkin sekali kabel USB yang bermasalah. Sudah dites dengan 2 kabel, 1 kabel bisa terdeteksi dan 1 kabel lain tidak. Selain itu, walaupun smartphone sudah terdeteksi oleh laptop dengan kabel yang bagus, ketika APK di-deploy ke smartphone koneksi sering disconnect.

Solusinya adalah koneksi melalui WiFi.

1. Pastikan smartphone terhubung ke laptop melalui kabel USB. Langkah ini ditulis karena kabel USB rentan disconnect.
```
$ adb devices
3100d76cdda63277        device
```

Pastikan status `device` yang muncul. Status lain yang bisa muncul seperti `offline` atau `unauthorized`.

2. Jalankan TCP server dengan port 555
```
$ adb tcpip 5555
restarting in TCP mode port: 555
```

3. Cabut kabel USB dari laptop

4. Connect to smartphone over WiFi. Pastikan smartphone dan laptop berada di satu WLAN.
```
$ adb connect 192.168.100.7
connected to 192.168.100.7:5555
```

5. Cek kembali apakah masih terdeteksi oleh `adb`.
```
List of devices attached
192.168.100.7:5555      device
```

6. Lakukan deployment APK
```
$ flutter run
```