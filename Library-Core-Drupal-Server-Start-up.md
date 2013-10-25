## Production Server Startup

### HTTP Server General Info
* hostname: library-prod.princeton.edu
* url: http://library.princeton.edu/
* Drupal application root: /var/www/apps/library
* "Searchit" web service application root: /var/www/apps/searchit (this directory contains an instance of https://github.com/pulibrary/discoveryutils) 

### Essential Services registered at Startup Time
* httpd /etc/init.d/httpd start
* mysql /etc/init.d/mysqld start
* redis /etc/init.d/redis start
* solr (via Jetty) /etc/init.d/jetty start
* varnish /etc/init.d/varnish start 

## Development Server Set-up
http://library-dev.princeton.edu

### HTTPD Info
* http://library-dev.princeton - application root: /var/www/html
* http://library-test.princeton.edu - application root: /var/www/apps/library-test
* http://library-stage.princeton.edu - application root: /var/www/apps/library-stage

Essential Services registered at Startup Time
* Varnish /etc/init.d/httpd start
* httpd /etc/init.d/httpd start
* mysql /etc/init.d/mysqld start
* redis /etc/init.d/redis start
* solr (via Jetty) /etc/init.d/jetty start

