## Production Server Startup

http://library-prod.princeton.edu

application root: /var/www/apps/library

Essential Services that should be registered at Startup Time
* httpd /etc/init.d/httpd start
* mysql /etc/init.d/mysqld start
* redis /etc/init.d/redis start
* solr (via Jetty) /etc/init.d/jetty start
* varnish /etc/init.d/varnish start
 