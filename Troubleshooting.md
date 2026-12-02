# Troubleshooting

## Tala says it can't reach my keyring, or that it's locked

Tala keeps your sign-in in your desktop keyring, which GNOME Keyring and KDE Wallet can provide. In the snap it goes through the desktop's secret portal when there is one; without it, Tala shows the command that lets the snap reach the keyring directly (`sudo snap connect tala:password-manager-service`). Unlock the keyring if it asks, then choose **Try again**. If you log in automatically without a password, your desktop may ask you to unlock the keyring each time Tala starts.

## "Please sign in again"

Your server no longer accepts Tala's app password, perhaps because it was revoked in your security settings. Sign in again from that screen.

## A call says it needs the High Performance Backend

That's a conversation hosted on another server, and those calls need it. See [[Calls]].

## A call connects but I can't see or hear the other person

On a server without the High Performance Backend, you connect directly to each other, and some networks block that. Your server's administrator can add a TURN server to get around it. See [[Calls]].

## The desktop says Tala isn't responding during a call

Some older webcams take several seconds to start or to change settings, and GNOME may ask whether to force Tala to quit. Choose **Wait**: the call carries on. Modern webcams don't do this. If it keeps happening, [report it](#reporting-a-problem) from the menu right after a call, so the log goes with it.

## No chime

Check **Message sound** in the menu and your desktop's Do Not Disturb and notification settings. Not every notification system plays sounds this way.

## No count on the dock icon

The window has to be unfocused and Tala's icon has to be on the dock, so pin it if you run Tala in the tray. Docks without support for the count won't show one.

## No tray icon

Your desktop needs a tray host. On GNOME, that's an AppIndicator extension.

## Nobody's status shows, or there's no Status in the menu

Statuses come from your server's **User status** app. With it disabled, Tala hides the Status choice and shows no dots; a server admin can enable it under Apps, or with `occ app:enable user_status`, and Tala picks it up when restarted. With it enabled, people who haven't been active since show no dot until they are, just as in the web interface.

## A dropped file isn't sent

Tala runs in a snap, which can only open files you give it. Files in your home folder work. For files on a USB drive or another disk, connect the permission once with `sudo snap connect tala:removable-media`, or use the attach button, which can open files anywhere.

## /giphy shows no pictures

"This server has no GIF search" or no panel at all means your Nextcloud doesn't have the Giphy integration app. "GIF search isn't set up yet" means it has the app but no Giphy key: an admin can create a free key at developers.giphy.com and paste it into the app's admin settings. "GIF search is busy" means the server's key has used its 100 searches for this hour; try again later.

## Reporting a problem

Choose **Report a problem…** from the menu, or the link on the sign-in screen. You don't have to write anything: Tala's recent log and what it can check about your setup go with the report. No GitHub account is needed.

![The Report a problem dialog](https://raw.githubusercontent.com/wiki/kz6fittycent/tala/images/report.png)

Reports become public issues on Tala's GitHub page. Your server address, username, room tokens, IP addresses and home folder name are masked first, and Tala's log doesn't include your messages. **What gets sent** shows all of it before you send. If you add contact details, they're public too.

After a crash, Tala offers to report it. A report that can't be sent is saved and tried again the next time Tala starts.

You can also [open an issue](https://github.com/kz6fittycent/tala/issues) directly. The logs are in Tala's config folder, `~/snap/tala/current/.config/tala/` for the snap and `~/.config/tala/` for a local build:

- `log.txt` for this run
- `log.previous.txt` for the run before

Logs leave out passwords and message text, but they can include your server's address and conversation tokens, so look before you post one.
