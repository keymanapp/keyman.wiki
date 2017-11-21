# Keyman for macOS Acceptance Test Procedures #

These test procedures are to be run before any beta or stable build is published. Copy these checklists of tests before PRs are merged into the beta and stable branches.

## Visual Inspection of master branch
- [ ] ![Build Status](https://build.palaso.org/app/rest/builds/buildType:(id:Keyman_iOS_Master)/statusIcon) Verify latest CI build of [master](https://build.palaso.org/viewType.html?buildTypeId=KeymanMac_Master) is successful
- [ ] Verify `mac/history.md` contains all the current changes

## Setup Steps ##
- [ ] Ensure the device is running the latest version of macOS.
- [ ] Uninstall previous version of Keyman on the device
- [ ] Install latest master build (or whatever version is to be tested) of Keyman on the device

## Basic smoke test ##
- [ ] On device, turn Wifi off and/or disconnect Ethernet cable
- [ ] Activate Keyman and select Keyman Configuration from the input methods menu. Click **Download keyboard**
- [ ] Verify error message "Could not reach Keyman server!" is displayed (This is currently not happening. Bug reported as: https://github.com/keymanapp/keyman/issues/302)
- [ ] Close Keyman configuration windows.
- [ ] On device, re-enable Internet connectivity
- [ ] Activate Keyman and select Keyman Configuration from the input methods menu. Click **Download keyboard**.
- [ ] Verify that page displays correctly (should have a **Search by Language** box and a message: **Select a language from the lists above**.
- [ ] Search for Amharic. Should see several keyboards, including some by The Ge'ez Frontier Foundation and some by SIL.

## Application Compatibility Tests ##
### Amharic ###
Select the Amharic keyboard. For each of the following applications/contexts, test that 1) typing **ta** produces **ታ**; 2) typing **t**, left-arrow, **a** produces **አት**; 3) typing **tt**, left-arrow, **a** produces **ታት**; 4) typing **tt**, then mouse-clicking between the two **ታ** characters, and then typing **a** produces **ታት**. 5) typing **at**, then mouse-clicking between the **አ** and **ት** characters, and then typing **a** produces **ዓት**. In each of the last four cases, the insertion point should end up before the final **ት** character. 6) common keyboard shortcuts for the app work as expected. For example: ⌘-F (typically opens a Find dialog or control); ⌘-O (File Open); ⌘-X (Cut); ⌘-C (Copy); ⌘-V (Paste); ⌘-A (Select All). (Note that in Google Docs, these commands correspond to both a Google-Docs command and a browser command. The "normal" behavior in all three browsers is to activate the Google Docs command, not the browser command, with the exception that ⌘-O in Safari opens Safari's standard macOS Open file dialog.) 7) with a few characters displayed, ⌘-A followed by  typing **t** replaces selected characters with **ት**. 8) typing **at**, then ⌘-A, followed by **a** produces **አ**.
- [ ] Chrome browser URL bar
- [ ] Chrome browser Facebook search control
- [ ] Chrome browser Google Docs document (currently known compatibility issue for steps 3 & 5; any selection change made using the mouse will not be detected, so subsequent typing uses previous context. Steps 1 & 4 will fail initially, but after a few keystrokes, will start to work.)
- [ ] Chrome browser Word Online _Note: Not using the Office Extension for Chrome - not sure if that would make a difference_
    1. [ ] a) Beginning of paragraph (currently known compatibility issues: steps 1, 3, 4 & 5)
    2. [ ] b) Elsewhere in paragraph
- [ ] Atom editor (currently [known compatibility issue](https://github.com/keymanapp/keyman/issues/177) for steps 3, 4 & 5)
- [ ] Safari browser URL bar
- [ ] Safari browser Facebook search control
- [ ] Safari browser Google Docs document (currently known compatibility issue for steps 3, 4 & 5. Step 1 will fail initially, but after a few keystrokes, it will start to work.)
- [ ] Safari browser Word Online
    1. [ ] a) Beginning of paragraph (currently known compatibility issues: steps 1, 7 & 8)
    2. [ ] b) Elsewhere in paragraph (occasionally steps 4 & 5 deletes a preceding (space?) character, but I haven't figured out when/why. Step 7 is not relevant. Step 8 fails for the same reason it doesn't work at the beginning of the paragraph.)
- [ ] Firefox browser URL bar
- [ ] Firefox browser Facebook search control
- [ ] Firefox browser Google Docs document (currently known compatibility issue for steps 3, 4 & 5. Step 1 will fail initially, but after a few keystrokes, it will start to work.)
- [ ] Firefox browser Word Online
    1. [ ] a) Beginning of paragraph
    2. [ ] b) Elsewhere in paragraph
- [ ] Messages app
- [ ] Notes app
- [ ] TextEdit
- [ ] Terminal (known compatibility issues: Steps 1 & 3 insert an extra leading space if there are no preceding characters. Skip step 4 - mouse doesn't move insertion point in Terminal. Step 5 can be done using left-arrow instead. Skip steps 7 & 8.)
- [ ] LibreOffice Vanilla (currently known compatibility issue for steps 3 & 5; any selection change made using the mouse will not be detected, so subsequent typing uses previous context).
- [ ] Mail (message body)
- [ ] MS Word (compatibility issue with step 1 - under investigation)
- [ ] MS Powerpoint (known compatibility issues - need to investigate more)

### ISIS-Devanagari ###
Select the ISIS-Devanagari keyboard. For each of the following applications/contexts, test that 1) typing **jima** produces **जिमा**; 2) typing **ji**, left-arrow, **ma** produces **माजि**; 3) typing **jj**, left-arrow, **i** produces **जिज**; 4) typing **jj**, then mouse-clicking between the two **व** characters, and then typing **i** produces **जिज**. 5) typing **aj**, then mouse-clicking between the **अ** and **ज** characters, and then typing **i** produces **अइज**. In each of the last four cases, the insertion point should end up before the final **ज** character. 6) delete backspaces over a single Unicode character/code point. 7) common keyboard shortcuts for the app work as expected. For example: ⌘-F (typically opens a Find dialog or control); ⌘-O (File Open); ⌘-X (Cut); ⌘-C (Copy); ⌘-V (Paste); ⌘-A (Select All). (Note that in Google Docs, these commands correspond to both a Google-Docs command and a browser command. The "normal" behavior in all three browsers is to activate the Google Docs command, not the browser command, with the exception that ⌘-O in Safari opens Safari's standard macOS Open file dialog.)
- [ ] Chrome browser URL bar
- [ ] Chrome browser Facebook search control
- [ ] Chrome browser Google Docs document (Steps 1 & 4 will fail initially, but after a few keystrokes, will start to work unless you type too fast. Currently known compatibility issue with steps 3 & 5.)
- [ ] Chrome browser Word Online
    1. [ ] a) Beginning of paragraph (Currently known compatibility issue with steps 1-4. There are generally lots of issues with Word in the Chrome)
    2. [ ] b) Elsewhere in paragraph (Step 2 will work, but only if you click left-arrow twice, as the first once makes no visible difference, though it is presumably moving past the "i" character.)
- [ ] Atom editor (currently [known compatibility issue](https://github.com/keymanapp/keyman/issues/177))
- [ ] Safari browser URL bar
- [ ] Safari browser Facebook search control
- [ ] Safari browser Google Docs document (currently known compatibility issue for steps 3 & 4. Step 1 will fail initially, but after a few keystrokes, it will start to work.)
- [ ] Safari browser Word Online
    1. [ ] a) Beginning of paragraph (currently known compatibility issues with steps 1-2. Step 1 works if there is following text on the line. So does step 2, but you have to click left-arrow twice.)
    2. [ ] b) Elsewhere in paragraph (Step 2 will work, but only if you click left-arrow twice, as the first once makes no visible difference, though it is presumably moving past the "i" character.)
- [ ] Firefox browser URL bar
- [ ] Firefox browser Facebook search control
- [ ] Firefox browser Google Docs document (currently known compatibility issue for steps 3 & 4)
- [ ] Firefox browser Word Online
    1. [ ] a) Beginning of paragraph (currently known compatibility issues with step 2)
    2. [ ] b) Elsewhere in paragraph (currently known compatibility issues with step 2)
- [ ] Messages app
- [ ] Notes app
- [ ] TextEdit
- [ ] Terminal (skip step 4 - mouse doesn't move insertion point in Terminal)
- [ ] LibreOffice Vanilla (currently known compatibility issue for step 3 and (causing **data loss**) step 5.
- [ ] Mail (message body)
- [ ] MS Word (compatibility issue with step 1 - under investigation)
- [ ] MS Powerpoint (known compatibility issues - need to investigate more)

### Special Google Docs/Word Online Compatibility Issues ###
1) Select one or more characters. Using any keyboard, type a single keystroke that is expected to output a single special character (e.g. **t** in Amharic). The resulting character should be displayed but not be selected. 2) Using the Amharic keyboard, type **tt** (should produce **ትት**); select the second **ት** and type **a**. The selected **ት** should be removed, and the first **ት** should be replaced by **ታ**.
- [ ] Safari / Google Docs (currently known compatibility issue upon initial activation, but will correct itself after a few keystrokes.)
- [ ] Safari / Word Online document
    1. [ ] a) Beginning of paragraph
    2. [ ] b) Elsewhere in paragraph
- [ ] Chrome / Google Docs
- [ ] Chrome / Word Online document
    1. [ ] a) Beginning of paragraph
    2. [ ] b) Elsewhere in paragraph
- [ ] Firefox / Google Docs
- [ ] Firefox / Word Online document
    1. [ ] a) Beginning of paragraph
    2. [ ] b) Elsewhere in paragraph

## Following steps are NOT COMPLETE! ##

### Other??? ###

## Menu Functionality Tests ##
### Get Started ###
- [ ] Verify touching **Add a keyboard for your language** pulls up the **Add New Keyboard** menu
- [ ] Verify touching **Enable Keyman as system-wide keyboard** pulls up accurate instructions.
- [ ] Verify touching **More info** brings up an accurate version and "Getting Started" page.
- [ ] Set **Don't show again** to checked, close and re-open Keyman, and verify **Get Started** menu does not appear

Note that the stated version will be inaccurate if run within the Simulator instead of on a physical device.

### Add New Keyboard ###
This menu is accessed via **Get Started** menu or the globe button on the OSK
- [ ] On the device, enable internet connectivity
- [ ] Verify a new keyboard can be downloaded and selected
- [ ] Return to the text input screen and confirm that it operates correctly.
- [ ] Without changing selected language, confirm that it can be cleanly deleted via the keyboard's `>` option menu.  
- [ ] Confirm that EuroLatin2 is selected afterward.
- [ ] On the device, disable internet connectivity
- [ ] Attempt to download another keyboard and verify device immediately displays a msg "No internet connection"

### Share ###
- [ ] Type and verify text can be copied and shared to external app

### Keyman Browser ###
- [ ] On default page, click on text field and set system keyboard to Keyman
- [ ] Verify can type with Keyman as system keyboard
- [ ] Close and reopen Keyman app

### Text Size ###
- [ ] Verify text can be rescaled from Text Size 16 to 72

### Clear Text ###
- [ ] Verify text can be cleared

### Info ###
- [ ] Verify that the Keyman IOS version briefly appears and record the version
- [ ] Verify that the Info menu options matches that of the **More Info...** option from the **Get Started** menu option.

## Keyboard Tests

- [ ] Confirm all keyboard tests below have been performed in both portrait and landscape modes.

### **English (Eurolatin2)** in-app
- [ ] In portrait orientation, verify that the OSK appears and fills the width the bottom of the screen
- [ ] Verify long-press `q` key works
- [ ] Verify long-press `p` key works
- [ ] Verify uppercase layer can be selected via `SHIFT`
- [ ] Verify number layer can be selected via `123`
- [ ] Verify long-press `1` key works
- [ ] Verify long-press `0` key works
- [ ] Verify backspace, space, and enter keys work
- [ ] Verify **French: French** keyboard can be added via globe button

Note that the shown EuroLatin2 is a highly customized keyboard explicitly designed for mobile.

### **French: French** in-app
- [ ] Verify that long-press `SHIFT` key works and allows selection of layers.
- [ ] Ensure key inputs from the right-most selectable long-press layer works.
- [ ] Revert to the default layer and ensure basic key inputs work.
- [ ] Use the globe key to access the keyboard menu.
- [ ] From the French `>` menu, follow the "Help link" and ensure it connects properly to help.keyman.com.
- [ ] Returning to the app, delete the **French: French** keyboard.

Note that at this time, the long press layer keys may not display properly:  reference https://github.com/keymanapp/keyman/issues/238 for details.

Note that the specified French keyboard lacks a customized keyboard layout for mobile, relying instead upon the default one provided by KeymanWeb.

## What's New Tests
- [ ] Refer to the new changes in `ios/history.md` and verify functionality