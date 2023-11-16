## Warning

**These acceptance tests are now deprecated as the source for formal testing. Formal testing is done against regression tests stored in a test suite managed by the test team. Developers can update acceptance tests here on the wiki, however, if the developer recommends a test needs to be added to the formal tests contact the test team.**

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

From the testing index page, use the first link ("View Keymanweb use samples") and then select "[Example 1](https://build.palaso.org/repository/download/Keymanweb_TestPullRequests/TBD:id/src/samples/simplest/)" for the following tests.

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

These tests are all run with the **web_context_tests** keyboard on the [Test unminified Keymanweb test page](https://build.palaso.org/repository/download/Keymanweb_TestPullRequests/TBD:id/src/test/manual/web/unminified.html). They should be run on both INPUT and TEXTAREA elements. **Press Ctrl+F5 to reload the page between tests**.

* **TEST_SELECTION:** Type <kbd>a</kbd><kbd>b</kbd><kbd>c</kbd><kbd>x</kbd>. Select `bc` and type <kbd>q</kbd>. The output after the final key should be `aqx`. (This is testing selection replacement with no matching keyboard rule.)

* **TEST_SELECTION_2:** Type <kbd>a</kbd><kbd>b</kbd><kbd>c</kbd><kbd>x</kbd>. Select `bc` and type <kbd>p</kbd>. The output after the final key should be `aqx`. (This is testing selection replacement with a matching keyboard rule.)

* **TEST_CONTEXT_BASE:** Type <kbd>a</kbd><kbd>b</kbd><kbd>c</kbd><kbd>d</kbd>. The output after the final key should be `!`.

* **TEST_CONTEXT_SELECTION:** Type <kbd>a</kbd><kbd>b</kbd><kbd>c</kbd><kbd>x</kbd>. Select the `x` character, and type <kbd>d</kbd>. The output after the final key should be `abcd`.

* **TEST_CONTEXT_SELECTION_2:** Type <kbd>a</kbd><kbd>b</kbd><kbd>c</kbd><kbd>x</kbd>. Select the `x` character, and delete it with <kbd>Backspace</kbd>. Type <kbd>d</kbd>. The output after the final key should be `!`.

* **TEST_CONTEXT_SELECTION_3:** Type <kbd>a</kbd><kbd>b</kbd><kbd>c</kbd><kbd>x</kbd>. Select the `x` character, and type <kbd>y</kbd>. Press <kbd>Backspace</kbd>, and type <kbd>d</kbd>. The output after the final key should be `!`.

* **TEST_CONTEXT_SELECTION_4:** Type <kbd>x</kbd><kbd>a</kbd><kbd>b</kbd><kbd>c</kbd><kbd>x</kbd>. Select the `abc` characters, and type <kbd>d</kbd>. The output after the final key should be `xdx`.

* **TEST_SELECTION_SHIFT:** Type <kbd>a</kbd><kbd>b</kbd><kbd>c</kbd><kbd>x</kbd>.  Select `bc` and then press the left <kbd>Shift</kbd> key on the OSK.  The output after pressing shift should be `abcx`, with `bc` still selected.

* **TEST_TYPING_AUTOSCROLL:** Type a very long string of text into the "input field" element using the "English - English" keyboard until the text reaches its right-hand side.  
    - Type three additional letters.  
    - Verify that the text is automatically scrolled so that the last three characters and the caret (the thin, blinking `|` mark for text position) are visible.

### Element Attachment Tests

* **TEST_ATTACHMENT_API:** Utilize the [Attachment/Enablement API functionality](https://build.palaso.org/repository/download/Keymanweb_TestPullRequests/TBD:id/src/test/manual/web/attachment-api/index.html?mode=auto) samples page to test the following:
  - `'auto'` attachment mode properly and automatically attaches to each dynamically-added control.
  - `'manual'` attachment mode results in a page with no KMW-activated controls.
  - Each 'attached' control functions as expected for the keyboard(s) selected.
  - KeymanWeb properly attaches to and detaches from each relevant type of control with the page's API-interface controls.
  - Confirm that the independent-keyboard management API functions correctly.

### Site-based tests of attachment API

All behavior exhibited here should feel "normal".  These tests are solely to ensure that nothing got accidentally broken.

For each of these, make use of the [Attachment/Enablement API functionality](https://build.palaso.org/repository/download/Keymanweb_TestPullRequests/TBD:id/src/test/manual/web/attachment-api/index.html?mode=auto) test page.

- **TEST_NORMAL_USE**:  Ensure that the keyboard displays and works correctly when first loaded up.

    1.  Click the "Create Inputs" button one time.
    2. Click / touch the new page element.  The OSK should display.
    3. Use the OSK to type one or two keys.  The keys should produce their expected output.
    4. Click / touch a blank area of the page.  The OSK should automatically hide.

- **TEST_ELEMENT_HOPPING**:

    1.  Click the "Create Inputs" button one time and the "Create Textarea" button one time.
    2. Click / touch the first of the new page elements.  The OSK should display.
    3. Click / touch the other page element.  The OSK should remain visible.
    4. Click / tough the first element again.  The OSK should remain visible.
    5. Click / touch a blank area of the page.  The OSK should automatically hide.

- **TEST_SPECIFIC_KEYBOARDS**:

    1.  Click the "Create Inputs" button three times.
    2. Click / touch `Dynamic area #0.`
    3. Click the element's "Set to Dzongkha" button.
    4. Change the keyboard to French.
    5. Click `Dynamic area #1`'s "Set to Dzongkha button.
    6. Click `Dynamic area #1`.  The Dzongkha keyboard should be displayed.
    7. Click `Dynamic area #2`.
    8. Change the keyboard to Lao.
    9. Click `Dynamic area #0.`  The French keyboard should be displayed.
    10. Click `Dynamic area #2.`  The Lao keyboard should be displayed.
    11. Click `Dynamic area #1.`  The Dzongkha keyboard should be displayed.
    12. Click `Dynamic area #0`'s "Clear Keyboard" button.
    13. Click `Dynamic area #0.`  The Lao keyboard should be displayed.
  
### Tests CJK keyboard functionality

Use the standard [Test unminified Keymanweb test page](https://build.palaso.org/repository/download/Keymanweb_TestPullRequests/TBD:id/src/test/manual/web/unminified.html).

- **TEST_JAPANESE_TYPING**:  Verify that a CJK keyboard still works.

  1. Under "Add a keyboard by keyboard name", type `japanese`, then click Add.
  2. Select the Japanese keyboard.  The OSK should change shape notably:
  
    <img width="347" alt="image" src="https://user-images.githubusercontent.com/25213402/131969825-d6705f1a-abef-4059-842f-e387e57ae67b.png">
    
  3. Type `a`.  A "picker" displaying a few options should display:

    <img width="460" alt="image" src="https://user-images.githubusercontent.com/25213402/131969902-1be50127-d09d-40be-9fce-b3b6b8840cf0.png">
    
  4. Type `2`.  The second option should replace the context.

- **TEST_JAPANESE_FOCUS**:  Verify that a CJK keyboard is shown and hidden properly without interfering with a page's UX.

  1. Select the page's textarea element.  The OSK's title bar should appear (as with step 2 for the `_TYPING` test).
  2. Click a blank area on the page.  The OSK should automatically hide and the caret should disappear from the textarea.
    -  Just in case, "caret":  the blinking vertical line segment that lets you know where new characters will appear in the context.
  3. Select the page's input field (the second editable control).  The OSK should reappear under the newly-selected control.
  4. Select the page's textarea element again.  The OSK should remain visible, and the caret should move from the input control to the textarea control.

## SUITE_TOUCH: Touch platform tests

Ensure that all tests in the selections below are run on a representative set of the following browsers and setups:

* GROUP_ANDROID_CHROME_TOUCH
* GROUP_ANDROID_CHROME_HARDWARE
* GROUP_IPHONE_SAFARI_TOUCH
* GROUP_IPHONE_SAFARI_HARDWARE
* GROUP_IPAD_SAFARI_TOUCH
* GROUP_IPAD_SAFARI_HARDWARE

### Baseline Tests 

From the testing index page, use the first link ("View Keymanweb use samples") and then select "[Example 1](https://build.palaso.org/repository/download/Keymanweb_TestPullRequests/TBD:id/src/samples/simplest/)" for the following tests.

* **TEST_BASELINE_ADD_SIL_IPA:** Using the "Add a keyboard by keyboard name" section, add `sil_ipa`.
  - For physical devices, ensure the key sequence <kbd>n</kbd><kbd>></kbd> produces `ŋ`.
  - For touch devices, <kbd>ŋ</kbd> should be a subkey of <kbd>n</kbd> - ensure it works.

* **TEST_BASELINE_ADD_KM:** Using the "Add a keyboard by BCP-47 language code" section, add `km`. A Khmer keyboard should be added (perhaps khmer_basic, but not necessarily).

* **TEST_BASELINE_ADD_KHMER_ANGKOR:** Using the "Add a keyboard by keyboard name" section, add `khmer_angkor`.
  - If using a physical keyboard, ensure the key combination <kbd>Ctrl</kbd>+<kbd>Alt</kbd><kbd>B</kbd> produces `ឞ`. Delete the character again.
  - If the keyboard has four rows (phone form-factor):  Type in the following sequence on touch:  <kbd>ស</kbd> <kbd> ុ</kbd> <kbd> ្រ</kbd> (subkey of <kbd>រ</kbd>) <kbd>ក</kbd>.  You should see `ស្រុក`.
  - If the keyboard has five rows (tablet form-factor): <kbd>s</kbd> <kbd>u</kbd> <kbd>j</kbd> <kbd>r</kbd> <kbd>k</kbd>. You should see `ស្រុក`.
      - If the number of rows shown does not match the type of device you're using, fail the test for this.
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

* **TEST_BASELINE_AUTOSCROLL:** Type a very long string of text into the "input field" element using the "English - English" keyboard until the text reaches its right-hand side.  
    - Type three additional letters.  
    - Verify that the text is automatically scrolled so that the last three characters and the caret (the thin, blinking `|` mark for text position) are visible.
    - Verify that the keyboard does not disappear at any point while typing and that it is still visible.

* **TEST_ROTATION:** Put the test device into 'portrait' orientation - with the longer dimension held vertically.
    * Type <key>a</key> into the input field.
    * Rotate your device to a landscape (horizontal) orientation.
    * Verify that the OSK repositions itself at the bottom of the screen and occupies the full width of the device.
    * Rotate the device back to a portrait (vertical) orientation.
    * Again, verify that the OSK repositions itself at the bottom of the screen and occupies the full width of the device.
        - After rotation, it is possible that the previously-typed 'a' will not be visible.  
        - If so, please create a separate issue for this, but do not fail the test.  (It appears to be a 16.0 issue, too.)

### Element Attachment Tests

* **TEST_ATTACHMENT_API:** Utilize the [Attachment/Enablement API functionality](https://build.palaso.org/repository/download/Keymanweb_TestPullRequests/TBD:id/src/test/manual/web/attachment-api/index.html?mode=auto) test page to test the following:
  - `'auto'` attachment mode properly and automatically attaches to each dynamically-added control.
  - `'manual'` attachment mode results in a page with no KMW-activated controls.
  - Each 'attached' control functions as expected for the keyboard(s) selected.
  - KeymanWeb properly attaches to and detaches from each relevant type of control with the page's API-interface controls.
  - Confirm that the independent-keyboard management API functions correctly.

### Site-based tests of attachment API
All behavior exhibited here should feel "normal".  These tests are solely to ensure that nothing got accidentally broken.

For each of these, make use of the [Attachment/Enablement API functionality](https://build.palaso.org/repository/download/Keymanweb_TestPullRequests/TBD:id/src/test/manual/web/attachment-api/index.html?mode=auto) test page.

- **TEST_NORMAL_USE**:  Ensure that the keyboard displays and works correctly when first loaded up.

  1.  Click the "Create Inputs" button one time.
  2. Click / touch the new page element.  The OSK should display.
  3. Use the OSK to type one or two keys.  The keys should produce their expected output.
  4. Click / touch a blank area of the page.  The OSK should automatically hide.

- **TEST_ELEMENT_HOPPING**:

  1.  Click the "Create Inputs" button one time and the "Create Textarea" button one time.
  2. Click / touch the first of the new page elements.  The OSK should display.
  3. Click / touch the other page element.  The OSK should remain visible.
  4. Click / tough the first element again.  The OSK should remain visible.
  5. Click / touch a blank area of the page.  The OSK should automatically hide.

- **TEST_SPECIFIC_KEYBOARDS**:

  1.  Click the "Create Inputs" button three times.
  2. Click / touch `Dynamic area #0.`
  3. Click the element's "Set to Dzongkha" button.
  4. Change the keyboard to French.
  5. Click `Dynamic area #1`'s "Set to Dzongkha button.
  6. Click `Dynamic area #1`.  The Dzongkha keyboard should be displayed.
  7. Click `Dynamic area #2`.
  8. Change the keyboard to Lao.
  9. Click `Dynamic area #0.`  The French keyboard should be displayed.
  10. Click `Dynamic area #2.`  The Lao keyboard should be displayed.
  11. Click `Dynamic area #1.`  The Dzongkha keyboard should be displayed.
  12. Click `Dynamic area #0`'s "Clear Keyboard" button.
  13. Click `Dynamic area #0.`  The Lao keyboard should be displayed.