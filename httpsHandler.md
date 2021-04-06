# HttpsHandler Module
HttpsHandler is webserver module that enables secure connection with automatic redirects to https when using http.
Module is loaded before all others modules in before server start phase.

module.ts tells moduleHandler that this module should be loaded before webserwer creation.

Https handler first loads cert and key files from fileStorage. If one of them doesn't exist it will show message and server will run in http mode.
Https handler overrides createServer function to alter webserver creation. It automaticly creates http and https servers and creates redirect from http to https.

### Usage
Place cert.pem and key.pem in files directory. Server should start in https mode. You can confirm that by seeing `https server starting on port : " + port` in console.