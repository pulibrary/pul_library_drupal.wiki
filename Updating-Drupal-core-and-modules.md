1. Make sure site has most recent code from git master branch.

2. Update all modules/core updates:
`drush upc` 

 Update specific module:
`drush upc name-of-module` (e.g. `drush upc views`)

 Note: If upc doesn't pick up updates needed, run `drush pm-refresh`

3. `drush cc all`

4. Commit and push updates to git. 

For main library site test on library-stage and look at watchdog for issues.