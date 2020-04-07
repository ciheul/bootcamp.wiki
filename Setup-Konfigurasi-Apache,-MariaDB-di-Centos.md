# Apache

### Install Apache

```
$ sudo yum update httpd
$ sudo yum install httpd
```

### Start/Stop Apache

```
$ sudo systemctl start httpd
$ sudo systemctl stop httpd
$ sudo systemctl status httpd
```

Jika tulisan di bawah muncul:

```
Welcome to CentOS
The Community ENTerprise Operating System
```

Port 80 sedang digunakan oleh nginx.

```
Testing 123...
This page is used to test the proper operation of the Apache HTTP server after it has been installed. If you can read this page it means that this site is working properly. This server is powered by CentOS.
```

Port 80 sedang digunakan oleh Apache.

# MariaDB

Tulisan ini menggunakan MariaDB 10.14 pada Centos 7.7.

```
$ sudo vi /etc/yum.repos.d/mariadb.repo
```

```
[mariadb]
name = MariaDB
baseurl = http://yum.mariadb.org/10.4/rhel7-amd64
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1
```

```
$ sudo yum update
$ sudo yum install
$ sudo yum install MariaDB-server MariaDB-client
```

Perhatikan yang diinstal adalah MariaDB 10.14, bukan MySQL. Cara start seperti yang ada di bawah:

```
$ sudo systemctl start mariadb
$ sudo /usr/bin/mysql_secure_installation
// set new root password
```



