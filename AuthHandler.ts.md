#AuthHandler.ts

### Functions

* checkUsername() - check that the username is valid.
* overrideCheckUsername() - used by modules to override username check
* checkUserPerms() - returns permissions of user
* overrideCheckUserPerms() - overrides permission check
* returnPassword() - returns user's password
* overrideReturnPassword() - overrrides return pasword()
* getHashFromReq() - gets hash from request
* checkPermission() - check user's permission on request
* checkPerm() - check user's permission by giving user permissions array and querried permission
* Endpoint.get("/checkLogin"...) - sends user logg in state (true or false)
* Endpoint.get("/logout"....) - logouts user
* Endpoint.post("/auth") - check password provided by user, create hash for the user
* LoginRaw() - logins by providing username and password
* Login() - same as LoginRaw() but with feedback
* AddHash() - creates hash given username and password
* genHash() - generates the hash
* CheckHash() - check hash validity
* UpdateHash() - updates hash so it won't expire
* setConnTimeout() - sets timeout on user (eg after entering wrong password).
* checkLogin() - returns if user is logged in
* getUsername() - gets user username
* checkTimeout() - check that user is still on timeout
* mixinSetLoginPage() - used by plugins, changes login page.
* sendLoginPage() - sends login page to user
* checkHashes() - check all hashes and set expired as expired
* getHash() - gets hash data by given hash
* setProp() - sets hash property
* Endpoint.get("/permsRaw"...) - sends permissions tree created in webserver.ts