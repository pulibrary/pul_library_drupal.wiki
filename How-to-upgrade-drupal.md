* Update local

Update core and any modules that are behind
1.  Pull latest database from prod
```
lando drush @librarymain.prod sql-dump --structure-tables-list='watchdog,sessions,cas_data_login,history,captcha_sessions,cache,cache_*' --result-file=/tmp/dump.sql; scp pulsys@library-prod3:/tmp/dump.sql .
```

1.  update all the modules
```
lando start
lando drush upc
```
**OR**
Only update core (or another module)
```
lando drush pm-update drupal
```

