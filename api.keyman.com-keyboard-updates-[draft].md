https://api.keyman.com/version/

```
GET https://api.keyman.com/version/keyboard?id=<keyboard id 1>&id=<keyboard id 2>&id=<keyboard id 3>
```

## Parameters
* \<keyboard id> : keyboard ID for the keyboards to query updates

## Returns
* JSON blob or HTTP/400 on invalid parameters

## Sample response (annotated)
```
{
  "khmer_angkor": { 
    "version: "1.0.3", 
    "url": "https://download.keyman.com/keyboard/khmer_angkor/1.0.3/khmer_angkor.kmp" 
  }, 
  "sil_euro_latin": { 
    "version": "2.0", ... 
  },
  "foo": {
    "error": "not found" 
  }
}
```

## Questions
* Does this endpoint only return result for kmp's? (exclude legacy URls to s.keyman.com)
* Can we use an array of keyboard ID's in the query?
* Will models be handled in a similar way?

## History
* 22 April 2020 - Draft