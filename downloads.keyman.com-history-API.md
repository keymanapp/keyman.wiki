# https://downloads.keyman.com/api/history

````
GET https://downloads.keyman.com/api/history/<platform>/[version]
````

Obtains the latest available history.md file contents for the specified platform.
  
## API Use Notice

This internal-use-only API is intended for use by api.keyman.com and (*.)keyman.com and by maintenance tasks. It may change without notice. Do not use this API within Keyman or other apps or on 3rd party web sites.

## Parameters
* `<platform>`    The target platform. Required for API version 1.0.
* `[version]`     The content format version to return. If omitted, returns version 1.0 format.
    * 1.0 - Returns Keyman version history up to 13.0
    * 2.0 - Returns Keyman version history from 14.0 onward. If platform isn't specified, the entire Keyman history for 14.0+ is returned.

## Returns
* JSON blob or HTTP/400 on invalid parameters

## Notes

* Supported platforms are `android`, `ios`, `mac`, `web`, `windows`, `developer`, `linux`. Other platforms will return HTTP/400

## history.MD format

See [https://github.com/keymanapp/keyman/wiki/history.MD-format](https://github.com/keymanapp/keyman/wiki/history.MD-format).

## History

* API Version 2.0, 26 Nov 2020
* API Version 1.0, 29 Sept 2017