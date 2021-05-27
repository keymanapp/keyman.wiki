# Basic Setup

1. Install macOS Big Sur + updates
1. Install XCode, start once
1. Change sleep preference to never sleep

# Keyman for macOS, Keyman for iOS, KeymanWeb, FirstVoices Keyboards for iOS requirements

1. Install certificates and private keys
    * FVKeyboards certificate
    * Keyman for iOS
    * Keyman for macOS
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
1. `brew install adoptopenjdk11`
1. `brew install rsync`
1. Install Build Agent software
1. Add `KeymanBuildAgent` environment variable to .zshrc and .bashrc 
1. Add ssh keys for publishing artifacts

# Keyman Core requirements

1. `brew install meson`
1. `curl https://sh.rustup.rs -sSf | sh`

(For now we don't support rebuilding keyboards on macOS for core, until we have a better cross-platform kmcomp)