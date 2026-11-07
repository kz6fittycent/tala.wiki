# Calls

Start a call from the button in a conversation's header, or join one already running with **Join call**. During a call you can turn your microphone and camera on and off, and hang up.

While you wait for an answer you hear a ringing tone, for up to a minute. The other person's video fills the space beside the chat, cropped to fit, and your own camera sits above the chat. With more people, everyone shares that space evenly.

Your camera can take several seconds to start, depending on the camera. The call doesn't wait for it: the other side rings straight away, and your video follows once the camera is ready.

## Chat during a call

The conversation's chat sits beside the video, under your own camera, so you can share a link or a file without leaving the call. In a narrow window it goes under the video instead. The chat button in the call's controls hides it, giving the video the whole window, and Tala remembers your choice for the next call.

While the chat is hidden, new messages in that conversation appear as popups.

## Servers with and without the High Performance Backend

Tala uses whichever your server has set up. With Talk's [High Performance Backend](https://nextcloud-talk.readthedocs.io/en/latest/quick-install/), a media server carries the call.

Without it, everyone connects directly to everyone else. That suits small calls: each extra person adds to what your computer and connection have to send, so a large call can struggle. Direct connections may also fail between some networks unless your server has a TURN server set up, which your administrator can add.

Calls in conversations hosted on another server still need the High Performance Backend.

## Incoming calls

![An incoming call with Accept and Decline](https://raw.githubusercontent.com/wiki/kz6fittycent/tala/images/incoming-call.png)

While Tala is running, including from the tray, an incoming call rings and shows **Accept** and **Decline**. If the window is hidden, it opens for the call. On Wayland, the desktop may not let it come to the front, so look for the popup too.

## Not included

Screen sharing and call backgrounds aren't part of Tala.
