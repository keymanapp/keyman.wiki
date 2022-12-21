The basic idea is to load the app or test page, and then test input with latest release version of Keyman apps and a variety of keyboards.

The app may need to be tested in multiple environments. Each environment can be defined as a group here. For example, if you wanted to test a web app, you may have the following groups:
* GROUP_WIN10_CHROME: Windows 10 / Chrome browser
* GROUP_WIN10_FIREFOX: Windows 10 / Firefox browser
* GROUP_MACOS_CHROME: macOS / Chrome browser
* GROUP_MACOS_FIREFOX: macOS / Firefox browser
* GROUP_MACOS_SAFARI: macOS / Safari browser
* GROUP_UBUNTU_CHROME: Ubuntu / Chrome browser 
* GROUP_UBUNTU_FIREFOX: Ubuntu / Firefox browser

Load "the app or 'test page' being tested" on the respective OS (and browser) to test the followings:
   * TEST_KHMER_ANGKOR: Khmer Angkor
      * Ensure the key combination <kbd>AltGr</kbd> <kbd>B</kbd> produces `ឞ`. Note that on macOS, the function key to use is right `option`.
      * Type the following (US) keys in sequence: <kbd>s</kbd> <kbd>u</kbd> <kbd>j</kbd> <kbd>r</kbd> <kbd>k</kbd>. You should see `ស្រុក`.
   * TEST_SIL_EURO_LATIN: SIL Euro Latin
      * Type <kbd>%</kbd> <kbd>a</kbd>. Ensure the output is `ǎ`
   * TEST_GALAXIE_HEBREW: Galaxie Hebrew or another good SIL RTL keyboard
      * Type <kbd>b</kbd> <kbd>\\</kbd> <kbd>=</kbd> <kbd>r</kbd> <kbd>@</kbd> <kbd>a</kbd> <kbd>v</kbd> <kbd>!</kbd> <kbd>y</kbd> <kbd>t</kbd> to output `בְּרֵאשִׁית`. FAILED if the output is different.
   * TEST_SIL_IPA: sil_ipa
      * Ensure the key sequence <kbd>n</kbd> <kbd>></kbd> produces `ŋ`.
   * TEST_INTERACTION_WITH_TEXT_FORMATTING:
      * when a Keyman keyboard is active and you are able to enable bold by using the keyboard shortcut (i.e. <kbd>Ctrl</kbd> + <kbd>b</kbd>).
      * PASSED if the bold is enabled on the first character and the rest of the text being typed, otherwise FAILED.
      * _Note that on macOS, the keyboard shortcut for Bold is `command`+`b`._
   * TEST_CJK_IMX: Korean KORDA Jamo (SIL)
      * Type <kbd>h</kbd> <kbd>a</kbd> <kbd>n</kbd> `<space>` <kbd>g</kbd> <kbd>e</kbd> <kbd>u</kbd> <kbd>l</kbd> `<space>`. Verify that the result is `한글`.
