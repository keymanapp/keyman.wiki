# Basic Setup

1. Install macOS Big Sur + updates
1. Install XCode, start once
1. Change sleep preference to never sleep
1. Enable ssh login (with appropriate password etc of course https://superuser.com/questions/104929/how-do-you-run-a-ssh-server-on-mac-os-x)
1. Set default shell to /opt/homebrew/bin/bash (add that to /etc/shells first), then chsh -s 

# Keyman for macOS, Keyman for iOS, KeymanWeb, FirstVoices Keyboards for iOS requirements

1. Install certificates and private keys
    * FVKeyboards certificate
    * Keyman for iOS
    * Keyman for macOS
    * ~/fastlane
1. Install provisioning profiles
    * Keyman x 2
    * FVKeyboards x 2
1. `xcode-select --install`
1. Install Homebrew
1. `brew install node.js`
1. `brew install swiftlint`
1. `brew install carthage`
1. `brew install pandoc`
1. `brew install coreutils`
1. `brew install getsentry/tools/sentry-cli`
1. `brew install jq`
1. `brew install bash`
1. `brew install wget`
1. `brew install cocoapods`
1. `brew install openjdk@11`
1. `brew install rsync`
1. `brew install hub`
1. Install Build Agent software
1. Add `KeymanBuildAgent` environment variable to .zshrc and .bashrc 
1. Add ssh keys for publishing artifacts
1. `brew install fastlane`
1. Login to keyman-server@github
1. Setup fastlane UTF-8 in .bash_profile / .zprofile:
   ```
   export LC_ALL=en_US.UTF-8
   export LANG=en_US.UTF-8
   ```

# Keyman Core requirements

1. `brew install meson`
1. `curl https://sh.rustup.rs -sSf | sh`
1. Add ~/.cargo/bin to path for buildAgent.properties

(For now we don't support rebuilding keyboards on macOS for core, until we have a better cross-platform kmcomp)