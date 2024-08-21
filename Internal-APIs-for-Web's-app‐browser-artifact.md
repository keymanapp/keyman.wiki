Known internal APIs in use for Web's `app/browser` build product:

### `keyman.views`

This object publishes constructors for all OSK variants that app/browser supports.  Constructing a new OSK with one of them, then setting it to `keyman.osk`, will allow use of a non-default OSK type.

This feature is used for Developer's web-keyboard test-host page; `InlinedOSKView` is the OSK type utilized there.

### `keyman.keyboardRequisitioner.cache.fetchKeyboard()`
  - See https://github.com/keymanapp/help.keyman.com/pull/1272 - it's used to fetch, but not activate, keyboards while building doc-keyboard 'images' for keyboard-specific help pages.

### `keyman.register`

This is _primarily_ used for responses from the Keyman repository Cloud API.  In such cases, there is an existing query started by Web that the response is associated with.

Additionally, it is used _directly_ by keymanweb.com with a pre-cached "all keyboards" query result.
- Refer to https://github.com/keymanapp/keyman/pull/9304.