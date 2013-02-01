Note all of this should be automated just sketching out the steops

## On Staging Server

> drush @stage sql-dump > YYYY.MM.DD.staging.sql
> tar -cf files.stage.2013.01.31.tar files/

## On Production Server

> cd /var/www/apps/library
> drush sql-dump > ~/librarybeta.2013.01.31.sql
> drush sql-drop
> drush sqlc < YYYY.MM.DD.sql

### clear redis
```
[PRINCETON\kr2@Library-Prod library]$ redis-cli
redis 127.0.0.1:6379> FLUSHALL
OK
redis 127.0.0.1:6379> exit
[PRINCETON\kr2@Library-Prod library]$ 
```

### Clear and Rebuild Indexes 
> drush sapi-c
> drush sapi-i #why doesn't this work for all 

### update files directory
> sync files directories with script......

### clear caches
> drush cc-all  

 

