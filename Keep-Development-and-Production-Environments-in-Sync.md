Generally you wish to clone the Drupal database and site asset files from the production environment to your local development environment. You'll want to set up a drush alias for both your local development site and the remote production in order to keep the commands concise.

## Set Up Drush Aliases

In this case we'll do a production alias called "libraryprod" and local development alias called "liblocal". These should be recorded in a file called "aliases.drushrc.php" in your $HOME/.drush directory.

### libraryprod (includes a reference an SSH keypair registered as an authorized key on the production server)

### liblocal (your local development site)

## Keeping the database in sync

>  drush sql-sync @libraryprod @liblocal
Output should be
```

You will destroy data in library_prod and replace with data from library-prod.princeton.edu/library_prod.

You might want to make a backup first, using the sql-dump command.

Do you really want to continue? (y/n): y
```

## Keeping the file system in sync

> drush rsync @libraryprod:%files/ @liblocal:%files
Output should be
```
You will destroy data from /Users/kevinreiss/Projects/librarycore/pul_library_drupal/sites/default/files and replace with data from drupal@library-prod.princeton.edu:/var/www/apps/library/sites/default/files/
Do you really want to continue? (y/n): y
```

## What Drush Aliases are available
The command "drush sa" will always report back a list of available aliases.

Example Output:
```
> drush sa
liblocal
libraryprod
librarystage
none
rbsc-dev
rbsc-local
rbsc-stage
self
test
transcriptions
```
