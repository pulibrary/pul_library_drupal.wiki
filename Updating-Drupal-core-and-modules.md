Make sure site has most recent code from git master branch.

Update all modules/core updates:
`drush upc` 

Update specific module:
`drush upc name-of-module` (e.g. `drush upc views`)

Note: If upc doesn't pick up updates needed, run `drush pm-refresh`

`drush cc all`

`git add .`
`git commit ...`
`git push origin master`

For main library site test on library-stage and look at watchdog.