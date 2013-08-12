The Drupal services and services views modules are used to generate basic json and xml views of the content below:

Hours - http://library.princeton.edu/services/hours.json

Libraries - http://library.princeton.edu/services/libraries.json

These two are ingested by an external Silex app which combines and reformats the data to match the Kurogo system used by the University for the mobile app. Served up on Libwebprod, ProxyPassed from Library.

http://library.princeton.edu/services/libraries/libraries.json