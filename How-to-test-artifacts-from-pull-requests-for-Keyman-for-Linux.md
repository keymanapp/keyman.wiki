Each pull request (PR) that touches files from Keyman for Linux or core processor gets build with [GitHub Actions](https://github.com/keymanapp/keyman/actions/workflows/deb-packaging.yml). Testing those packages requires some manual steps.

## Prerequisites

- You'll need to be logged in to GitHub in order to be able to download the packages from GitHub Actions.

## Downloading and installing PR packages

### Downloading

To download the build artifacts for Linux it is easiest to follow the "Test Artifacts" link in the "User Test Results" comment of the PR. After downloading, unzip the files.

![Screenshot from 2022-02-23 15-20-03](https://user-images.githubusercontent.com/181336/155338009-3716229c-625a-4f99-8c09-6c6fabbfd7e3.png)

#### Alternative ways

<details>
<summary>Expand to see alternative ways to install build artifacts for Linux</summary>

1. Another way to download the build artifacts for Linux is click on the link on the PR popup on the Keyman status page, and then unzip the files.

![Keyman status page](https://user-images.githubusercontent.com/181336/151371661-e89d6e46-10be-4444-80a1-6413c02d11d9.png)

2. go through status section of PR on GitHub

Another option is to look in the status section of the PR on GitHub and click on the "Details" link behind "Debian packaging":

![image](https://github.com/keymanapp/keyman/assets/181336/9f560876-9e1e-4b56-9f3d-088a931d1e35)

On the GitHub action page click on "keyman-binarypkgs" link in the _Artifacts_ section:

![image](https://github.com/keymanapp/keyman/assets/181336/3a7521e8-1d3e-4f87-8c78-7777f3a47e53)

Clicking the link will download the artifacts as a zip file. Unpack the zip file.

</details>

### Installing

You can install the packages in a terminal window with:

```bash
cd $HOME/Downloads/keyman-binarypkgs # replace with the location of the .deb files
sudo apt update
sudo apt install \
  ./{ibus-keyman,libkeymancore,keyman-system-service}*$(lsb_release -s -c)*$(dpkg --print-architecture).deb \
  ./{keyman,python3-keyman-config}*$(lsb_release -s -c)*all.deb
```

<details>
<summary>Expand to see the correct command sequence prior to 17.0.195</summary>

```bash
cd $HOME/Downloads/keyman-binarypkgs # replace with the location of the .deb files
sudo apt update
sudo apt install \
  ./{ibus-keyman,libkmnkbp0,keyman-system-service}*$(lsb_release -s -c)*$(dpkg --print-architecture).deb \
  ./{keyman,python3-keyman-config}*$(lsb_release -s -c)*all.deb
```

</details>



Afterwards reboot the machine.

## Sanity check

Before running more detailed tests, please run a quick sanity check to verify things are in the expected state:

- open the Keyman Configuration window: from the launcher, enter Keyman Configuration. Alternatively from the command line run `km-config`.
- install any Keyman keyboard, either from keyman.com (Download button), or from a local .kmp file (Install button)
- verify that the keyboard appears in the dropdown with installed keyboards:

![Screenshot from 2021-12-07 09-41-51](https://user-images.githubusercontent.com/181336/144995721-f04f16cc-7659-4613-b995-4f70ff24adef.png)

### If the keyboard doesn't appear in the dropdown list

- open a terminal window and run `ps -C ibus-daemon -f`. Paste the output in a pull request comment.
- then reboot
- and check the dropdown again

If it still doesn't appear, scream for help - something is likely wrong with the system :smile: 
