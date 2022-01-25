# Keyman for macOS Acceptance Test Procedures #

1. These test procedures are to be run before moving from alpha to beta, or beta to stable, or before PRs are merged into stable branches.
2. Copy these checklists of tests into a new issue (for tier transitions) or a comment on the PR.
3. When annotating results, use `>` at the start of a new line under the checkbox to note the result. (For an example, see #3973).

## Visual Inspection of master branch
- [ ] ![Build Status](https://build.palaso.org/app/rest/builds/buildType:(id:Keyman_iOS_Master)/statusIcon) Verify latest CI build of [master](https://build.palaso.org/viewType.html?buildTypeId=KeymanMac_Master) is successful

- [ ] Verify `mac/history.md` contains all the current changes

## Setup Steps ##
- [ ] Ensure the device is running the latest version of macOS

- [ ] Uninstall previous version of Keyman on the device

- [ ] Install latest master build (or whatever version is to be tested) of Keyman on the device

## Basic smoke test ##
- [ ] Verify that the version displayed in the About box is correct.

- [ ] On device, turn Wifi off and/or disconnect Ethernet cable

- [ ] Activate Keyman and select Keyman Configuration from the input methods menu. Click **Download keyboard**

- [ ] Verify error message "Could not reach Keyman server!" is displayed (This is currently not happening. Bug reported as: https://github.com/keymanapp/keyman/issues/302)

- [ ] Close Keyman configuration windows.

- [ ] On device, re-enable Internet connectivity

- [ ] Activate Keyman and select Keyman Configuration from the input methods menu. Click **Download keyboard**.

- [ ] Verify that page displays correctly (should have a **Keyboard Search** box with the prompt: **Enter language or keyboard**.

- [ ] Search for Amharic. Should see several keyboards, including some by The Ge'ez Frontier Foundation and some by SIL.

- [ ] Double-click any KMP file (in Finder). Should see a “Do you want the Keyman Input Method to install this Package?“ message. If you click Yes, the package should be installed (or updated) and the configuration window should display, showing that the keyboard(s) in the package are installed and enabled. If you click No, the configuration window should not be displayed (but there is a known issue that the very first time after Keyman loads, if the configuration window has not been shown, it will be displayed even if the user clicks No).

## Application Compatibility Tests ##
### Amharic ###
Select the Amharic keyboard. For each of the following applications/contexts, test that 

  1) typing **ta** produces **ታ**;
  2) typing **t**, left-arrow, **a** produces **አት**;
  3) typing **tt**, left-arrow, **a** produces **ታት**;
  4) typing **tt**, then mouse-clicking between the two **ታ** characters, and then typing **a** produces **ታት**.
  
     In each of the last three cases, the insertion point should end up before the final **ት** character. 
  
  6) common keyboard shortcuts for the app work as expected. For example: ⌘-F (typically opens a Find dialog or control); ⌘-O (File Open); ⌘-X (Cut); ⌘-C (Copy); ⌘-V (Paste); ⌘-A (Select All). (Note that in Google Docs, these commands correspond to both a Google-Docs command and a browser command. The "normal" behavior in all three browsers is to activate the Google Docs command, not the browser command, with the exception that ⌘-O in Safari opens Safari's standard macOS Open file dialog.)

  7) with a few characters displayed, ⌘-A followed by  typing **t** replaces selected characters with **ት**.
  8) typing **at**, then ⌘-A, followed by **a** produces **አ**.

- [ ] Chrome browser URL bar

- [ ] Chrome browser Facebook search control

- [ ] Chrome browser Google Docs document (currently known compatibility issue for steps 3, 4 & 5 because any selection change will cause the context to be reset - Google docs can't report context.)

- [ ] Chrome browser Word Online _Note: Not using the Office Extension for Chrome - not sure if that would make a difference_
    1. [ ] a) Beginning of paragraph (currently [known compatibility issues](https://github.com/keymanapp/keyman/issues/3970) steps 1, 3, 4 & 5)
    2. [ ] b) Elsewhere in paragraph

- [ ] Atom editor - test in Snippet editor (currently known compatibility issue for steps 3, 4 & 5)

- [ ] Safari browser URL bar

- [ ] Safari browser Facebook search control

- [ ] Safari browser Google Docs document (currently known compatibility issue for steps 3, 4 & 5 because any selection change will cause the context to be reset - Google docs can't report context.)

- [ ] Safari browser Word Online
    1. [ ] a) Beginning of paragraph (currently [known compatibility issues](https://github.com/keymanapp/keyman/issues/3970) steps 1, 3, 4 & 5, 7&8)
    2. [ ] b) Elsewhere in paragraph (occasionally steps 4 & 5 deletes a preceding (space?) character, but I haven't figured out when/why. Step 7 is not relevant. Step 8 fails for the same reason it doesn't work at the beginning of the paragraph. There seems to be a certain level of general twitchiness, with extra characters sometimes being displayed - sometimes only briefly - and characters being deleted.)

- [ ] Firefox browser URL bar

- [ ] Firefox browser Facebook search control

- [ ] Firefox browser Google Docs document (currently known compatibility issue for steps 3, 4 & 5 because any selection change will cause the context to be reset - Google docs can't report context.)

- [ ] Firefox browser Word Online
    1. [ ] a) Beginning of paragraph
    2. [ ] b) Elsewhere in paragraph

- [ ] Messages app
    1. [ ] a) New message with nobody filled in in To: line
    2. [ ] b) New message in existing conversation, such that the message area has grayed out text: "iMessage") 

- [ ] Notes app

- [ ] TextEdit

- [ ] Terminal (known compatibility issues: Steps 1 & 3 insert an extra leading space if there are no preceding characters.  Skip step 4 - mouse doesn't move insertion point in Terminal. Step 5 can be done using left-arrow instead. Skip steps 7 & 8. If the Terminal window has LOTS of text in it, it won't provide any context, which leads to other compatibility problems.)

- [ ] LibreOffice 7.0 (currently [known compatibility issue](https://github.com/keymanapp/keyman/issues/175) for steps 3, 4 & 5 because any selection change will cause the context to be reset - LibreOffice Vanilla can't report context.).

- [ ] Mail (message body)

- [ ] MS Word

- [ ] MS Powerpoint (see #687 for compat issue)

- [ ] Adobe InDesign ([compatibility issues](keymanapp/keyman: Issue #782) with steps 1-5.)

## Optional test of Sentry error reporting ##
1. In Keyman, turn on verbose logging.
2. Optionally, in Console filter all messages from the **Keyman** process having the text **Sentry**
3. Select a keyboard called **EnglishSpanish** (see /mac/test/EnglishSpanish folder in the source repo)
4. Open an editable file in Xcode.
5. Type **Sentry force now**
- [ ] With each keystroke, Console messages should indicate that the character is being added to the Easter egg string.
- [ ] When the final **w** is typed, a Console message should indicate: **Forcing crash now!**
- [ ] After some delay (you may need to switch Keyman off and on again), the new crash should appear in the console on sentry.keyman.com.
 
## OSK UI/Functionality Tests ##
- [ ] Verify behavior of "Always show on-screen keyboard" option
- [ ] Verify behavior and appearance of On-Screen Keyboard and the menu that toggles it on and off.
- [ ] With OSK visible, verify that switching keyboards updates the display to show the appropriate layout.
- [ ] Verify that switching to system keyboard or other IM turns off Keyman OSK.

## What's New Tests
- [ ] Refer to the new changes in `HISTORY.md` and verify functionality; add checkboxes here for each point
