# https://downloads.keyman.com/api/keyboard

````
GET https://downloads.keyman.com/api/keyboard[/version]/id
````

Finds the available downloads for a given keyboard id.
  
## Parameters
* `[id]`          The keyboard we want to find downloads for.
* `[version]`     The content format version to return. If omitted, returns version 1.0 format.

## Returns
* JSON blob or HTTP/400 on invalid parameters

## Notes

* Supported versions are `1.0`. Other versions will return HTTP/400

# JSON blob format

## Version 1.0 format

````    
    {
      // "base": "https://download.keyman.com/keyboards/<id>/<kbdver>/",
      
      "windows": "https://download.keyman.com/keyboards/<id>/<kbdver>/keymandesktop-<ver>-<id>-<kbdver>.exe",?
      
      // future: "mac", "ios", "android", "web"?:
      
      "json": "https://keyman.com/keyboards/<id>.json",
      "js": "https://download.keyman.com/keyboards/<id>/<kbdver>/<id>-<kbdver>.js",
      "kmp": "https://download.keyman.com/keyboards/<id>/<kbdver>/<id>.kmp"
    }
````

## To do

* Add .download_info files for each file and reference those for v2.0 of the api
* Support .kmp based downloads for Android, iOS once supported by apps
* Report on multiple versions of the keyboards

## History

* API Version 1.0, 17 November 2017

