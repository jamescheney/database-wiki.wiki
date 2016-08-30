# Security model
DBWiki already has a built-in authentication system with user roles.The `org.dbwiki.data.security` package provides fine-grained security policies.

## Access control model and controlled operations
Once you entered to the Edinburgh Database Wiki page,you can start to use it without login on the system. However there are different accesses for different users. 

## Changing permissions
There exist 4 types of permissions: Read Permission, Insert Permission, Delete Permission, Update permission. Only administrators can manage with permissions for other users with limited access. In addition, it is possible to change permissions for each entries of the database.  

## User interface 
The user interface of **Manage Users** page, to which you can access through **Users** on top menu, shows us the `User ID`, their `Login Name`, `Full Name` and whether they are `Administrator` or not.On **Manage Authorization** page you can easily set permissions for all users and go to `Manage by Entries`, where you are able to set permissions for each entry on the Database.  