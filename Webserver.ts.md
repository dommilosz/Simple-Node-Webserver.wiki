# Webserver.ts

### Functions

* Create() - creates the webserver
* allPermissions and allPermissionsTree - variables to store permissions used in the whole process. Used to provide in accountAuth module permission manage gui.
* Endpoint module:
    * createEndPoint() - creates endpoint of selected type. Can have permissions restrictions.
    * get() - creates an GET endpoint
    * post() - creates an POST endpoint
* Endpoint.get("/jsu.js"....) - sends the jsutils.js file
* GetParams() - gets url parameters like password, hash, username and other 
* isObject() - checks is item is an object
* mergeDeep() - merges JSON deeply (used to combine permissions)
* permsToTree() - changes permissions array to JSON tree
* combineJSON() - combines 2 JSON objects.
* permToTree() - changes permission to JSON tree