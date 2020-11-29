# Keyman Developer Acceptance Test Procedures #

1. These test procedures are to be run before moving from alpha to beta, or beta to stable, or before PRs are merged into stable branches.
2. Copy these checklists of tests into a new issue (for tier transitions) or a comment on the PR.
3. When annotating results, use `>` at the start of a new line under the checkbox to note the result. (For an example, see #3973).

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
- [ ] Uninstall previous versions of Keyman for Windows and Keyman Developer on the system
- [ ] Restart system, install updates

# Keyman Developer
- [ ] Verify that Keyman Developer starts
- [ ] Open a .kpj project, load keyboards and verify that you can compile them

## What's New Tests
- [ ] Refer to the new changes in `/HISTORY.md` and verify functionality
