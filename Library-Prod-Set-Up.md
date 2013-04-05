## PHP - MYSQL Install 
Followed Set Up Instructions @ http://www.tecmint.com/install-apache-mysql-php-on-redhat-centos-fedora/

Using http://rpms.famillecollet.com/enterprise/6/remi/x86_64/repoview/

* Overrode default CentOS PHP in favor of PHP 5.4.x series 
* Overrode default MYSQL in Favor of 5.5.x series

Note - The remi repo is set to auto-update right now. The PHP 5.4.x series is pretty stable at this point so I think we are okay with auto-updates. 

### PHP Libs enabled
```
sudo yum --enablerepo=remi install php-mysql php-pgsql php-pecl-mongo php-sqlite php-pecl-memcache php-pecl-memcached php-gd php-mbstring php-mcrypt php-xml php-pecl-apc php-cli php-pear php-pdo php-pecl-apc
```

## PHP APC
See the APC Status at http://library-prod.princeton.edu/apc.php

## Varnish Installation
http://www.how2centos.com/install-varnish-centos-6/
```
sudo rpm -Uvh http://repo.varnish-cache.org/redhat/varnish-3.0/el6/x86_64/varnish-libs-3.0.3-1.el6.x86_64.rpm
sudo rpm -Uvh http://repo.varnish-cache.org/redhat/varnish-3.0/el6/x86_64/varnish-docs-3.0.3-1.el6.x86_64.rpm
sudo rpm -Uvh http://repo.varnish-cache.org/redhat/varnish-3.0/el6/x86_64/varnish-3.0.3-1.el6.x86_64.rpm
```

Varnish is currently running on port 80 with the admin interface for it on 6082. 

Some good ideas on best varnish config practices for Drupal at http://www.lullabot.com/articles/varnish-multiple-web-servers-drupal

## Redis Installation
```
sudo yum install redis
```

Check the redis Cache hit/miss rate
```
redis-cli INFO | grep keyspace_
```

## Monit Install
```
sudo yum install monit
```