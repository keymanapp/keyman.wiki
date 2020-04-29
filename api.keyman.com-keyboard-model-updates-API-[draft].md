https://api.keyman.com/update/

Endpoint for getting keyboard and lexical model updates. The results will contain latest versions and links to the .kmp or .model.kmp packages. (Legacy links to s.keyman.com are excluded)

```
GET https://api.keyman.com/update?keyboard=<keyboard id 1>&keyboard=<keyboard id 2>&model=<lexical model id 1>
```

## Parameters
* `keyboard` : which keyboards to get updates on:
  * \<keyboard id 1> : keyboard ID for the first keyboard 
* `model` : which lexical models to get updates on:
  * \<lexical model id 1> : lexical model ID for the first lexical model

## Returns
* JSON blob or HTTP/400 on invalid parameters

The valid blob will contain latest version and url for the keyboards/lexical models.

## Sample response (annotated)
```json
{
  "keyboards": {
    "khmer_angkor": { 
      "version": "1.0.3", 
      "kmp": "https://downloads.keyman.com/keyboard/khmer_angkor/1.0.3/khmer_angkor.kmp" 
    }, 
    "sil_euro_latin": { 
      "version": "2.0",
      "kmp": "https://downloads.keyman.com/keyboard/sil_euro_latin/2.0/sil_euro_latin.kmp"
    },
    "foo": {
      "error": "not found" 
    }
  },
  "models": {
    "nrc.en.mtnt": {
      "version": "1.0.2",
      "kmp": "https://downloads.keyman.com/models/nrc.en.mtnt/1.0.2/nrc.en.mtnt.model.kmp"
    }
  }
}
```

### References
https://medium.com/raml-api/arrays-in-query-params-33189628fa68

## History
* 30 April 2020 - changed 'url' to 'kmp' to allow for other download types in future -- e.g. bundles?
* 22 April 2020 - Draft