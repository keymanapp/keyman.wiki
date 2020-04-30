# https://api.keyman.com/package-version

Endpoint for getting keyboard and lexical model versions. The results will contain latest versions and links to the .kmp or .model.kmp packages. (Legacy links to s.keyman.com are excluded)

```
GET https://api.keyman.com/package-version?keyboard=<keyboard id 1>&keyboard=<keyboard id 2>&model=<lexical model id 1>&platform=<platform>
```

## Parameters
* `keyboard` : which keyboards to get updates on:
  * \<keyboard id 1> : keyboard ID for the first keyboard 
* `model` : which lexical models to get updates on:
  * \<lexical model id 1> : lexical model ID for the first lexical model
* `platform` : which platform must be supported for updates:
  * android, ios, linux, mac, [web], windows
  * This stops the API returning packages that are invalid for the target platform. If not supplied, does not filter by platform support.

## Returns
* JSON blob or HTTP/400 on invalid parameters

The valid blob will contain latest version and url for the keyboards/lexical models.

## Sample response (annotated)
```json
{
  "keyboards": {
    "khmer_angkor": { 
      "version": "1.0.3", 
      "kmp": "https://downloads.keyman.com/keyboards/khmer_angkor/1.0.3/khmer_angkor.kmp" 
    }, 
    "sil_euro_latin": { 
      "version": "1.9",
      "kmp": "https://downloads.keyman.com/keyboards/sil_euro_latin/1.9/sil_euro_latin.kmp"
    },
    "foo": {
      "error": "not found" 
    },
    "bar": {
      "error": "not available for ios"
    }
  },
  "models": {
    "nrc.en.mtnt": {
      "version": "0.1.2",
      "kmp": "https://downloads.keyman.com/models/nrc.en.mtnt/0.1.2/nrc.en.mtnt.model.kmp"
    }
  }
}
```

### Schema Definition

```json
{
  "$schema": "http://json-schema.org/schema#",
  "$ref": "#/definitions/package-version",

  "definitions": {
    "package-version": {
      "type": "object",
      "properties": {
        "keyboard": {
          "ref": "#/definitions/package-version-package"
        },
        "model": {
          "ref": "#/definitions/package-version-package"
        },
        "additionalProperties": false
      }
    },

    "package-version-package": {
      "type": "object",
      "patternProperties": {
        "^.+$": {
          "type": "object",
          "properties": {
            "version": {
              "type": "string"
            },
            "kmp": {
              "type": "string"
            },
            "error": {
              "type": "string"
            },
            "additionalProperties": false
          }
        }
      }
    }
  }
}
```

### Possible error codes

#### API errors
* `"error": "invalid parameters"` -- 400 invalid parameters
* `"error": "database error"` -- 500 database is unavailable

#### Package error codes
* `"error": "not found"` -- the package was not found in the database
* `"error": "not available for <platform>"` -- the package is found but does not work on the target platform

### References
https://medium.com/raml-api/arrays-in-query-params-33189628fa68

## History
* 30 April 2020 - changed 'url' to 'kmp' to allow for other download types in future -- e.g. bundles?
* 22 April 2020 - Draft