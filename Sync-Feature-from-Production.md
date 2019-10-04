1. Load the production database locally
   `lando drush @librarymain.prod sql-dump --structure-tables-list='watchdog,sessions,cas_data_login,history,captcha_sessions,cache,cache_*' --result-file=/tmp/dump.sql; scp pulsys@library:/tmp/dump.sql .`

1. import the production database locally
   ```
   lando drush sql-drop -y
   lando db-import dump.sql
   ```

1. List all the features
   Look for all overridden or needs review features
   ```
   lando drush fl
   ```
