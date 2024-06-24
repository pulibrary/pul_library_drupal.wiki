1. Load the production database locally
   `lando drush @librarymain.prod sql-dump --result-file=/tmp/dump.sql; scp pulsys@library-prod1:/tmp/dump.sql .`

1. import the production database locally
   ```
   lando drush sql-drop -y
   lando db-import dump.sql
   lando drush cc all
   ```

1. List all the features
   Look for all overridden or needs review features
   ```
   git checkout -b update_features-$(date +"%Y-%m-%d:%H:%M:%S")
   lando drush fl
   ```
    ![Output from drush FL command](https://user-images.githubusercontent.com/1599081/66215849-607e1480-e692-11e9-84ad-b44085373223.png)
1. For each feature that has been overridden (see image above)
   ```
   lando drush fd <feature machine name>
   ```
   check to be certain the change is wanted

   ```
   lando drush fu <feature machine name> -y
   git add sites/all
   git commit -m "Updated <feature machine name>"
   ```

1. Do a final feature list to be certain you have all the updates and push the branch up to github
   ```
   lando drush fl
   git push origin HEAD
   ```
