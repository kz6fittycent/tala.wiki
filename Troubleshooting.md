# Troubleshooting

## Tala says it can't reach my keyring, or that it's locked

Tala keeps your sign-in in your desktop keyring through the Secret Service, which GNOME Keyring and KDE Wallet can provide. Unlock the keyring if it asks, then choose **Try again**. If you log in automatically without a password, your desktop may ask you to unlock the keyring each time Tala starts.

## "Please sign in again"

Your server no longer accepts Tala's app password, perhaps because it was revoked in your security settings. Sign in again from that screen.

## Calls fail with a message about the High Performance Backend

Your server doesn't have it. See [[Calls]].

## No chime

Check **Message sound** in the menu and your desktop's Do Not Disturb and notification settings. Not every notification system plays sounds this way.

## No count on the dock icon

The window has to be unfocused and Tala's icon has to be on the dock, so pin it if you run Tala in the tray. Docks without support for the count won't show one.

## No tray icon

Your desktop needs a tray host. On GNOME, that's an AppIndicator extension.

## Reporting a problem

Please [open an issue](https://github.com/kz6fittycent/tala/issues) saying what you did and what happened. A log can help:

- `~/.config/tala/log.txt` for this run
- `~/.config/tala/log.previous.txt` for the run before

Logs leave out passwords and message text, but they can include your server's address and conversation tokens, so look before you post one.
