Generally you wish to clone the Drupal database and site asset files from the production environment to your local development environment. You'll want to set up a drush alias for both your local development site and the remote production in order to keep the commands concise.

## Set Up Drush Aliases

In this case we'll do a production alias called "libraryprod" and local development alias called "liblocal".

## Keeping the database in sync

> 

## Keeping the file system in sync

> drush rsync @libraryprod:%files/ @liblocal:%files
Output should be
```
