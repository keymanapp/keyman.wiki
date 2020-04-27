# https://downloads.keyman.com/api/bundles

```
GET https://downloads.keyman.com/api/bundles/<filter>
```

Reports on bundled versions of Keyman Desktop + keyboard from the downloads server.

## API Use Notice

This internal-use-only API is intended for use by api.keyman.com and (*.)keyman.com and by maintenance tasks. It may change without notice. Do not use this API within Keyman or other apps or on 3rd party web sites.

## Parameters

* `<filter>`: which bundles to report on, one of:
    * `all`: returns all bundles on the server
    * `current`: returns latest version of each bundle
    * `missing`: returns bundles that have never been built
    * `outdated`: returns bundles that contain old versions of either Keyman Desktop or keyboard
    * `expired`: returns bundles that could be deleted because they are no longer offered for downlaod through keyman.com

## Returns

* JSON blob or HTTP/400 on invalid parameters
* [Schema](https://downloads.keyman.com/api/schemas/bundles/1.0)

## Sample response (annotated)

```
{
  "khmer_angkor": {
    "versions": {
      "1.1": {
        "windows": {
            "12.0.52.0": {
              url: "/keyboards/khmer_angkor/1.1/keymandesktop-12.0.52.0-khmer_angkor-1.1.exe", // for all, current, expired
              missing: true    // for missing, outdated
            }, ...
        ]
      }, ...
    }
  }, ...
}
```

## History

* 4 November 2019 - Version 1.0

