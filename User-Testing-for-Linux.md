# Keyman for Linux Acceptance Test Procedures #
These test procedures are to be run before any beta or stable build is published.

## Visual Inspection of master/beta branches
- [ ] ![Build Status](https://build.palaso.org/app/rest/builds/buildType:(id:KeymanLinux_Master)/statusIcon) Verify latest CI build of [master](https://build.palaso.org/viewType.html?buildTypeId=KeymanLinux_Master) is successful
- [ ] ![Build Status](https://build.palaso.org/app/rest/builds/buildType:(id:KeymanLinux_Beta)/statusIcon) Verify latest CI build of [beta](https://build.palaso.org/viewType.html?buildTypeId=KeymanLinux_Beta) is successful
- [ ] Verify `linux/history.md` contains all the current changes

## Gather Assets for Testing ##
- [ ] Ubuntu 18.04 Bionic - VMN or physical okay

## Setup Steps ##
- [ ] Uninstall previous versions of Keyman for Linux on the system

# Keyman for Linux #

## Basic installation ##
- [ ] Add the ppa
```
sudo add-apt-repository ppa:keymanapp/keyman-daily
sudo apt-get update
sudo apt-get install keyman onboard