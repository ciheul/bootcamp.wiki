# ETS PROJECT CLIENT INSTALLATION GUIDE
File yang diperlukan ada di https://github.com/ciheul/ciheul-error-tracking/tree/develop/error_logging_software/twisted/client_installation

## Langkah-langkah menginstall project baru pada ETS 


### A. Setup telegram group
1. Buat group telegram
2. Tambahkan member bot  dengan cara klik three dot atas kanan, lalu tambah member, lalu cari `ciheul_error_logging_server_bot` setelah ditemukan pilih add
3. Mention bot pada grup
4. Akses link ini pada postman `https://api.telegram.org/bot5096397672:AAFsw14OdAxCRmKFZiY22WRkvpjcMubm6s0/getUpdates`
5. Cari nama telegram group yang baru saja dibuat, simpan id group nya ( biasanya id nya ada minus nya) ex. -78865779
6. Akses https://mvp.ciheul.com/ets/admin
7. Login menggunakan user & password ( silakan tanya kepada group Ciheul )
8. Pada table project tambahkan project baru
9. Isikan name (bisa mengukanan nama prject app terkait EX. SopsadAnev) , web url ( web project ), telegram_group_name ( group yang baru saja dibuat ), telegram_chat_id ( langkah no.5), is_open (dicentang),  
generated_id ( isikan angka 1 )

### B. Setup pada client project server
1. Copy file [project.py](https://github.com/ciheul/ciheul-error-tracking/blob/develop/error_logging_software/twisted/client_installation/project.py) & [requirements.txt](https://github.com/ciheul/ciheul-error-tracking/blob/develop/error_logging_software/twisted/client_installation/requirements.txt) kedalam satu folder tempat seluruh file `.log` client project disimpan.
2. Edit file `project.py`
3. Cari `log_text_exclude` lalu tambahkan exlude ( text exlude pada log yang tidak ingin dikirim ke telegram / dicatat pada ETS) 
4. Cari 'TESTDATA' lalu pada key `app` silakan isikan sesuai dengan name pada langkah A.9
5. Buatlah env , lalu actifkan env
6. pip install -r [requirements.txt](https://github.com/ciheul/ciheul-error-tracking/blob/develop/error_logging_software/twisted/client_installation/requirements.txt)
7. pastikan supervisor terinstall pada server
8. buatlah satu config supervisor Ex. ets-nama-poject.conf ( biasanya disimpan di path /etc/supervisor/../..) 
```
[program:ets-nama-poject]
process_name=%(program_name)s_%(process_num)02d
#path file project.py
directory=/home/mabes/Projects/contohproject/log 
#path env
command=/home/mabes/Projects/contohproject/log/contohproject/venv/bin/python project.py
autostart=true
autorestart=true
user=mabes
numprocs=1
startsecs = 0
redirect_stderr=true
```
9. `sudo supervisorctl reread`
10. `sudo supervisorctl reload`
11. `sudo supervisorctl start ets-nama-poject:*`

TO BE CONTINUE