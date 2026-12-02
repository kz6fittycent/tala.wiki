# Installation

## Snap

Tala is a snap for 64-bit Linux (amd64):

    sudo snap install tala

New versions go to the candidate channel first, for testing. To help test them:

    sudo snap install tala --channel=latest/candidate
    # or, if Tala is already installed:
    sudo snap refresh tala --channel=latest/candidate

The camera and microphone connect on their own. Tala keeps your sign-in in your keyring through the desktop's secret portal, which needs no permission. On a desktop without that portal, Tala says it can't reach your keyring; then connect this, once:

    sudo snap connect tala:password-manager-service

Files in your home folder can be sent without anything more. If files dragged from a USB drive or another disk can't be read, connect this too:

    sudo snap connect tala:removable-media

## Building from source

You need [Flutter](https://docs.flutter.dev/get-started) and these development packages (Debian and Ubuntu names):

    sudo apt install libayatana-appindicator3-dev libsecret-1-dev

Then:

    git clone https://github.com/kz6fittycent/tala.git
    cd tala
    flutter build linux --release --no-tree-shake-icons

The app is `build/linux/x64/release/bundle/tala`. To add it to your application menu and give it its icon:

    tool/install-desktop.sh

Keep that flag, because without it the release build's trimmed icon font can lose an icon. The build downloads a prebuilt libwebrtc and stops if its checksum doesn't match.

Tala also uses `notify-send` for notifications and `pw-play` for the ring tone at run time.
