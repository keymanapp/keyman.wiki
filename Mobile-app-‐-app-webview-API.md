There are a number of internal API functions exposed by the app/webview build of Keyman Engine for Web designed to facilitate its (embedded) use within Keyman for Android and Keyman for iOS.  These are not intended for general public use of Keyman Engine for Web; some of these components don't even exist within app/browser builds.

Raw list of API endpoints (as of 18.0.92 + 17.0-stable):

- `keyman.context`
    - `.setSelection`
    - `.setText`
- `keyman.core.activeKeyboard.refreshLayouts()`
- `keyman.core.languageProcessor.on('statechange')`
- `keyman.core.languageProcessor.mayPredict, .mayCorrect`
- `keyman.hardKeyboard.raiseKeyEvent(...)`
- `keyman.osk.gestureParams`
- `keyman.osk.bannerController.inactiveBanner`
- `keyman.osk.bannerView.activeBannerHeight`
- `keyman.osk.vkbd.currentLayer.globeKey.highlight()`
- `keyman.config.spacebarText`

### `keyman.context`

`keyman.context` specifies and represents the active context used for keystroke processing.  It should be kept synchronized with the host application's context at all times.

`keyman.context.setText()` is used to synchronize the string contents of text, with the caret automatically moved to the end of the resulting context in app/webview.  This should generally be followed up with a call to `keyman.context.setSelection()`, which is used to relocate the caret
to the correct position within the context.  

#### `keyman.context.setText(text: string)

Replaces the current app/webview context's content with `text`, relocating the caret to its end.

#### `keyman.context.setSelection(start: number, end?: number)

Relocates the caret (selection point) with the current app/webview context to the index indicated by `start`.  If `end` is not specified, the selection will be of width zero - a standard caret.  If `end` _is_ specified, it will be interpreted as an end-index for the selection.

### `keyman.core.activeKeyboard.refreshLayouts()`

🚧 Upon inspection, this appears to be deprecated as an internal API... but it _is_ still present. 🚧 

Intended for use whenever the host WebView is resized, which should also resize the keyboard.  In such a case, we need to ensure that keyboard layouts are rebuilt / refreshed - a call here will erase the cached version of the layout so that it will be rebuilt.

### `keyman.core.languageProcessor.on('statechange', handler: (state: string) => void)`

This event signals changes in the activation state for predictive text and the suggestion banner.

Valid states:
- `'inactive'` - no predictive-text model is loaded for the active keyboard
- `'active'` - a predictive-text model is either loaded or loading for the active keyboard
- `'configured'`  - the predictive-text model is fully prepared and ready to generate suggestions; the OSK will also be showing a suggestion banner.

### `keyman.core.languageProcessor.mayPredict`, `.mayCorrect`

These two properties control what parts of the predictive-text engine are available.

- `.mayCorrect` - when false, no fat-finger data is utilized for predictive-text operations.  Ideally, no text-correction whatsoever should occur.
- `.mayPredict` - when false, predictive-text as a whole should be disabled, with no suggestions being generated.

### `keyman.hardKeyboard.raiseKeyEvent(code: number, shift: number, lstates: number)`

This method is intended for processing keystrokes on a physical keyboard paired with the user's mobile device.

- `code` - the numeric code for the key's identifier
- `shift` - the code for the active shift-state
- `lstates` - the code for the active lock-state

These are all defined within `web/src/engine/keyboard/src/codes.ts`.  They are also published from `@keymanapp/common-types` as `ModifierKeyConstants` and `USVirtualKeyCodes`.

- `code` - expected values may be found within `Codes.keyCodes` & `USVirtualKeyCodes`
- `shift` - expected values may be found within `Codes.modifierCodes` & `ModifierKeyConstants` - all values 0x00FF and below; before the named constants `CAPS` / `CAPITALFLAG`
- `lstates` - the remaining entries within `Codes.modifierCodes` & `ModifierKeyConstants`.
