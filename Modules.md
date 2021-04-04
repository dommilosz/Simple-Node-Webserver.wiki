# Included modules
Modules extends webserver functionality. Modules can change how authentication works, add accounts functionality (like in accountsAuth module) and many more.

Webserver comes with a few default included modules:

- accountAuth (Allows creating user accounts with custom permissions. Adds register form.)
- adminPanel (Allows navigating between an admin only things)
- dataLogger (Allows saving data and further reading it)
- fileHost (Creates endpoints for files added by other modules. Files can have custom permissions needed to access)
- hashesPanel (Allows viewing active and expired authentication hashes)
- settingsPanel (W.I.P - Will allow editing config.json and restarting server) 

#### Server with successfully loaded modules

![image](modules_loaded.png)

#Creating your own modules

Modules have access to almost everything in the webserver. Modules can create endpoints alter authentication flow and many more. Even can change login page.

Modules are read by modulesHandler. It iterates for every folder in src/modules and if the folder contains .ts file with the same name loads it.  

There are few functions created to allow modules changing login page, way how valid passwords are checked.

To create frontend of your module simply create some html files. You can use jsutils.js file to use some functions like rendering alerts, lists, sending get and post requests.
 
 