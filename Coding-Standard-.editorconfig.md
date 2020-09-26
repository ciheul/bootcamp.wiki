Editor Config memastikan coding style yang digunakan konsisten ketika menulis code di text editor. Laravel sudah menyiapkan file `.editorconfig`.

Untuk melihat lebih detil mengenai Editor Config:
[https://editorconfig.org/](https://editorconfig.org/)

Menurut official web, bagi pengguna Visual Studio secara otomatis konfigurasi Editor Config akan langsung diterapkan pada editor. Jadi tidak perlu lagi ada perubahan.

Namun demikian, bagi pengguna Sublime Text, konfigurasi Editor Config tidak langsung otomatis diterapkan. Ada beberapa step yang perlu dilakukan seperti dijelaskan pada:

[https://github.com/sindresorhus/editorconfig-sublime#readme](https://github.com/sindresorhus/editorconfig-sublime#readme)

Langkah-langkah tersebut (pada Mac OS):
1. (Opsional) Jika Package Control belum terinstal pada Sublime Text, klik menu Tools > Install Package Control...
2. Klik menu Sublime Text > Preference > Package Control
3. Pilih Package Control: Install Package
4. Ketik EditorConfig.
5. Klik EditorConfig untuk meng-instal.

Setting file `.editorconfig` seperti di bawah ini:

```
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
indent_style = space
indent_size = 4
trim_trailing_whitespace = true

[*.md]
trim_trailing_whitespace = false

[*.{yml,yaml}]
indent_size = 2

[*.php]
indent_style = space
indent_size = 4

[**.blade.php]
indent_style = space
indent_size = 2

[*.html]
indent_style = space
indent_size = 2

[*.js]
indent_style = space
indent_size = 2
```

