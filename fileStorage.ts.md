# fileStorage.ts
FileStorage.ts allows in easy way saving and reading files by modules and webserver.

### Functions
* readFileFromStorage() - reads file from storage (string)
* readFileFromStorageJSON() - reads file and converts it to JSON
* readFileFromStorageJSON_Safe() - the same as readFileFromStorageJSON() but in try{} catch{}
* writeFileToStorage() - writes file to storage
* writeFileToStorageJSON() - writes converted to string json