Each pull request (PR) that touches files from Keyman for Linux or core processor gets build on our Jenkins continuous integration server. Testing those packages requires some manual steps.

## Prerequisites

- create an account on Jenkins (see [below](#Creating-an-account-on-Jenkins))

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

Another option is to look in the status section of the PR on GitHub and click on the "Details" link behind "Test: Keyman packaging (Linux)":

Note: Do **not** use the "Test-14.0 (Keyman - Linux)" link.

![GitHubStatusSection](https://user-images.githubusercontent.com/181336/131090904-38d9c1b4-07dc-4f12-8e09-b5677f1770b9.png)

On the PR build page on Jenkins click on the "Build Artifacts" link at the top:

![JenkinsBuildArtifacts](https://user-images.githubusercontent.com/181336/131090959-0f8a3476-6a32-45a7-b52b-dac9bfd4a720.png)

You can either download all artifacts in a zip file, or click on the "results" link and then download only the packages for your Ubuntu version.

If you downloaded all artifacts, unpack the zip file.

</details>

### Installing

You can install the packages in a terminal window with:

```bash
cd $HOME/Downloads/archive/results # replace with the location of the .deb files
sudo apt update
sudo dpkg -i \
{ibus-keyman,libkmnkbp0}*$(lsb_release -s -c)*$(dpkg --print-architecture).deb \
{keyman,python3-keyman-config}*$(lsb_release -s -c)*all.deb
sudo apt install -f
```
Afterwards reboot the machine.

**Note:** Don't be alarmed if you get an error message from the `dpkg` step that processing `python3-keyman-config` failed (and also `keyman`) failed - that is expected because `dpkg` doesn't automatically install the required dependencies. The next step (`sudo apt install -f`) will rectify this and install the dependencies.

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

## Creating an account on Jenkins

In order to be able to download artifacts you need an account on the [Jenkins continuous integration server](https://jenkins.lsdev.sil.org). Please use **firstname_lastname** in all lowercase characters as account name. After account creation send an email to _gerrit at sil.org_ with your username so that you can be given the necessary permissions.