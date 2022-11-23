The basic idea is to load the example page for each Text Editor, and then test input with latest release version of Keyman apps and a variety of keyboards.

## SUITE_PROSEMIRROR

We need to test in a variety of Operating Systems and Browsers:
* GROUP_WIN10_CHROME: Windows 10 / Chrome browser
* GROUP_WIN10_FIREFOX: Windows 10 / Firefox browser
* GROUP_MACOS_CHROME: macOS / Chrome browser
* GROUP_MACOS_FIREFOX: macOS / Firefox browser
* GROUP_MACOS_SAFARI: macOS / Safari browser

Prosemirror have a test on their homepage: https://prosemirror.net/. Load it up on the respective OS and browser to test the followings:

   * TEST_KHMER_ANGKOR: Khmer Angkor
      * Ensure the key combination <kbd>Ctrl</kbd>+<kbd>Alt</kbd> <kbd>B</kbd> produces `ឞ`.
      * Type the following (US) keys in sequence: <kbd>s</kbd> <kbd>u</kbd> <kbd>j</kbd> <kbd>r</kbd> <kbd>k</kbd>. You should see `ស្រុក`.
   * TEST_SIL_EURO_LATIN: SIL Euro Latin
      * Type <kbd>%</kbd>+<kbd>a</kbd>. Ensure the output is `ǎ`
   * TEST_GALAXIE_HEBREW: Galaxie Hebrew or another good SIL RTL keyboard
      * TBD
   * TEST_SIL_IPA: sil_ipa
      * Ensure the key sequence <kbd>n</kbd>+<kbd>></kbd> produces `ŋ`.
   * TEST_INTERACTION_WITH_TEXT_FORMATTING: ?
      * TBD
   * TEST_CJK_IMX: Korean KORDA Jamo (SIL)
      * Type <kbd>h</kbd>+<kbd>a</kbd>+<kbd>n</kbd>+`<space>`+<kbd>g</kbd>+<kbd>e</kbd>+<kbd>u</kbd>+<kbd>l</kbd>+`<space>`. Verify that the result is `한글`.

## SUITE_LEXICAL

We need to test in a variety of Operating Systems and Browsers:
* GROUP_WIN10_CHROME: Windows 10 / Chrome browser
* GROUP_WIN10_FIREFOX: Windows 10 / Firefox browser
* GROUP_MACOS_CHROME: macOS / Chrome browser
* GROUP_MACOS_FIREFOX: macOS / Firefox browser
* GROUP_MACOS_SAFARI: macOS / Safari browser

Lexical have a playground: https://playground.lexical.dev/. Load it up on the respective OS and browser to test the followings:

   * TEST_KHMER_ANGKOR: Khmer Angkor
      * Ensure the key combination <kbd>Ctrl</kbd>+<kbd>Alt</kbd> <kbd>B</kbd> produces `ឞ`.
      * Type the following (US) keys in sequence: <kbd>s</kbd> <kbd>u</kbd> <kbd>j</kbd> <kbd>r</kbd> <kbd>k</kbd>. You should see `ស្រុក`.
   * TEST_SIL_EURO_LATIN: SIL Euro Latin
      * Type <kbd>%</kbd>+<kbd>a</kbd>. Ensure the output is `ǎ`
   * TEST_GALAXIE_HEBREW: Galaxie Hebrew or another good SIL RTL keyboard
      * TBD
   * TEST_SIL_IPA: sil_ipa
      * Ensure the key sequence <kbd>n</kbd>+<kbd>></kbd> produces `ŋ`.
   * TEST_INTERACTION_WITH_TEXT_FORMATTING: ?
      * TBD
   * TEST_CJK_IMX: Korean KORDA Jamo (SIL)
      * Type <kbd>h</kbd>+<kbd>a</kbd>+<kbd>n</kbd>+`<space>`+<kbd>g</kbd>+<kbd>e</kbd>+<kbd>u</kbd>+<kbd>l</kbd>+`<space>`. Verify that the result is `한글`.

## SUITE_SLATEJS

We need to test in a variety of Operating Systems and Browsers:
* GROUP_WIN10_CHROME: Windows 10 / Chrome browser
* GROUP_WIN10_FIREFOX: Windows 10 / Firefox browser
* GROUP_MACOS_CHROME: macOS / Chrome browser
* GROUP_MACOS_FIREFOX: macOS / Firefox browser
* GROUP_MACOS_SAFARI: macOS / Safari browser

Slatejs have an example page: https://www.slatejs.org/examples/richtext. Load it up on the respective OS and browser to test the followings:

   * TEST_KHMER_ANGKOR: Khmer Angkor
      * Ensure the key combination <kbd>Ctrl</kbd>+<kbd>Alt</kbd> <kbd>B</kbd> produces `ឞ`.
      * Type the following (US) keys in sequence: <kbd>s</kbd> <kbd>u</kbd> <kbd>j</kbd> <kbd>r</kbd> <kbd>k</kbd>. You should see `ស្រុក`.
   * TEST_SIL_EURO_LATIN: SIL Euro Latin
      * Type <kbd>%</kbd>+<kbd>a</kbd>. Ensure the output is `ǎ`
   * TEST_GALAXIE_HEBREW: Galaxie Hebrew or another good SIL RTL keyboard
      * TBD
   * TEST_SIL_IPA: sil_ipa
      * Ensure the key sequence <kbd>n</kbd>+<kbd>></kbd> produces `ŋ`.
   * TEST_INTERACTION_WITH_TEXT_FORMATTING: ?
      * TBD
   * TEST_CJK_IMX: Korean KORDA Jamo (SIL)
      * Type <kbd>h</kbd>+<kbd>a</kbd>+<kbd>n</kbd>+`<space>`+<kbd>g</kbd>+<kbd>e</kbd>+<kbd>u</kbd>+<kbd>l</kbd>+`<space>`. Verify that the result is `한글`.