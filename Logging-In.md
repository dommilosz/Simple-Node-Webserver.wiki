# Logging in
### Vanilla webserver
In vanilla webserver you can log into the server by using
- Any Username
- Password set in config

According to which password you type you will get admin or user permissions.
- password: user's password
- admin_password: admin's password

### accountAuth module
You can log in with automatically created admin account: 

Username: `root`<br>
Password: `<admin_password in config.json>`

You can also create new accounts which will be described in `accountAuth` module documentation.

You will gain permissions connected with account you are logging in.

### Login page
![image](login_page.png)