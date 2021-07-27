# Keyman for Web Acceptance Test Procedures #

1. These test procedures are to be run before moving from alpha to beta, or beta to stable, or before PRs are merged into stable branches.
2. Copy these checklists of tests into a new issue (for tier transitions) or a comment on the PR.
3. When annotating results, use `>` at the start of a new line under the checkbox to note the result. (For an example, see #3973).

Remember that KeymanWeb is embedded into the iOS and Android apps, thus we need to ensure that those work properly with a KMW release as well.  See the [Android](https://github.com/keymanapp/keyman/wiki/User-Test---Android) and [iOS](https://github.com/keymanapp/keyman/wiki/User-Testing-for-iOS/) instructions.

## Visual Inspection of master branch
- [ ] ![Build Status](https://build.palaso.org/app/rest/builds/buildType:(id:Keymanweb_Build)/statusIcon) Verify latest CI build of [the KeymanWeb master](https://build.palaso.org/viewType.html?buildTypeId=Keymanweb_Build) is successful
- [ ] ![Build Status](https://build.palaso.org/app/rest/builds/buildType:(id:KeymanAndroid_Build)/statusIcon) Verify latest CI build of [the Android master](https://build.palaso.org/viewType.html?buildTypeId=KeymanAndroid_Build) is successful
- [ ] ![Build Status](https://build.palaso.org/app/rest/builds/buildType:(id:Keyman_iOS_Master)/statusIcon) Verify latest CI build of [the iOS master](https://build.palaso.org/viewType.html?buildTypeId=Keyman_iOS_Master) is successful
- [ ] Verify `web/history.md` contains information on all the current changes.

## Testing Platforms

Ensure that all tests in the selections below are run on a representative set of the following browsers and setups:

- [ ] Windows / Edge
- [ ] Windows / Firefox
- [ ] Windows / Chrome
- [ ] MacOS / Safari
- [ ] MacOS / Chrome
- [ ] MacOS / Firefox
- [ ] Linux / *
- [ ] Android / native browser (without external keyboard)
- [ ] Android / native browser (with external keyboard)
- [ ] Android / Chrome (without external keyboard)
- [ ] Android / Chrome (with external keyboard)
- [ ] iPhone / Safari (without external keyboard)
- [ ] iPhone / Safari (with external keyboard)
- [ ] iPad / Safari (without external keyboard)
- [ ] iPad / Safari (with external keyboard)

Testing on the following is optional, as it is no longer officially supported (as of 14.0):
- [ ] Windows / Internet Explorer (v11+, as earlier versions do not support MutationObservers)

## Tests

- [ ] Utilize the `web/testing/attachment-api` samples page to ensure the following:
  - [ ] `'auto'` attachment mode properly and automatically attaches to each dynamically-added control.
  - [ ] `'manual'` attachment mode results in a page with no KMW-activated controls.
  - [ ] Each 'attached' control functions as expected for the keyboard(s) selected.
  - [ ] KeymanWeb properly attaches to and detaches from each relevant type of control with the page's API-interface controls.
  - [ ] Confirm that the independent-keyboard management API functions correctly.
  - While we do have automated tests as a first layer of defense for Attachment API issues, the behavior and interactions are complex enough to warrant manual inspection as well.

- [ ] Utilize the `web/samples/minified.html` sample page to ensure the following:
  - [ ] KMW properly handles input to the controls.
  - [ ] Attempt to add the following keyboards:
    - [ ] Using the "Add a keyboard by keyboard name" section, add `sil_ipa`.  (For our currently-deprecated IPA keyboard.)
      - [ ] For physical devices, ensure the key sequence `n>` produces `ŋ`.
      - [ ] For touch devices, `ŋ` should be a subkey of `n` - ensure it works.
    - [ ] Using the "Add a keyboard by BCP-47 language code" section, add `km`.
    - [ ] Using the "Add a keyboard by keyboard name" section, add `khmer_angkor`.
      - [ ] If using a physical keyboard, ensure the key sequence `CTRL ALT B` produces `ឞ`.
      - [ ] Type in the following sequence on touch:  ស, ុ, ្រ (subkey of រ), ក.  You should see ស្រុក.
        - [ ] On a physical device, typing the following (US) keys in sequence performs the same test:  s, u, j, r, k.
      - [ ] Continuing from the last test, hit backspace in sequence.  As this is a reorder (keyboard) rule test, you should see:
        - ស្រុ
        - ស្រ
        - ស
    - [ ] Using the "Add a keyboard by language name(s) section", add `spanish`.
  - [ ] Swap to the Swedish keyboard.
    - [ ] If using a physical keyboard, ensure the key sequence `'e` produces `é` and that `o\e` produces `œ`.
    - [ ] If using a touch-based keyboard, use long-press `.` to output `'` and then press `e`.  The two characters should not combine.
    - [ ] If using a touch-based keyboard, ensure that long-press `p` and SHIFT + long-press `g` displays properly and that the subkeys produce the expected output.
  - [ ] If using a touch-based keyboard, temporarily edit the page to exclude `attachType: 'auto'` from the initialization function's parameter object and ensure that KMW no longer activates for any controls on the page.
  - [ ] If using a touch-based keyboard, add the following keyboard by name:  "sil_cameroon_qwerty"
    - [ ] Ensure the top two rows of the symbol layer work correctly.  (These have unusual 'layer' settings.)
    - [ ] Ensure that the tri-color key (on both 'default' and 'shift' layers) changes layer appropriately and that keys pressed automatically transition back to the default layer.  (The 'default' layer's variant is very unusual, as it matches a keyboard rule and changes layer, but doesn't generate direct output!)
    - [ ] Test that a subkey on the 'default' and on the 'shift' layers output the expected character.
  - Automated tests now provide a first layer of defense against all of the key sequence output checks.
  - It may be possible to additionally automate checks for keyboard requests, though this could destabilize the tests if issues among the test machine, the BrowserStack-based test server, and the Keyman server.

- [ ] Utilize the `web/testing/keyboard-errors/` page to ensure the following:
  - [ ] Select each 'debugging' keyboard and ensure the appropriate error is displayed.
  - [ ] Ensure that both the "wrong-filename" and "non-parsable" keyboards display immediate errors.
  - This latter point should be possible to automate without too much issue in the future.