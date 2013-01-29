## Abstract
Princeton University Library is converting our core library website to Drupal and is planning to use Drupal as our primary platform for future website development. Drupal is also an excellent integration platform for the many non drupal in-house applications the library maintains for search and research resource delivery. We'll talk about:

* Migrating Existing LAMP Applications into Drupal
* Drupal Calendar Modules: Pros and Cons
* Using Panels, Views, Search Api, and Solr
* How Drupal entities save the day 
* Future-proofing subsite development (we hope)
* The Omega Theme as a Rapid Prototyping tool
* Responsive Drupal with Omega Theme

===== End Abstract ==============================

### Taglines
* What you prototype will become your site. 
* Entities, entities, more entities. 

## Why Drupal?  (Antonio)
* Flexibility
* Many modules serve as replacements for existing one off applications
* Modularity
* Share themes and custom code across the library sites

## Site Migration (Kevin)
* Feeds 
* Entity Field Query to Deal with Complex Mappings
* Why not Migrate Module? Hindsight is 20/20. 

## Future-Proofing Drupal

* Panels for Layout (Antonio)
* Advantages of Panes and Panels (Antonio)
* Responsive Panels? (Antonio)
* Responsive Design (Still have to fully take advantage of this) (Antonio)
* Nodes vs. Taxonomies (Both)
* Entities (Both)
> I did figure out how to access the entity reference within an entity reference within a node
     I accessed the library entity within the calendar entity from the library hours node, so seems to be right
     Used a view with two relationships, defined the calendar entity reference first, then the library entity reference

## Editor Workflows (Kevin)
* CAS Authentication 
* Panels for User Dashboards
* Permissions management (Still need to think some about how to best maintain this)

## Targeted Search (Kevin)
* An All Search
* Responsive Challenges for the All Search
* Integration with external web services. 
* Search API Solr and Views Integration
* Search results in context 
* * Database Search Results

## Creating an Open Hours calendar (Antonio)
* FullCalendar vs Calendar
* Views
* Pages

## Features (Kevin)
* When should you featurize something?
* Stick to your features 

## Staff Profiles (Kevin)
* Profile two vs. Fields attached to user entities

## Implementing Services (Antonio)
* Using Drupal to speed development of simple data in and data out services