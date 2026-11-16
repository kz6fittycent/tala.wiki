# Calls

Start a call from the button in a conversation's header, or join one already running with **Join call**. During a call you can turn your microphone and camera on and off, and hang up.

While you wait for an answer you hear a ringing tone, for up to a minute. The other person's video fills the space beside the chat, cropped to fit, and your own camera sits above the chat. With more people, everyone shares that space evenly.

Your camera can take several seconds to start, depending on the camera. The call doesn't wait for it: the other side rings straight away, and your video follows once the camera is ready.

## Chat during a call

The conversation's chat sits beside the video, under your own camera, so you can share a link or a file without leaving the call. In a narrow window it goes under the video instead. The chat button in the call's controls hides it, giving the video the whole window, and Tala remembers your choice for the next call.

While the chat is hidden, new messages in that conversation appear as popups, and the chat button shows how many are unread.

## Your background

The **Background** button beside the camera button lets you choose what's behind you, in what others see and in your own preview:

- **None**, the camera as it is.
- **Blur**, which blurs everything behind you.
- One of Tala's pictures: Sky, Wall, Hills, Leaves or Lights.
- **Add a picture…** for one of your own: a JPEG, PNG, WebP, GIF or BMP. Tala keeps a copy, so moving or deleting the original doesn't matter, and **Change picture…** swaps it. A picture is cropped to fit the camera's shape, from the middle.

Tala finds you in each frame on your own computer, so it works the same with or without the High Performance Backend, and nothing extra goes to the server. Tala remembers your choice for the next call. It uses some processor time while it's on (about half of one core on a recent desktop), and it's off while your camera is. Pictures need Tala 0.9.0 or newer.

Your own preview is mirrored, as a mirror would be, so any writing in a picture reads backwards to you. Others see it the right way round.

## Sharing your screen

The screen share button in the call's controls opens your desktop's own picker, where you choose a whole screen or a single window. Cancel it and nothing is shared.

While you share, a bar above the call says so, with **Stop sharing**. Your shared screen also shows in the call, as the others see it, so you can follow along while you present. If you share the whole screen while Tala is in view, that picture shows itself inside itself; sharing a single window avoids it. Closing a window you're sharing stops the share too.

When someone else shares their screen, it takes the main space, uncropped, with everyone's video in a row below it. Seeing other people's screens needs Tala 0.5.1 or newer, and sharing your own needs 0.6.0.

Sharing has been tried on GNOME under Wayland. Other desktops should work if they provide the screen-sharing portal, but haven't been tried.

## Servers with and without the High Performance Backend

Tala uses whichever your server has set up. With Talk's [High Performance Backend](https://nextcloud-talk.readthedocs.io/en/latest/quick-install/), a media server carries the call.

Without it, everyone connects directly to everyone else. That suits small calls: each extra person adds to what your computer and connection have to send, so a large call can struggle. Direct connections may also fail between some networks unless your server has a TURN server set up, which your administrator can add.

Calls in conversations hosted on another server still need the High Performance Backend.

## Incoming calls

![An incoming call with Accept and Decline](https://raw.githubusercontent.com/wiki/kz6fittycent/tala/images/incoming-call.png)

While Tala is running, including from the tray, an incoming call rings and shows **Accept** and **Decline**. If the window is hidden, it opens for the call. On Wayland, the desktop may not let it come to the front, so look for the popup too.
