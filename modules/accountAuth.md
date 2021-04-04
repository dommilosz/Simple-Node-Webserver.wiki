# AccountAuth module
accountAuth is a webserver module. It changes how logging in works.
Users have to register account and use it when logging in.

### Registering accounts
Users can register new accounts using `/register` endpoint
![image](accountauth-register.png)

- `username` field: Users type here name of the accounts. Any length is accepted.
- `password` field: Users type here password of the account. Any length.

Username and password are encoded in Base64 to ensure that no errors happen when using weird characters.

- `ADMIN/USER` select: Determines permission level of user. (Note: Users without `auth.register.admin` permission or users not logged at all will always register user account when trying to register admin)
- `CREATE` button: Creates an account. Alert with feedback should appear.

### How logging in works?

accountAuth module overrides `returnPassword` and `checkUsername` and `checkUserPerms` from authHandler to properly implement checking for valid username, password and returning custom permissions

## Accounts Management

Account manager is located in endpoint `/accounts`
![image](accountauth-manager.png)

Manager shows all accounts (except of root accounts)

After clicking on one of the accounts. Window will appear. It shows permissions, name, and password of the account.
![image](accountauth-account-edit.png)

To show the password click Show Pass.

### Permissions manager

Accounts manager can edit accounts permissions. Click button Change Permissions to open permission manager.

![image](accountauth-permedit.png)

Using checkboxes you can edit user's permissions!
Click Save to save changes.