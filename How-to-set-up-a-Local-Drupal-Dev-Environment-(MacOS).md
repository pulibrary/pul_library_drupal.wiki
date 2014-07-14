Before doing all this OSX 10.9 users should make sure Max OSX Developer's tools are Installed. 

1. Install Homebrew http://brew.sh/
2. Add this formula to Homebrew: https://github.com/josegonzalez/homebrew-php, see the installation section.
3. Use PHP 5.4 since 5.3 is soon to be deprecated. “brew install php54” 
4. After install PHP 5.4 it should spit out some lines that you need to add /etc/apache/httpd.conf so that the apache which ships with OXS it can find your home-brewed php
5. The OSX apache is a bit funky about permissions so it is easiest to create a virtual host in /etc/apache2/extra/httpd-vhosts.conf. (see vhosts code example below this list)
6. Add the name of the localhost name (i.e. my-local-drupal.princeton.edu) you want to use to the /etc/hosts file
7. Run “brew install drush” to get Drupal’s command line utilities. 
8. I usually [install mysql through home-brew](http://benjsicam.me/blog/how-to-install-mysql-on-mac-os-x-using-homebrew-tutorial/) as well.
9. Create a local database for Drupal use. SQL-Pro is nice Mac MySQL client, http://www.sequelpro.com/. 
10. Install drupal to a directory and make sure the virtual host definition reflects the root directory of the drupal install 

Vhosts example:
```
#
NameVirtualHost *:80

#
# VirtualHost example:
# Almost any Apache directive may go into a VirtualHost container.
# The first VirtualHost section is used for all requests that do not
# match a ServerName or ServerAlias in any <VirtualHost> block.
#
<VirtualHost *:80>
  ServerName localhost
  DocumentRoot /Library/WebServer/Documents/
</VirtualHost>

<VirtualHost *:80>
    ServerAdmin webmaster@dummy-host.example.com
    DocumentRoot "/Users/{yourusername}/Projects/librarycore/pul_library_drupal"
    ServerName local-project.princeton.edu
    ErrorLog "/private/var/log/apache2/local-project.princeton.edu-error_log"
    CustomLog "/private/var/log/apache2/local-project.princeton.edu-access_log" common
    <Directory "/Users/{yourusername}/Projects/librarycore/pul_library_drupal">
       Options Indexes FollowSymLinks
       AllowOverride All
       Order allow,deny
       Allow from all
    </Directory>
</Virtualhost>
``` 

## Solr Installation

Most Drupal sites will want to use solr to index site content.

1. TBD