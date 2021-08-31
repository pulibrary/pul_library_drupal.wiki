1. run `lando drush fc --not-exported` Select the field_base component number from the list
   Note the name of your new field.  Should be near the bottom of the list.  We will call it <field name>
    for example `field_base:field_campus_map_url`
1. run `lando drush fe library_buildings <field name>`
1. run `git status` to see the changes
1. commit your changes


