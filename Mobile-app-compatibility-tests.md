The basic idea is to load the app (or test page), and then test input with latest release version of Keyman apps and a variety of keyboards.

See also: [Compatibility Testing A19S24](https://docs.google.com/document/d/1oWsE8V2or8mBqqJMju3em5D_x7l0V0N8Ry1Iq4x77IY/edit?tab=t.0)

## Gather Assets for Testing
Install the following keyboards and have the test page link ready to load on the respective browser.
* Keyman app - Latest version (please record the version in the test results)
* Khmer Angkor keyboard [package](https://keyman.com/go/package/download/khmer_angkor?version=1.3&tier=stable)
* EuroLatin (SIL) keyboard [pagekage](https://keyman.com/go/package/download/sil_euro_latin?version=2.0&tier=stable)
* Galaxie Hebrew (Positional) keyboard [package](https://keyman.com/keyboards/galaxie_greek_hebrew_positional)
* IPA (SIL) keyboard [package](https://keyman.com/go/package/download/sil_ipa?version=1.8.6&tier=stable)
* The editor being tested should have a test page with text area to type and test, i.e. Slatejs text editor test [page](https://www.slatejs.org/examples/richtext)
<img src="https://user-images.githubusercontent.com/28331388/208841241-7574473d-7559-4992-a737-fd616d997e6c.png" width="400">

## User Testing
The app may need to be tested in multiple environments. Each environment can be defined as a group here. For example, if you wanted to test a web app, you may have the following groups:
* GROUP_IOS_SAFARI: iOS / Safari browser
* GROUP_IOS_CHROME: iOS / Chrome browser
* GROUP_ANDROID_CHROME: Android / Chrome browser
* GROUP_ANDROID_FIREFOX: Android / Firefox

Load "the app or 'test page' being tested" on the respective OS (and browser) to test the followings:
   * TEST_KHMER_ANGKOR: Khmer Angkor
      * Ensure longpress on <kbd>ស</kbd> and choose <kbd>ឞ</kbd> to produce `ឞ`.
      * Type <kbd>ស</kbd> <kbd>ុ</kbd> <kbd>្រ</kbd> (longpress of <kbd>រ</kbd>) <kbd>ក</kbd> to produce `ស្រុក`.
   * TEST_SIL_EURO_LATIN: SIL Euro Latin
      * Longpress on <kbd>a</kbd> and choose <kbd>ǎ</kbd> to output `ǎ`
   * TEST_GALAXIE_HEBREW: Galaxie Hebrew mentioned above and here is [how to](https://docs.google.com/spreadsheets/d/e/2PACX-1vS6GnYMo3WB-m7Mj8_4IMzz54MCDNECh01bsuI5epx7LJo28VMSJY8aT9WRbGms6bb_k4DSbNrf7uHZ/pubhtml?gid=0&single=true) type each key.
      * Type <kbd>b</kbd> <kbd>\\</kbd> <kbd>=</kbd> <kbd>r</kbd> <kbd>@</kbd> <kbd>a</kbd> <kbd>v</kbd> <kbd>!</kbd> <kbd>y</kbd> <kbd>t</kbd> to output `בְּרֵאשִׁית`. FAILED if the output is different.
   * TEST_SIL_IPA: sil_ipa
      * Ensure the key sequence <kbd>n</kbd> <kbd>></kbd> (long press of <kbd>]</kbd> on `123` layer) produces `ŋ`.
   * TEST_INTERACTION_WITH_TEXT_FORMATTING: 
      * (n/a for the time being)
   * TEST_CJK_IMX: 
      * (n/a for the time being)