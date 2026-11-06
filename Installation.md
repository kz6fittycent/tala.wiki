# Installation

Tala isn't published as a package yet. A snap is on its way, and this page will have the instructions when it's ready.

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
