#How should we scope and build features

##Break down to most common point?
* Individual Entity Features, ie.  Database Resource, Library, Subject, People  
* Individual View/Page/Panel Grouping

##By "Feature"?
* Group Individual Necessary Entities into one feature

### Taxonomies:
* PUL Library - pul_library_taxonomy - tested and working on local, added Tags.  
* PUL Collections - pul_collection_taxonomy - tested and working on local, added Tags. Note, one thing I found is in this case a line "include_once 'pul_collection_taxonomy.features.inc';" was missing in the .module file, possibly causing the field groups to not be placed into the db.  I added the line and turned off and then on the feature, and it worked.  Found this to be something oft discussed http://drupal.org/node/1619154  
* PUL FAQ Topics - pul_faq_topics_taxonomy - tested and working on local.  
* PUL Hours Calendars - pul_hours_calendar - tested and working on local.
