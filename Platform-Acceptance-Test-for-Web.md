# Keyman for Web Acceptance Test Procedures #

1. These test procedures are to be run before moving from alpha to beta, or beta to stable, or before PRs are merged into stable branches.
2. Copy these lists of tests into a new issue (for tier transitions) or a comment on the PR.
3. Use User Testing format for documenting tests.

Remember that KeymanWeb is embedded into the iOS and Android apps, thus we need to ensure that those work properly with a KeymanWeb release as well.  See the Android and iOS instructions for details.

# User Testing

## SUITE_INSPECT: Visual Inspection of master branch

- **TEST_CI_WEB_MASTER:** ![Build Status](https://build.palaso.org/app/rest/builds/buildType:(id:Keymanweb_Build)/statusIcon) Verify latest CI build of [the KeymanWeb master](https://build.palaso.org/viewType.html?buildTypeId=Keymanweb_Build) is successful
- **TEST_CI_ANDROID_MASTER:** ![Build Status](https://build.palaso.org/app/rest/builds/buildType:(id:KeymanAndroid_Build)/statusIcon) Verify latest CI build of [the Android master](https://build.palaso.org/viewType.html?buildTypeId=KeymanAndroid_Build) is successful
- **TEST_CI_IOS_MASTER:** ![Build Status](https://build.palaso.org/app/rest/builds/buildType:(id:Keyman_iOS_Master)/statusIcon) Verify latest CI build of [the iOS master](https://build.palaso.org/viewType.html?buildTypeId=Keyman_iOS_Master) is successful
- **TEST_VERIFY_HISTORY:** Verify `web/history.md` contains information on all the current changes.

## SUITE_DESKTOP: Desktop Platforms

Ensure that all tests in the selections below are run on a representative set of the following browsers and setups:

* GROUP_WINDOWS_FIREFOX
* GROUP_WINDOWS_CHROME
* GROUP_MACOS_SAFARI
* GROUP_MACOS_CHROME
* GROUP_MACOS_FIREFOX
* GROUP_LINUX_FIREFOX

### Baseline Tests 

Use the `web/samples/minified.html` sample page for the following tests.

* **TEST_BASELINE_ADD_SIL_IPA:** Using the "Add a keyboard by keyboard name" section, add `sil_ipa`.
  - Ensure the key sequence <kbd>n</kbd><kbd>></kbd> produces `ŋ`.

* **TEST_BASELINE_ADD_KM:** Using the "Add a keyboard by BCP-47 language code" section, add `km`. A Khmer keyboard should be added (perhaps khmer_basic, but not necessarily).

* **TEST_BASELINE_ADD_KHMER_ANGKOR:** Using the "Add a keyboard by keyboard name" section, add `khmer_angkor`.
  - Ensure the key combination <kbd>Ctrl</kbd>+<kbd>Alt</kbd><kbd>B</kbd> produces `ឞ`. Delete the character again.
  - Type the following (US) keys in sequence: <kbd>s</kbd> <kbd>u</kbd> <kbd>j</kbd> <kbd>r</kbd> <kbd>k</kbd>. You should see `ស្រុក`.
  - Continuing from the last test, hit <kbd>Backspace</kbd>, checking each time to ensure the output is as expected.  As this is a reorder (keyboard) rule test, you should see:
    - `ស្រុ`
    - `ស្រ`
    - `ស្`
    - `ស`
    - empty text area.

* **TEST_BASELINE_ADD_SPANISH:** Using the "Add a keyboard by language name(s) section", add `spanish`. Verify that a Spanish keyboard is added to the list.

* **TEST_BASELINE_SWEDISH:** Swap to the Swedish keyboard.
  - Ensure the key sequence <kbd>'</kbd> <kbd>e</kbd> produces `é` and that <kbd>o</kbd> <kbd>\\</kbd> <kbd>e</kbd> produces `œ`.

### Text Selection Tests

These tests are all run with the **web_context_tests** keyboard, in the Unminified Test Page. They should be run on both INPUT and TEXTAREA elements. Press Ctrl+F5 to reload the page between tests.

* **TEST_SELECTION:** Type <kbd>a</kbd><kbd>b</kbd><kbd>c</kbd><kbd>x</kbd>. Select `bc` and type <kbd>q</kbd>. The output after the final key should be `aqx`. (This is testing selection replacement with no matching keyboard rule.)

* **TEST_SELECTION_2:** Type <kbd>a</kbd><kbd>b</kbd><kbd>c</kbd><kbd>x</kbd>. Select `bc` and type <kbd>p</kbd>. The output after the final key should be `aqx`. (This is testing selection replacement with a matching keyboard rule.)

* **TEST_CONTEXT_BASE:** Type <kbd>a</kbd><kbd>b</kbd><kbd>c</kbd><kbd>d</kbd>. The output after the final key should be `!`.

* **TEST_CONTEXT_SELECTION:** Type <kbd>a</kbd><kbd>b</kbd><kbd>c</kbd><kbd>x</kbd>. Select the `x` character, and type <kbd>d</kbd>. The output after the final key should be `abcd`.

* **TEST_CONTEXT_SELECTION_2:** Type <kbd>a</kbd><kbd>b</kbd><kbd>c</kbd><kbd>x</kbd>. Select the `x` character, and delete it with <kbd>Backspace</kbd>. Type <kbd>d</kbd>. The output after the final key should be `!`.

* **TEST_CONTEXT_SELECTION_3:** Type <kbd>a</kbd><kbd>b</kbd><kbd>c</kbd><kbd>x</kbd>. Select the `x` character, and type <kbd>y</kbd>. Press <kbd>Backspace</kbd>, and type <kbd>d</kbd>. The output after the final key should be `!`.

* **TEST_CONTEXT_SELECTION_4:** Type <kbd>x</kbd><kbd>a</kbd><kbd>b</kbd><kbd>c</kbd><kbd>x</kbd>. Select the `abc` characters, and type <kbd>d</kbd>. The output after the final key should be `xdx`.

### Element Attachment Tests

* **disabled_TEST_ATTACHMENT_API:** Utilize the `web/testing/attachment-api` samples page to ensure the following:
  - `'auto'` attachment mode properly and automatically attaches to each dynamically-added control.
  - `'manual'` attachment mode results in a page with no KMW-activated controls.
  - Each 'attached' control functions as expected for the keyboard(s) selected.
  - KeymanWeb properly attaches to and detaches from each relevant type of control with the page's API-interface controls.
  - Confirm that the independent-keyboard management API functions correctly.

## SUITE_TOUCH: Touch platform tests

Ensure that all tests in the selections below are run on a representative set of the following browsers and setups:

* GROUP_ANDROID_CHROME_TOUCH
* GROUP_ANDROID_CHROME_HARDWARE
* GROUP_IPHONE_SAFARI_TOUCH
* GROUP_IPHONE_SAFARI_HARDWARE
* GROUP_IPAD_SAFARI_TOUCH
* GROUP_IPAD_SAFARI_HARDWARE

### Baseline Tests 

Use the `web/samples/minified.html` sample page for the following tests.

* **TEST_BASELINE_ADD_SIL_IPA:** Using the "Add a keyboard by keyboard name" section, add `sil_ipa`.
  - For physical devices, ensure the key sequence <kbd>n</kbd><kbd>></kbd> produces `ŋ`.
  - For touch devices, <kbd>ŋ</kbd> should be a subkey of <kbd>n</kbd> - ensure it works.

* **TEST_BASELINE_ADD_KM:** Using the "Add a keyboard by BCP-47 language code" section, add `km`. A Khmer keyboard should be added (perhaps khmer_basic, but not necessarily).

* **TEST_BASELINE_ADD_KHMER_ANGKOR:** Using the "Add a keyboard by keyboard name" section, add `khmer_angkor`.
  - If using a physical keyboard, ensure the key combination <kbd>Ctrl</kbd>+<kbd>Alt</kbd><kbd>B</kbd> produces `ឞ`. Delete the character again.
  - Type in the following sequence on touch:  <kbd>ស</kbd> <kbd> ុ</kbd> <kbd> ្រ</kbd> (subkey of <kbd>រ</kbd>) <kbd>ក</kbd>.  You should see `ស្រុក`.
  - For physical devices, typing the following (US) keys in sequence: <kbd>s</kbd> <kbd>u</kbd> <kbd>j</kbd> <kbd>r</kbd> <kbd>k</kbd>. You should see `ស្រុក`.
  - Continuing from the last test, hit <kbd>Backspace</kbd>, checking each time to ensure the output is as expected.  As this is a reorder (keyboard) rule test, you should see:
    - `ស្រុ`
    - `ស្រ`
    - `ស`
    - empty text area.

* **TEST_BASELINE_ADD_SPANISH:** Using the "Add a keyboard by language name(s) section", add `spanish`. Verify that a Spanish keyboard is added to the list.

* **TEST_BASELINE_SWEDISH:** Swap to the Swedish keyboard.
  - If using a physical keyboard, ensure the key sequence <kbd>'</kbd> <kbd>e</kbd> produces `é` and that <kbd>o</kbd> <kbd>\\</kbd> <kbd>e</kbd> produces `œ`.
  - If using a touch-based keyboard, use long-press <kbd>.</kbd> to output <kbd>'</kbd> and then press <kbd>e</kbd>.  The two characters should not combine.
  - If using a touch-based keyboard, ensure that long-press <kbd>p</kbd> and long-press <kbd>G</kbd> displays properly and that the subkeys produce the expected output.

* **TEST_BASELINE_CAMEROON:** If using a touch-based keyboard, add the following keyboard by name:  "sil_cameroon_qwerty"
  - Ensure the top two rows of the symbol layer work correctly.  (These have unusual 'layer' settings.)
  - Ensure that the tri-color key (on both 'default' and 'shift' layers) changes layer appropriately and that keys pressed automatically transition back to the default layer.  (The 'default' layer's variant is very unusual, as it matches a keyboard rule and changes layer, but doesn't generate direct output!)
  - Test that a subkey on the 'default' and on the 'shift' layers output the expected character.

### Element Attachment Tests

* **disabled_TEST_ATTACHMENT_API:** Utilize the `web/testing/attachment-api` samples page to ensure the following:
  - `'auto'` attachment mode properly and automatically attaches to each dynamically-added control.
  - `'manual'` attachment mode results in a page with no KMW-activated controls.
  - Each 'attached' control functions as expected for the keyboard(s) selected.
  - KeymanWeb properly attaches to and detaches from each relevant type of control with the page's API-interface controls.
  - Confirm that the independent-keyboard management API functions correctly.
