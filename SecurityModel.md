# Security model
DBWiki already has a built-in authentication system with user roles.The `org.dbwiki.data.security` package provides fine-grained security policies.

## Access control model and controlled operations
Once you entered to the DBWiki page,you can start to use it without login on the system. However there are 3 levels of granularity for permissions:

* Authentication mode determine whether a user needs to log in for write access or both read and write access.

* Collection-level authorization:sets whether a user is allowed or not allowed to read insert, delete or update data for a whole collection, in the "Manage access authority" page.

* Entry-level authorization:sets whether a user is allowed or not allowed to read insert, delete or update data for a specific entry for a collection.

## Managing users
The user interface of **Manage Users** page, to which you can access through **Users** on top menu, shows us the `User ID`, their `Login Name`, `Full Name` and whether they are `Administrator` or not. 

## Changing permissions
There exist 4 types of permissions: Read Permission, Insert Permission, Delete Permission, Update permission. Only administrators can manage with permissions for other users with limited access. In addition, it is possible to change permissions for each entries of the database. On **Manage Authorization** page you can easily set permissions for all users and by going to `Manage by Entries`, you are able to set permissions for each entry on the database.Below there are examples on changing permissions in each 3 levels of authorization.
### For setting Authentication mode: 
1. Go to the "Edit Database Wiki" page 
2. on Authentication mode there choose one of the three flags "Never login (_NO AUTHENTICATION_), Login for updates (_WRITE-ONLY AUTHENTICATION_), or Always login (_FULL AUTHENTICATION_)".

### For setting Collection-level authorization:

### For setting Entry-level authorization:

## Policies' disagreement


