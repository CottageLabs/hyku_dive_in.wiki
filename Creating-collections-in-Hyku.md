## Collections and Admin Sets
This [faq page](http://samvera.github.io/admin-sets-as-collections-faq.html) has a good explanation of collections and admin sets

## Collection types
The default collection type is an admin set which cannot be edited / deleted. 

You could disable users from assigning works to admin sets from the feature page - http://repo1.localhost:8080/admin/features?locale=en. Select _Features_ from the sidebar, listed under _CONFIGURATION_ as an administrator.

To create, view and edit collection types, select _Settings -> Collection types_ from the sidebar, listed under _CONFIGURATION_, as an administrator.

http://repo1.localhost:8080/admin/collection_types?locale=en

## Collections
These can be accessed by selection _Collections_ from the sidebar, listed under _REPOSITORY CONTENTS_

### View collections
http://repo1.localhost:8080/dashboard/my/collections?locale=en

### Create collections
http://repo1.localhost:8080/dashboard/collections/new?locale=en&collection_type_id=1

### Assign works to collections
If you click a collection of a type other than the default admin set, you can assign works to it and nest it.

When choosing a collection type, the edit form displays the correct one, based on type. This feature does not seem to work well, unless there is atleast one other collection type

### Change collection visibility settings
Currently collections seem to be private and there is no ability to modify it in the edit UI.

## Admin Sets
You can assign workflows to admin sets, choose a few visibility settings and assign users.

### View admin sets
 * Admin sets are now listed under collections. 
    * Click on the name of collection to view it
    * If you would like to view just the admin sets, visit http://repo1.localhost:8080/admin/admin_sets/

### To create a new admin set
When creating a new collection, if the collection type is selected to be Admin Set, it will go to the existing New form for Admin Sets. 

It will invoke the URL http://repo1.localhost:8080/admin/admin_sets/new?locale=en

### To edit an Admin set
When editing an Admin Set, it will go to the existing Edit for for Admin Sets. 

It will invoke the URL http://repo1.localhost:8080/admin/admin_sets/admin_set%2Fdefault/edit?locale=en
