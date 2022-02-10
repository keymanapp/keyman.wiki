# Keyman for Android Acceptance Test Procedures #

1. These test procedures are to be run before moving from alpha to beta, or beta to stable, or before PRs are merged into stable branches.
2. Copy these checklists of tests into a new issue (for tier transitions) or a comment on the PR.
3. When annotating results, use `>` at the start of a new line under the checkbox to note the result. (For an example, see #3973).

## Visual Inspection of master branch
- [ ] Verify latest CI Android build of master is successful on https://status.keyman.com/
- [ ] Verify `/history.md` contains all the current changes

## Gather Assets for Testing ##
- [ ] Physical Android phone (record device's Android -- version 5.0 Lollipop or later)
- [ ] External Bluetooth or USB QWERTY keyboard
- [ ] External Bluetooth or USB AZERTY keyboard (European AZERTY layout with 102nd key)

## Setup Steps ##
- [ ] Uninstall previous version of Keyman on the device (don't forget to reset user settings for the app; in Android Pie: Settings>Storage>Other apps>Keyman>Clear Data)
- [ ] Install test build APK
- [ ] Accept all the Android permission requests for storage (applies to Android 6.0 Marshmallow onward)

----
UI for these tests assume default English locale

## Menu Functionality Tests ##
### Get Started ###
This tests the "Get Started" menu from a fresh installation
- [ ] When the app loads, verify the "Get Started" menu is visible
- [ ] From the "Get Started" menu, touch "Add a keyboard for your language"
- [ ] Verify "Install Keyboard or Dictionary" menu appears
- [ ] From the "Install Keyboard or Dictionary" menu, click the back arrow to return to "Get Started"
- [ ] From the "Get Started" menu, touch "Enable Keyman as system-wide keyboard"
- [ ] Verify Android system menus appear for controlling virtual keyboard
- [ ] Scroll down and enable Keyman as a system keyboard.
- [ ] On the "Attention" dialog, read and hit "OK" to dismiss the dialogs.
- [ ] Touch the back button to return to "Get Started"
- [ ] Verify "Enable Keyman as system-wide keyboard" now has a ticked checkbox.
- [ ] From the "Get Started" menu,  touch "Set Keyman as default keyboard"
- [ ] On the "Change keyboard" dialog, select Keyman
- [ ] Verify on the "Get Started" menu that "Set Keyman as default keyboard" now has a ticked checkbox.
- [ ] From the "Get Started" menu,  touch "More info"
- [ ] Verify the Info page appears with a version string at the bottom of the page
- [ ] Touch the back button (arrow) to return to "Get Started"
- [ ] From the "Get Started" menu, untick the last option 'Show "Get Started" on startup'
- [ ] Close the "Get Started" menu and exit the app.
- [ ] From the Android device, start Keyman for Android
- [ ] Verify the "Get Started" menu does not appear.

### Install Keyboard or Dictionary ###
This menu is accessed via **Get Started** menu or the Settings button-->"Install Keyboard or Dictionary"
- [ ] On the device, enable internet connectivity
- [ ] Touch "Install from keyman.com"
- [ ] Verify a new keyboard can be downloaded and selected
- [ ] On the device, disable internet connectivity
- [ ] From "Install Keyboard or Dictionary", touch "Install from keyman.com"
- [ ] Verify device displays a message "Cannot connect to Keyman server!"
- [ ] On the device, re-enable internet connectivity

### Keyman Settings ###
- [ ] From "Settings" --> "Installed Languages"
- [ ] Select "English" --> English Settings
- [ ] Select keyboard settings menu
- [ ] Verify Info appears with keyboard version, help link, and QR code
- [ ] If keyboard update is available, click on version and verify update
- [ ] If help link is available, click on link
- [ ] Verify keyboard help documentation appears
- [ ] Return to English Settings menu
- [ ] Select Dictionary --> English dictionary (MTNT)
- [ ] Verify the Dictionary info appears
- [ ] Return to English Settings menu
- [ ] Turn on/off 'Enable Predictions' and validate each
- [ ] Turn on/off 'Enable Corrections' and validate each. For example, when Corrections are enabled and context "tooo" should still suggest "too"
- [ ] Validate that when both predictions and corrections are off, banner is not visible
- [ ] Add/Remove dictionaries - validate
- [ ] If multiple dictionaries are available, test swapping between them

### Share ###
- [ ] Type and verify text can be shared to external app 

### Keyman Browser ###
- [ ] On default page, click on text field and set system keyboard to Keyman
- [ ] Verify can type with Keyman as system keyboard
- [ ] Close and reopen Keyman app

### Text Size ###
- [ ] Verify text can be rescaled from Text Size 16 to 72

### Clear Text ###
- [ ] Verify text can be cleared

### Info ###
- [ ] From the device, disable internet access
- [ ] From the Keyman app menu, select "Info"
- [ ] Verify Keyman for Android version appears at the bottom of the screen
- [ ] Verify Keyman for Android help documentation is displayed.
- [ ] From the device, enable internet access

### Install Updates ###
This menu option only appears when a language resource (keyboard or lexical-model) update is available
- [ ] Click on "Install Updates"
- [ ] Accept "Download" on the dialogue
- [ ] Verify resource is updated after background download complete

### Change Display Language
This tests changing the display language for the App and assumes starting with English locale
- [ ] From "Settings" --> "Display Language"
- [ ] Select "Khmer"
- [ ] From "Settings" --> Verify menu selections in Khmer
- [ ] From the overflow menu --> clear text
- [ ] Verify Keyman text field has Khmer prompt (for "Start typing here")
- [ ] From "Settings" --> "Change Display Language"
- [ ] If the string is translated, the first row should be "Default Locale" in Khmer
- [ ] Select "English"
- [ ] Verify the app reloads in English

### Adjust Keyboard Height
This menu option allows the user to adjust the OSK height for the current orientation (portrait or landscape). The customized height is saved as a preference
- [ ] Have the device in portrait orientation
- [ ] From "Settings" --> "Adjust keyboard height"
- [ ] On the menu, drag the OSK height to change the keyboard height
- [ ] Click back
- [ ] Verify the OSK is refreshed to the selected height
- [ ] From "Settings" --> "Adjust keyboard height"
- [ ] Click the "reset to defaults" button and then click back
- [ ] Verify the OSK reverts to the original height
- [ ] Rotate the device to landscape orientation
- [ ] From "Settings" --> "Adjust keyboard height"
- [ ] On the menu, drag the OSK height to change the keyboard height
- [ ] Click back
- [ ] Verify the OSK is refreshed to the selected height
- [ ] From "Settings" --> "Adjust keyboard height"
- [ ] Click the "reset to defaults" button and then click back
- [ ] Verify the OSK reverts to the original height
- [ ] Rotate the device back to portrait orientation

### Spacebar caption
This menu option allows the user to adjust the label displayed on the keyboard spacebar
- [ ] Select the default SIL EuroLatin keyboard
- [ ] From "Settings" --> Spacebar caption
- [ ] On the menu, select "Language"
- [ ] Click back until the OSK is displayed
- [ ] Verify the spacebar label is "English"
- [ ] From "Settings" --> Spacebar caption
- [ ] On the menu, select "Keyboard"
- [ ] Click back until the OSK is displayed
- [ ] Verify the spacebar label is "EuroLatin (SIL)"
- [ ] From "Settings" --> Spacebar caption
- [ ] On the menu, select "Blank"
- [ ] Click back until the OSK is displayed
- [ ] Verify the spacebar label is blank
- [ ] From "Settings" --> Spacebar caption
- [ ] On the menu, select "Language+Keyboard"
- [ ] Click back until the OSK is displayed
- [ ] Verify the spacebar label is "English - EuroLatin (SIL)"

----

## Keyboard Tests

### In-app Keyboards
These tests are run in the context of typing in the Keyman app

#### English(EuroLatin SIL)
- [ ] In portrait orientation, verify OSK is visible and fills the width the bottom of the screen
- [ ] Verify long-press `q` key works
- [ ] Verify long-press `p` key works
- [ ] Verify uppercase layer can be selected via `SHIFT`
- [ ] Verify number layer can be selected via `123`
- [ ] Verify long-press `1` key works
- [ ] Verify long-press `0` key works
- [ ] Verify backspace, space, and enter keys work
- [ ] Verify *Khmer* -> *Khmer Angkor* keyboard can be added via Settings menu
- [ ]  Repeat in landscape orientation

#### Non-Latin script Keyboard
- [ ] In the app, add/select a random non-Latin script keyboard
- [ ] Verify OSK is visible
- [ ] Test several keys and modifiers and verify Latin characters are not appearing.

### System Keyboards
These tests are run with Keyman selected as a system keyboard, and in the context of typing in an external app (like Google Keep)

#### English (EuroLatin SIL)
- [ ] In portrait orientation, verify OSK is visible and fills the width the bottom of the screen
- [ ] Verify long-press `q` key works
- [ ] Verify long-press `p` key works
- [ ] Verify uppercase layer can be selected via `SHIFT`
- [ ] Verify number layer can be selected via `123`
- [ ] Verify long-press `1` key works
- [ ] Verify long-press `0` key works
- [ ] Verify backspace, space, and enter keys work
- [ ] Verify can change to random non-Latin script keyboard via globe button
- [ ] Repeat in landscape orientation

#### Keyboard Picker menu to switch input method
This tests the Keyboard Picker menu which lists other system input methods at the bottom of the menu. These appear only in Keyman system keyboard
- [ ] With only 1 Keyman keyboard installed and selected as a system keyboard, long-press and release the the globe button
- [ ] Verify the bottom of the Keyboards picker menu lists other available input methods
- [ ] Click on one of the other input methods
- [ ] Verify the Keyman system keyboard switches to the selected input method
- [ ] On the device's Settings, select Keyman as the input method
- [ ] On the Keyman keyboard, short-press and release the globe button
- [ ] Verify the previous input method is selected

#### External (Bluetooth) keyboard
This test is run with an external keyboard (USB or bluetooth) connected to the device
- [ ] Start with English(EuroLatin SIL) as the selected keyboard
- [ ] On the device's Settings, show the input method (OSK)
- [ ] Verify can type with numbers, letters, and punctuation
- [ ] Verify `caps lock` has no effect when typing
- [ ] Verify long-press on a character repeats that character
- [ ] Verify `tab` toggles to next field
- [ ] Verify `enter` adds a newline
- [ ] Verify `backspace` removes a character
- [ ] Verify <kbd>ctrl</kbd>+<kbd>tab</kbd> brings up the keyboard picker menu
- [ ] Use <kbd>tab</kbd> or arrow keys to navigate the keyboard picker menu
- [ ] Select a non-Latin keyboard
- [ ] Resume typing and verify new script appears

#### External European AZERTY keyboard
This test is run with an external European AZERTY keyboard paired to the device. It should contain the 102nd key `<>` on the bottom row next to the left-shift.
- [ ] Start Keyman and install the French Basic keyboard
- [ ] From the physical keyboard, type on the top letter row (azerty)
- [ ] Verify `azerty` appears
- [ ] Type on the 102nd key
- [ ] Verify `<` appears
- [ ] Type shift-102nd key
- [ ] Verify `>` appears

----

## Ad-hoc Keyboard Distribution Tests

### KMP distribution
- [ ] Reset app settings (in Android Pie: Settings>Storage>Other apps>Keyman>Clear Storage)
- [ ] Verify kmp [distribution](https://help.keyman.com/developer/current-version/guides/distribute/) successfully installs<br/>
 Example: [Khmer Angkor](https://downloads.keyman.com/keyboards/khmer_angkor/1.0.2/khmer_angkor.kmp)
- [ ] Verify kmp successfully installs from Settings --> Install Keyboard or Dictionary --> Install from local file
----

## What's New Tests
- [ ] Refer to the new changes in `/HISTORY.md` and verify functionality