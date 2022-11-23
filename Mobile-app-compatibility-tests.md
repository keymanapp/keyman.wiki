The basic idea is to load the example page for each Text Editor, and then test input with latest release version of Keyman apps and a variety of keyboards.

## SUITE_PROSEMIRROR

We need to test in a variety of Operating Systems and Browsers:
* GROUP_IOS_SAFARI: iOS / Safari browser
* GROUP_IOS_CHROME: iOS / Chrome browser
* GROUP_ANDROID_CHROME: Android / Chrome browser
* GROUP_ANDROID_FIREFOX: Android / Firefox

Prosemirror have a test on their homepage: https://prosemirror.net/. Load it up on the respective OS and browser to test the followings:

   * TEST_KHMER_ANGKOR: Khmer Angkor
      * Ensure longpress on <kbd>ស</kbd> and choose <kbd>ឞ</kbd> to produces `ឞ`.
      * Type <kbd>ស</kbd>+<kbd>ុ</kbd>+<kbd>្រ</kbd> (longpress of <kbd>រ</kbd>)+<kbd>ក</kbd> to produce `ស្រុក`.
   * TEST_SIL_EURO_LATIN: SIL Euro Latin
      * Longpress on <kbd>a</kbd> and choose <kbd>ǎ</kbd> to output `ǎ`
   * TEST_GALAXIE_HEBREW: Galaxie Hebrew or another good SIL RTL keyboard
      * TBD
   * TEST_SIL_IPA: sil_ipa
      * Ensure the key sequence <kbd>n</kbd>+<kbd>></kbd> (long press of <kbd>]</kbd> on `123` layer) produces `ŋ`.
   * TEST_INTERACTION_WITH_TEXT_FORMATTING: ?
      * TBD
   * TEST_CJK_IMX: 
      * TBD

## SUITE_LEXICAL

We need to test in a variety of Operating Systems and Browsers:
* GROUP_IOS_SAFARI: iOS / Safari browser
* GROUP_IOS_CHROME: iOS / Chrome browser
* GROUP_ANDROID_CHROME: Android / Chrome browser
* GROUP_ANDROID_FIREFOX: Android / Firefox


Lexical have a playground: https://playground.lexical.dev/. Load it up on the respective OS and browser to test the followings:

   * TEST_KHMER_ANGKOR: Khmer Angkor
      * Ensure longpress on <kbd>ស</kbd> and choose <kbd>ឞ</kbd> to produces `ឞ`.
      * Type <kbd>ស</kbd>+<kbd>ុ</kbd>+<kbd>្រ</kbd> (longpress of <kbd>រ</kbd>)+<kbd>ក</kbd> to produce `ស្រុក`.
   * TEST_SIL_EURO_LATIN: SIL Euro Latin
      * Longpress on <kbd>a</kbd> and choose <kbd>ǎ</kbd> to output `ǎ`
   * TEST_GALAXIE_HEBREW: Galaxie Hebrew or another good SIL RTL keyboard
      * TBD
   * TEST_SIL_IPA: sil_ipa
      * Ensure the key sequence <kbd>n</kbd>+<kbd>></kbd> (long press of <kbd>]</kbd> on `123` layer) produces `ŋ`.
   * TEST_INTERACTION_WITH_TEXT_FORMATTING: ?
      * TBD
   * TEST_CJK_IMX: 
      * TBD

## SUITE_SLATEJS

We need to test in a variety of Operating Systems and Browsers:
* GROUP_IOS_SAFARI: iOS / Safari browser
* GROUP_IOS_CHROME: iOS / Chrome browser
* GROUP_ANDROID_CHROME: Android / Chrome browser
* GROUP_ANDROID_FIREFOX: Android / Firefox


Slatejs have an example page: https://www.slatejs.org/examples/richtext. Load it up on the respective OS and browser to test the followings:

   * TEST_KHMER_ANGKOR: Khmer Angkor
      * Ensure longpress on <kbd>ស</kbd> and choose <kbd>ឞ</kbd> to produces `ឞ`.
      * Type <kbd>ស</kbd>+<kbd>ុ</kbd>+<kbd>្រ</kbd> (longpress of <kbd>រ</kbd>)+<kbd>ក</kbd> to produce `ស្រុក`.
   * TEST_SIL_EURO_LATIN: SIL Euro Latin
      * Longpress on <kbd>a</kbd> and choose <kbd>ǎ</kbd> to output `ǎ`
   * TEST_GALAXIE_HEBREW: Galaxie Hebrew or another good SIL RTL keyboard
      * TBD
   * TEST_SIL_IPA: sil_ipa
      * Ensure the key sequence <kbd>n</kbd>+<kbd>></kbd> (long press of <kbd>]</kbd> on `123` layer) produces `ŋ`.
   * TEST_INTERACTION_WITH_TEXT_FORMATTING: ?
      * TBD
   * TEST_CJK_IMX: 
      * TBD