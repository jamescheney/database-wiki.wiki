# Security model
DBWiki already has a built-in authentication system with user roles.The `org.dbwiki.data.security` package provides fine-grained security policies.

## Access control model and controlled operations
Once you entered to the DBWiki page,you can start to use it without login on the system. However there are 3 levels of granularity for permissions:

* Authentication mode:set on the "Edit Database Wiki" page by the three flags "Never login (NO AUTHENTICATION), Login for updates (WRITE-ONLY AUTHENTICATION, or Always login (FULL AUTHENTICATION)", which determine whether a user needs to log in for write access or both read and write access.

* Collection-level authorization:sets whether a user is allowed or not allowed to read insert, delete or update data for a whole collection, in the "Manage access authority" page

* Entry-level authorization:sets whether a user is allowed or not allowed to read insert, delete or update data for a specific entry for a collection.

## User interface 
The user interface of **Managing Users** page, to which you can access through **Users** on top menu, shows us the `User ID`, their `Login Name`, `Full Name` and whether they are `Administrator` or not. 

## Changing permissions
There exist 4 types of permissions: Read Permission, Insert Permission, Delete Permission, Update permission. Only administrators can manage with permissions for other users with limited access. In addition, it is possible to change permissions for each entries of the database. On **Manage Authorization** page you can easily set permissions for all users and by going to `Manage by Entries`, where you are able to set permissions for each entry on the database.  
