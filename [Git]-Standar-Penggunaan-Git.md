Level: Intermediate

Untuk developer baru yang belum pernah menggunakan git dan github, disarankan melihat tutorial lain.

## Overview

Tool versioning control yang dipakai adalah git yang memiliki mekanisme decentralized, sedangkan GitHub sebagai software versioning control secara online.

Selama ini penggunaan git untuk setiap developer berbeda-beda dan ini beberapa kali menyebabkan code conflict ketika di-merge. Pekerjaan untuk resolve conflict ini tidak efisien karena menghabiskan waktu.

Halaman ini akan menjadi rujukan dalam standar penggunaan git.

Ada 4 macam git model ([https://medium.com/@patrickporto/4-branching-workflows-for-git-30d0aaee7bf](https://medium.com/@patrickporto/4-branching-workflows-for-git-30d0aaee7bf)):
1. Git Flow
2. Github Flow
3. Gitlab Flow
4. One Flow

Yang digunakan di Ciheul Technologies adalah model pertama, yaitu: **Git Flow** ([https://nvie.com/posts/a-successful-git-branching-model/](https://nvie.com/posts/a-successful-git-branching-model/))

![git flow](https://nvie.com/img/git-model@2x.png)

Git model ini pun sudah diimplementasikan di dalam perintah `git flow`.

```
$ git flow
usage: git flow <subcommand>

Available subcommands are:
   init      Initialize a new git repo with support for the branching model.
   feature   Manage your feature branches.
   bugfix    Manage your bugfix branches.
   release   Manage your release branches.
   hotfix    Manage your hotfix branches.
   support   Manage your support branches.
   version   Shows version information.
   config    Manage your git-flow configuration.
   log       Show log deviating from base branch.

Try 'git flow <subcommand> help' for details.
```

## Git Flow

Setiap perintah `git flow` di atas terdiri dari kumpulan beberapa perintah git. Cheat sheet berikut menjelaskan dengan cukup baik. ([https://danielkummer.github.io/git-flow-cheatsheet/](https://danielkummer.github.io/git-flow-cheatsheet/)).



Deployment code harus branch `master` yang telah ditag menggunakan `git tag` di mana penomoran versi berdasarkan Semantic Versioning ([https://semver.org/](https://semver.org/))

