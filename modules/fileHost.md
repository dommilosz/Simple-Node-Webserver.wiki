# FileHost module
fileHost is a module allowing other plugins to deploy files

#### Usage in other modules:
`additionalFiles["name"] = addFiles;`

`addFiles` - Array of `{id: id, html: html, perm: "permission.permission"}`

* id - unique identifier of file. 2 Entries with the same id will override.
* html - content to be displayed
* perm - permission to access

#### Accessing the files
Go to endpoint `/view/id` where id is your file id. You should see your file.