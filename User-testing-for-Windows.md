# Keyman Desktop and Keyman Developer Acceptance Test Procedures #

These test procedures are to be run before any beta or stable build is published. Copy these checklists of tests before PRs are merged into the beta and stable branches.

## Visual Inspection of master/beta branch
- [ ] ![Build Status](https://build.palaso.org/app/rest/builds/buildType:(id:Keyman_Build)/statusIcon) Verify latest CI build of [master](https://build.palaso.org/viewType.html?buildTypeId=Keyman_Build) is successful 
- [ ] ![Build Status](https://build.palaso.org/app/rest/builds/buildType:(id:KeymanDesktop_Beta)/statusIcon) Verify latest CI build of [beta](https://build.palaso.org/viewType.html?buildTypeId=KeymanDesktop_Beta) is successful 
- [ ] Verify `windows/src/desktop/history.md` and `windows/src/developer/history.md` contain all the current changes

## Gather Assets for Testing ##
- [ ] Windows 7 (x86) - VM or physical okay
- [ ] Windows 7 (x64) - VM or physical okay
- [ ] Windows 8.1 (x64) - VM or physical okay
- [ ] Windows 10 (x64) - VM or physical okay

## Setup Steps ##
- [ ] Uninstall previous versions of Keyman Desktop and Keyman Developer on the system
- [ ] Restart system, install updates

# Keyman Desktop #

## Basic installation ##
- [ ] Install test build keymandesktop-a.b.c.d.exe
- [ ] Make sure Keyman Desktop is started and visible in the Notification area
- [ ] Start Keyman Configuration
- [ ] Click Download Keyboard, select a keyboard from the download dialog and install it
- [ ] If the package includes a readme file, verify that it appears in the install window.
- [ ] If the package includes a welcome file, verify that it appears after installation.
- [ ] Click OK to close Keyman Configuration
- [ ] Start Notepad
- [ ] Verify that the newly installed keyboard appears in the Keyman menu and can be selected

## Install a package from disk ##
- [ ] Locate a .kmp file on disk and double-click to install it
- [ ] If the package includes a readme file, verify that it appears in the install window.
- [ ] If the package includes a welcome file, verify that it appears after installation.
- [ ] Start Notepad
- [ ] Verify that the keyboard appears in the Keyman menu

## Test keyboard output ##
- [ ] Start Notepad and select a Keyman keyboard (testing Legacy integration)
- [ ] Verify that various test sequences are output correctly
- [ ] Start Word and select a Keyman keyboard (testing TSF integration)
- [ ] Verify that various test sequences are output correctly

## On Screen Keyboard tests ##
- [ ] Click Keyman icon in Notification area, select On Screen Keyboard
- [ ] Verify that OSK displays correctly for selected Keyman keyboard
- [ ] Verify that typing characters by clicking on OSK produces expected output

## What's New Tests
- [ ] Refer to the new changes in `windows/src/desktop/history.md` and verify functionality


# Keyman Developer
- [ ] Verify that Keyman Developer starts
- [ ] Open a .kpj project, load keyboards and verify that you can compile them

## What's New Tests
- [ ] Refer to the new changes in `windows/src/developer/history.md` and verify functionality
