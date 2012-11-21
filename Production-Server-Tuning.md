## Apache

* gzip compression enabled for most common mime/types with mod_deflate
* MaxClient Set to 128

## PHP

## MySQL

* Innodb buffer set to 256M - can hold current DB entirely in memory

Check total MySQL DB size
```
[PRINCETON\kr2@Library-Prod library]$ sudo du -hs /var/lib/mysql
164M	/var/lib/mysql
```