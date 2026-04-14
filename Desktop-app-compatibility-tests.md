The basic idea is to load the app or test page, and then test input with latest release version of Keyman apps and a variety of keyboards.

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
