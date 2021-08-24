# Keyman for Linux Acceptance Test Procedures #

1. These test procedures are to be run before moving from alpha to beta, or beta to stable, or before PRs are merged into stable branches.
2. Copy these checklists of tests into a new issue (for tier transitions) or a comment on the PR.
3. When annotating results, use `>` at the start of a new line under the checkbox to note the result. (For an example, see #3973).

## Visual Inspection of master/beta branches
- [ ] ![Build Status](https://build.palaso.org/app/rest/builds/buildType:(id:KeymanLinux_Master)/statusIcon) Verify latest CI build of [master](https://build.palaso.org/viewType.html?buildTypeId=KeymanLinux_Master) is successful
- [ ] ![Build Status](https://build.palaso.org/app/rest/builds/buildType:(id:KeymanLinux_Beta)/statusIcon) Verify latest CI build of [beta](https://build.palaso.org/viewType.html?buildTypeId=KeymanLinux_Beta) is successful
- [ ] Verify `/HISTORY.md` contains all the current changes

## Gather Assets for Testing ##
- [ ] Ubuntu 18.04 Bionic or
- [ ] Ubuntu 20.04 Focal or
- [ ] Ubuntu 21.04 Hirsute - VM or physical okay

## Setup Steps ##
- [ ] Uninstall previous versions of Keyman for Linux on the system

# Keyman for Linux #

## Basic installation ##
- [ ] Add the ppa
```
sudo add-apt-repository ppa:keymanapp/keyman-beta
sudo apt update
```
- [ ] Install keyman and onboard
```
sudo apt install keyman onboard-keyman
```
- [ ] From the launcher, start "Keyman Keyboard"
- [ ] Verify "Keyman Configuration" panel appears
- [ ] Click "Download", enter a keyboard to search for, and click the keyboard
- [ ] Click "Install keyboard"
- [ ] If the package includes a readme file, verify that it appears in the install window
- [ ] If the package includes a welcome file, verify that it appears after installation
- [ ] Verify the new keyboard appears in "Keyman Configuration"
- [ ] Verify the keyboard was added to GNOME
    - [ ] From Ubuntu, start "Settings" --> "Region & Language"
    - [ ] Verify the keyboard appears in the "Input Sources" list
    - [ ] Verify the language tag for the current keyboard appears on the top right of the screen (`"en"` for English")
          (if the keyboard indicator doesn't show, reboot)
- [ ] Click Windows-spacebar to switch to the newly installed keyboard
- [ ] In a text editor (gedit), verify that the newly installed keyboard can type

## Add a keyboard for an additional language

- [ ] From the launcher, start "Keyman Keyboard"
- [ ] Verify "Keyman Configuration" panel appears
- [ ] Click "Download", search for "icelandic", and click the "EuroLatin (SIL) (Icelandic language)" keyboard
- [ ] Click "Install keyboard"
- [ ] Verify that the readme appears in the install window
- [ ] Click "Install" button
- [ ] Verify that the welcome file appears after installation
- [ ] Verify the new keyboard appears in "Keyman Configuration"
- [ ] Verify the new keyboard appears on the top right of the screen (similar to "Icelandic (EuroLatin (SIL)) - is")
- [ ] Add the keyboard for an additional language in GNOME
    - [ ] From Ubuntu, start "Settings" --> "Region & Language"
    - [ ] In "Input Sources", click "+" to add input source
    - [ ] Search for the language (e.g. German) and select the "EuroLatin (SIL)" keyboard for that language (e.g. "German (EuroLatin (SIL))")
    - [ ] Click "Add"
    - [ ] Verify the language/keyboard combination appears in the "Input Sources" list
    - [ ] Verify the language tag for the current keyboard appears on the top right of the screen (`"en"` for English")
- [ ] Click Windows-spacebar to switch to the newly installed keyboard
- [ ] In a text editor (gedit), verify that the newly installed keyboard can type (e.g. typing `:a` should result in `ä`)

## Install a package from disk
- [ ] From the "Keyman Configuration" panel, click "Install"
- [ ] Browse to a local .kmp file on disk and click "Open" to install it
- [ ] If the package includes a readme file, verify that it appears in the install window
- [ ] If the package includes a welcome file, verify that it appears after installation
- [ ] Verify the keyboard was added to GNOME
    - [ ] From Ubuntu, start "Settings" --> "Region & Language"
    - [ ] Verify the keyboard appears in the "Input Sources" list
    - [ ] Verify the language tag for the current keyboard appears on the top right of the screen
- [ ] Click Windows-spacebar to switch to the newly installed keyboard
- [ ] In a text editor, verify that the newly installed keyboard can type

## About keyboard
- [ ] From the "Keyman Configuration" panel, select a keyboard and click "About"
- [ ] Verify package and keyboard information is displayed
- [ ] For a keyboard downloaded from keyman.com, verify a QR Code link is displayed

## Keyboard help
- [ ] From the "Keyman Configuration" panel, select a keyboard and click "Help"
- [ ] If the package does not include a welcome file verify that the "Help" button is disabled
- [ ] If the package includes a welcome file, verify that it appears.

## Options
- [ ] From the "Keyman Configuration" panel, select the "EuroLatin (SIL)" keyboard and click "Options"
- [ ] Verify the Options dialog appears.
- [ ] Select a different keyboard that doesn't provide options
- [ ] Verify the Options button is disabled.

## On Screen Keyboard tests
- [ ] From the launcher, start "onboard"
- [ ] Verify the OSK for the current keyboard appears at the bottom of the screen
- [ ] Verify that the default OSK (en-US) is shown if the current keyboard doesn't have one
- [ ] Click Windows-spacebar to switch to another keyboard than has an OSK
- [ ] Verify the OSK switches to match the current keyboard
- [ ] In a text editor, verify clicking on an OSK key produces expected output

## On Screen Keyboard configuration
- [ ] From the launcher, start "onboard settings"
- [ ] Verify the "Onboard Preferences" panel appears

## Command line tools

Run the following tests in a terminal window:

TODO: write these tests
- [ ] Verify existence and content of man pages (`man km-config` etc)

## Uninstallation
- [ ] Remove the keyman package

  ```bash
  sudo apt --autoremove remove keyman
  ```

- [ ] Verify no errors are displayed
- [ ] Verify the directory and files in `/usr/lib/python3/dist-packages/keyman_config` are gone

## What's New Tests
- [ ] Refer to the new changes in `linux/history.md` and verify functionality

