# Installation

## Snap

Tala is a snap for 64-bit Linux (amd64):

    sudo snap install tala

New versions go to the candidate channel first, for testing. To help test them:

    sudo snap install tala --channel=latest/candidate
    # or, if Tala is already installed:
    sudo snap refresh tala --channel=latest/candidate

Then connect the permissions it needs, which aren't connected automatically:

    sudo snap connect tala:password-manager-service
    sudo snap connect tala:camera
    sudo snap connect tala:audio-record
    sudo snap connect tala:removable-media

Tala needs the first to save your sign-in, the second for video, the third for your microphone and the last to send files dragged from USB drives and other disks. Files in your home folder work without it.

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
