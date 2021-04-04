# Config Handler

Config handler handles reading and writing config settings.

### Code
* config - declaration of config
* defaultConfig - default config, loaded if file doesn't exist
* `config = readFileFromStorageJSON('config.json');` loads config from file
* `Object.keys(defaultConfig)` - Make sure that every config property is in config.json
* setConfig() - set config value
 
