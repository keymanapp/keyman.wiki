# https://downloads.keyman.com/api/history

````
GET https://downloads.keyman.com/api/history/<platform>
````

Obtains the latest available history.md file contents for the specified platform.
  
## Parameters
* `<platform>`    The target platform.
* `[version]`     The content format version to return. If omitted, returns version 1.0 format.

## Returns
* JSON blob or HTTP/400 on invalid parameters

## Notes

* Supported platforms are `android`, `ios`, `mac`, `web`, `windows`, `developer`, `linux`. Other platforms will return HTTP/400

## history.MD format

See [https://github.com/keymanapp/keyman/wiki/history.MD-format](https://github.com/keymanapp/keyman/wiki/history.MD-format).

## History

* API Version 1.0, 29 Sept 2017