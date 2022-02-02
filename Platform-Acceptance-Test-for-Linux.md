# Keyman for Linux Acceptance Test Procedures #

1. These test procedures are to be run before moving from alpha to beta, or beta to stable, or before PRs are merged into stable branches.
2. Copy these checklists of tests into a new issue (for tier transitions) or a comment on the PR.
3. When annotating results, use `>` at the start of a new line under the checkbox to note the result. (For an example, see #3973).

## Visual Inspection of master/beta branches
- [ ] ![Build Status](https://build.palaso.org/app/rest/builds/buildType:(id:KeymanLinux_Master)/statusIcon) Verify latest CI build of [master](https://build.palaso.org/viewType.html?buildTypeId=KeymanLinux_Master) is successful
- [ ] ![Build Status](https://build.palaso.org/app/rest/builds/buildType:(id:KeymanLinux_Beta)/statusIcon) Verify latest CI build of [beta](https://build.palaso.org/viewType.html?buildTypeId=KeymanLinux_Beta) is successful
- [ ] Verify `/HISTORY.md` contains all the current changes

## Gather Assets for Testing
- [ ] Ubuntu 18.04 Bionic - VM or physical okay
- [ ] Ubuntu 20.04 Focal - VM or physical okay
- [ ] Ubuntu 21.10 Impish with X11 - VM or physical okay
- [ ] Ubuntu 21.10 Impish with Wayland - VM or physical okay
- [ ] Wasta 20.04 - VM or physical okay

## Setup Steps
- [ ] Uninstall previous versions of Keyman for Linux on the system

# Keyman for Linux

## Basic installation (all platforms)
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
- [ ] Click "Download", enter search for "Khmer", and click the "Khmer Angkor" keyboard
- [ ] Click "Install keyboard"
- [ ] If the package includes a readme file, verify that it appears in the install window
- [ ] If the package includes a welcome file, verify that it appears after installation
- [ ] Verify the new keyboard appears in "Keyman Configuration"
- [ ] Verify the keyboard was added to GNOME
    - [ ] From Ubuntu, start "Settings" --> "Region & Language"
    - [ ] Verify the keyboard appears in the "Input Sources" list
    - [ ] Verify the language tag for the current keyboard appears in the keyboard/language dropdown list in the task bar
          (`"en"` for English") (if the keyboard indicator doesn't show, reboot)
    - [ ] If the keyboard doesn't appear in the dropdown list, note that fact and reboot, then check again
- [ ] Click Windows-spacebar to switch to the newly installed keyboard
- [ ] In a text editor (gedit), verify that the newly installed keyboard can type
- [ ] In LibreOffice Writer, verify that the newly installed keyboard can type

## Add a keyboard for an additional language (all platforms)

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

## Install a package from disk (all platforms)
- [ ] Open https://keyman.com/keyboards/sil_ipa in the browser. Download the `sil_ipa.kmp` keyboard linked after "Package Download".
- [ ] From the "Keyman Configuration" panel, click "Install"
- [ ] Browse to the local `sil_ipa.kmp` file on disk and click "Open" to install it
- [ ] If the package includes a readme file, verify that it appears in the install window
- [ ] If the package includes a welcome file, verify that it appears after installation
- [ ] Verify the keyboard was added to GNOME
    - [ ] From Ubuntu, start "Settings" --> "Region & Language"
    - [ ] Verify the keyboard appears in the "Input Sources" list
    - [ ] Verify the language tag for the current keyboard appears on the top right of the screen
- [ ] Click Windows-spacebar to switch to the newly installed keyboard
- [ ] In a text editor, verify that the newly installed keyboard can type

## About keyboard (one platform sufficient)
- [ ] From the "Keyman Configuration" panel, select a keyboard and click "About"
- [ ] Verify package and keyboard information is displayed
- [ ] For a keyboard downloaded from keyman.com, verify a QR Code link is displayed

## Keyboard help (one platform sufficient)
- [ ] From the "Keyman Configuration" panel, select a keyboard and click "Help"
- [ ] If the package does not include a welcome file verify that the "Help" button is disabled
- [ ] If the package includes a welcome file, verify that it appears.

## Options (one platform sufficient)
- [ ] From the "Keyman Configuration" panel, select the "EuroLatin (SIL)" keyboard and click "Options"
- [ ] Verify the Options dialog appears.
- [ ] Select a different keyboard that doesn't provide options
- [ ] Verify the Options button is disabled.

## On Screen Keyboard tests (all platforms)
- [ ] From the launcher, start "onboard"
- [ ] Verify the OSK for the current keyboard appears at the bottom of the screen
- [ ] Verify that the default OSK (en-US) is shown if the current keyboard doesn't have one
- [ ] Click Windows-spacebar to switch to another keyboard than has an OSK
- [ ] Verify the OSK switches to match the current keyboard
- [ ] In a text editor, verify clicking on an OSK key produces expected output

## On Screen Keyboard configuration (all platforms)
- [ ] From the launcher, start "onboard settings"
- [ ] Verify the "Onboard Preferences" panel appears

## Command line tools (one platform sufficient)

Run the following tests in a terminal window:

### km-package-get

- [ ] Run `km-package-get`. Verify that you get an error message.
- [ ] Run `km-package-get hieroglyphic`. Verify the file `~/.cache/keyman/hieroglyphic.kmp` got downloaded.
- [ ] Run `man km-package-get`. Verify it shows the manual page explaining the parameters. 
- [ ] Open https://help.keyman.com/products/linux/15.0/reference/km-package-get in the browser. Verify you get the same information as in the manual page.

### km-package-install

- [ ] Run `km-package-install`. Verify that you get an error message.
- [ ] Run `km-package-install -p sil_korda_jamo`. Verify that this adds the "Korean KORDA Jamo (SIL)" keyboard to the keyboard dropdown.
- [ ] Run `sudo km-package-install -s -f ~/.cache/keyman/hieroglyphic.kmp`. Verify that this adds the "Hieroglyphic" keyboard for ancient Egyptian to the keyboard dropdown.
- [ ] Run `man km-package-install`. Verify it shows the manual page explaining the parameters. 
- [ ] Open https://help.keyman.com/products/linux/15.0/reference/km-package-install in the browser. Verify you get the same information as in the manual page.

### km-package-list-installed

- [ ] Run `km-package-list-installed`. Verify that it lists the keyboards you previously installed.
- [ ] Run `km-package-list-installed -u`. Verify you get the same list as in the previous test.
- [ ] Run `km-package-list-installed --long`. Verify that it lists the keyboards you previously installed, displaying details for each keyboard.
- [ ] Run `km-package-list-installed -s`. This should show the Hieroglyphic keyboard as the only one under "Installed shared Keyman keyboard packages".
- [ ] Run `km-package-list-installed -u`. The Hieroglyphic keyboard should not show up in the list.
- [ ] Run `km-package-list-installed -o`. There should be no keyboards under "Installed OS Keyman keyboard packages".
- [ ] Run `man km-package-list-installed`. Verify it shows the manual page explaining the parameters.
- [ ] Open https://help.keyman.com/products/linux/15.0/reference/km-package-list-installed in the browser. Verify you get the same information as in the manual page.

### km-kvk2ldml

- [ ] Run `km-kvk2ldml`. Verify that you get an error message.
- [ ] Run `km-kvk2ldml -o /tmp/test.ldml ~/.local/share/keyman/khmer_angkor/khmer_angkor.kvk`. Verify that this creates the file `/tmp/test.ldml`.
- [ ] Run `km-kvk2ldml -p ~/.local/share/keyman/khmer_angkor/khmer_angkor.kvk`. Verify that this prints information about the keyboard.
- [ ] Run `km-kvk2ldml -k -p ~/.local/share/keyman/khmer_angkor/khmer_angkor.kvk`. Verify that in addition to the information about the keyboard it prints the keys contained in the keyboard.
- [ ] Run `man km-kvk2ldml`. Verify it shows the manual page explaining the parameters.
- [ ] Open https://help.keyman.com/products/linux/15.0/reference/km-kvk2ldml in the browser. Verify you get the same information as in the manual page.

### km-package-uninstall

- [ ] Run `km-package-uninstall`. Verify that you get an error message.
- [ ] Run `km-package-uninstall sil_korda_jamo`
    - [ ] Verify that this removes the "Korean KORDA Jamo (SIL)" keyboard from the keyboard dropdown
    - [ ] Verify that the folder `~/.local/share/keyman/sil_korda_jamo` no longer exists
- [ ] Run `sudo km-package-uninstall -s hieroglyphic`
    - [ ] Verify that this removes the "Hieroglyphic" keyboard from the keyboard dropdown
    - [ ] Verify that the folder `/usr/local/share/keyman/hieroglyphic` no longer exists
- [ ] Run `man km-package-uninstall`. Verify it shows the manual page explaining the parameters. 
- [ ] Open https://help.keyman.com/products/linux/15.0/reference/km-package-uninstall in the browser. Verify you get the same information as in the manual page.

### km-config
- [ ] Run `km-config`. Verify that it opens the "Keyman Configuration" dialog.
- [ ] Run `km-config --version`. Verify that it outputs the version number.
- [ ] Run `km-config -i file://$HOME/.cache/keyman/hieroglyphic.kmp`. Verify that this opens the installation dialog for the hieroglyphic keyboard.
- [ ] Run `km-package-get el_dinka && km-config --install ~/.cache/keyman/el_dinka.kmp`. Verify that this opens the installation dialog for the el_dinka/Thuɔŋjäŋ keyboard.
- [ ] Run `km-config keyman://download/keyboard/sil_pan_africa_positional?bcp47=bjt-latn`
    - [ ] Verify that this brings up the installation dialog for the "Pan Africa Positional (SIL)" keyboard
    - [ ] Verify that the "Pan Africa Positional (SIL)" shows up for Balanta-Ganja in the keyboards dropdown list
- [ ] Run `man km-config`. Verify it shows the manual page explaining the parameters. 
- [ ] Open https://help.keyman.com/products/linux/15.0/reference/km-config in the browser. Verify you get the same information as 
in the manual page.

## Verify specific keyboards (all platforms)

- [ ] Open LibreOffice Writer. Switch to "IPA (SIL)" keyboard. Type `n>`. Verify that the result is "ŋ".
- [ ] Open gedit. Switch to "IPA (SIL)" keyboard. Type `n>`. Verify that the result is "ŋ".
- [ ] Open LibreOffice Writer. Switch to "Korean KORDA Jamo (SIL)" keyboard. Type `han<space>geul<space>`. Verify that the result is "한글".
- [ ] Open gedit. Switch to "Korean KORDA Jamo (SIL)" keyboard. Type `han<space>geul<space>`. Verify that the result is "한글".
- [ ] Open LibreOffice Writer. Switch to "Khmer Angkor" keyboard. Type `kEjmr`. Verify that the output is "ខ្មែរ".
- [ ] Open gedit. Switch to "Khmer Angkor" keyboard. Type `kEjmr`. Verify that the output is "ខ្មែរ".

## Uninstallation (all platforms)
- [ ] Remove the keyman package

  ```bash
  sudo apt --autoremove remove keyman
  ```

- [ ] Verify no errors are displayed
- [ ] Verify the directory and files in `/usr/lib/python3/dist-packages/keyman_config` are gone
- [ ] Verify that the user installed keyboards didn't get removed, i.e. the subdirectories under `~/.local/share/keyman` still exist and still contain the `*.kmp` and other files.

## What's New Tests ???
- [ ] Refer to the new changes in `linux/history.md` and verify functionality

