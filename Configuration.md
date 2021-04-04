# Configuration:
After first run in main folder should appear files directory. Config file (config.json) should be created in this directory automaticly.

### Example config.json file:
```
{
    "auth": {
        "token_lifetime": 30000,
        "invalidTimeout": 10000
    },
    "ports": {
        "web": 8080
    },
    "openBrowserOnStart": false,
    "password": "admin",
    "admin_password": "admin123",
    "showModuleLoadingErrors": true
}
```

### Options to configure:
- `auth.token_lifetime` [secounds]: Lifetime of created token in login page. After this time token would be expired and cannot be used anymore.
- `auth.invalidTimeout` [ms]: Timeout after entering wrong password. User have to wait until it passes.
- `ports.web` [port]: Port on which the webserver is running.
- `openBrowserOnStart` [boolean]: Should server open browser with it's localhost adress.
- `password`: Password used to login as non admin user (Overrided by accountAuth module)
- `admin_password`: Password used to login as admin user (in accountAuth username is root)
- `showModuleLoadingErrors` [boolean]: Should moduleHandler output errors while loading modules.