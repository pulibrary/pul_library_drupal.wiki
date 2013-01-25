## Abstract
Princeton University Library is converting our main library presence to Drupal and is looking to use Drupal as our primary web content for future website development. Drupal is also an excellent integration platform for the many non drupal in-house applications the library maintains for search and research resource delivery. We'll talk about:

* Migrating Existing Lamp Applications into Drupal
* Drupal Calendar Systems
* Using Panels, Views, Search Api, and Solr to embed contextual search throughout the site
* How Drupal entities save the day 
* Future-proofing subsite development (we hope)
* Responsive Drupal
* Omega Theme as a Rapid Prototyping tool

===== End Abstract ==============================

### Taglines
* What you prototype will become your site. 
* Entities, entities, more entities. 

## Why Drupal?
* Flexibility
* Many modules serve as replacements for existing one off applications
* Modularity
* Share themes and custom code across the library sites

## Site Migration 
* Feeds 
* Entity Field Query to Deal with Complex Mappings
* Why not Migrate Module? Hindsight is 20/20. 

## Future-Proofing Drupal
* Entities 
> I did figure out how to access the entity reference within an entity reference within a node
     I accessed the library entity within the calendar entity from the library hours node, so seems to be right
     Used a view with two relationships, defined the calendar entity reference first, then the library entity reference
* Responsive Design (Still have to fully take advantage of this)
* Nodes vs. Taxonomies
* Panels for Layout
* Responsive Panels? 
* Advantages of Panes and Panels

## Editor Workflows
* CAS Authentication
* Panels for User Dashboards
* Permissions management (Still need to think some about how to best maintain this)

## Targeted Search
* An All Search
* Responsive Challenges for the All Search
* Integration with external web services. 
* Search API Solr and Views Integration
* Search results in context 
* * Database Search Results

## Creating an Open Hours calendar
* FullCalendar vs Calendar
* Views
* Pages

## Features
* When should you featurize something?
* Stick to your features 

## Staff Profiles
* Profile two vs. Fields attached to user entities