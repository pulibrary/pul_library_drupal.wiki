* Update local

1. start lando
   ```
   lando start
   ```

   Update core and any modules that are behind
1. Pull latest database from prod
   ```
   lando drush @librarymain.prod sql-dump --structure-tables-list='watchdog,sessions,cas_data_login,history,captcha_sessions,cache,cache_*' --result-file=/tmp/dump.sql; scp pulsys@library-prod3:/tmp/dump.sql .
   lando db-import dump.sql
   ```

1. update all the modules
   ```
   lando drush upc
   ```
   **OR**

   Only update core (or another module)
   ```
   lando drush pm-update drupal
   ```

1. If you see `No code updates available` stop here

1. Do a git status (Look for  .htaccess, robots, and web.config these may contain things you do not want to commit). They may also put in their own .gitignore which may not check everything in.

1. Check the status report page to make sure it shows no issues
   ```
   lando drush uli <UID>
   open uri in web page
   http://library-main.lndo.site/admin/reports/status
   ```
