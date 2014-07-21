Substitute your username.

``` 
<Directory "/Users/kevinreiss/Projects/librarycore/pul_library_drupal">
       Options Indexes FollowSymLinks
       AllowOverride All
       Order allow,deny
       Allow from all
    </Directory>
     Alias /searchit /Users/kevinreiss/Projects/librarycore/discoveryutils
    <Directory "/Users/kevinreiss/Projects/librarycore/discoveryutils">
      Options +Indexes
      AllowOverride All
      Order allow,deny
      Allow from all
    </Directory>
    Alias /requests /Users/kevinreiss/Projects/librarycore/catalog_apps/requests 
    <Directory "/Users/kevinreiss/Projects/librarycore/catalog_apps/requests">
      Options +Indexes
      AllowOverride All
      Order allow,deny
      Allow from all
    </Directory>
    Alias /patron /Users/kevinreiss/Projects/requests/catalog_apps/patron-auth
    <Directory "/Users/kevinreiss/Projects/requests/catalog_apps/patron-auth">
      Options +Indexes
      AllowOverride All
      Order allow,deny
      Allow from all
    </Directory>
    Alias /locator /Users/kevinreiss/Projects/locator/firestone_locator
    <Directory "/Users/kevinreiss/Projects/locator/firestone_locator">
      Options +Indexes
      AllowOverride All
      Order allow,deny
      Allow from all
    </Directory>
```