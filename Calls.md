# Calls

Start a call from the button in a conversation's header, or join one already running with **Join call**. During a call you can turn your microphone and camera on and off, switch noise cancellation, change the view, and hang up.

While you wait for an answer you hear a ringing tone, for up to a minute. The other person's video fills the space beside the chat, cropped to fit, and your own camera sits above the chat. With more people, they share that space as your view says (see Views below).

Tala asks your camera for 1080p at up to 60 frames a second (since 0.9.2); a camera that can't do that sends the nearest it can. Your camera can take several seconds to start, depending on the camera. The call doesn't wait for it: the other side rings straight away, and your video follows once the camera is ready.

## Views

![Speaker view with the View menu open: Speaker, Grid, the choices for a shared screen, and Hide my own video](https://raw.githubusercontent.com/wiki/kz6fittycent/tala/images/call-speaker.png)

The **View** button in the call's controls changes what you see. Tala remembers your choices for the next call.

- **Grid** shows everyone the same size, with a frame around whoever is speaking.
- **Speaker** shows whoever is speaking large, with everyone else in a row below. It waits until they've been quiet for a moment before moving on, so it doesn't jump at every cough. To keep one person large, click them in the row; a pin shows on their name. Click them again to go back to following whoever speaks.
- While someone shares their screen: **People below the screen**, **People beside the screen** (in a column on the right), or **Screen only**.
- **Hide my own video** takes your own camera off your screen, so you look at the others rather than yourself. Others still see you; turn your camera off for that.

Everyone's name shows at the top of their video. With only one other person in the call, Speaker and Grid look the same. Views need Tala 0.10.0 or newer, and Tala shows other people speaking in the web client too.

## Chat during a call

![A call in grid view with three people, the one speaking framed, and the chat beside them under your own camera](https://raw.githubusercontent.com/wiki/kz6fittycent/tala/images/call-grid.png)

The conversation's chat sits beside the video, under your own camera, so you can share a link or a file without leaving the call. In a narrow window it goes under the video instead. The chat button in the call's controls hides it, giving the video the whole window, and Tala remembers your choice for the next call.

While the chat is hidden, new messages in that conversation appear as popups, and the chat button shows how many are unread.

## Noise cancellation

![The call's controls with noise cancellation on, and the chat button showing two unread messages](https://raw.githubusercontent.com/wiki/kz6fittycent/tala/images/call-noise.png)

The button beside the microphone button turns noise cancellation on and off. It takes background noise out of your microphone before it goes to the call: typing, fans, a dog barking, other people talking further away. Your voice comes through as it was.

It runs on your own computer, using [RNNoise](https://gitlab.xiph.org/xiph/rnnoise), and costs very little: about 1% of one core. It delays your voice by about 20 milliseconds. Tala remembers your choice for the next call. It's off until you turn it on, and it needs Tala 0.9.2 or newer.

Turn it off if you're playing music to the call: it treats music much as it treats noise.

## Your background

![The Background dialog with the Hills picture chosen and Touch up appearance switched on](https://raw.githubusercontent.com/wiki/kz6fittycent/tala/images/call-background.png)

The **Background and touch up** button beside the camera button lets you choose what's behind you, in what others see and in your own preview:

- **None**, the camera as it is.
- **Blur**, which blurs everything behind you.
- One of Tala's pictures: Sky, Wall, Hills, Leaves or Lights.
- **Add a picture…** for one of your own: a JPEG, PNG, WebP, GIF or BMP. Tala keeps a copy, so moving or deleting the original doesn't matter, and **Change picture…** swaps it. A picture is cropped to fit the camera's shape, from the middle.

Tala finds you in each frame on your own computer, so it works the same with or without the High Performance Backend, and nothing extra goes to the server. Tala remembers your choice for the next call. It's off while your camera is. Since 0.9.2 Tala asks your camera for 1080p at up to 60 frames a second. Since 0.10.0, if your computer has a graphics card or graphics built into its processor, Tala does most of the work there: about a third of one processor core at 1080p and 60 frames a second, whichever background you choose. Without one, or if the graphics driver doesn't give the same picture, the processor does it all: about one and three quarter cores of a recent desktop for a blur at 1080p and 60 frames a second, about half that at 30. Tala checks each time and switches by itself. Pictures need Tala 0.9.0 or newer.

Your own preview is mirrored, as a mirror would be, so any writing in a picture reads backwards to you. Others see it the right way round.

## Touch up appearance

Under the backgrounds (in the picture above), **Touch up appearance** softens fine detail on your skin, like the setting of the same name in other video apps. The slider sets how much; it takes effect when you let go, so you can watch your own preview while you choose. Eyes, eyebrows, hair and glasses stay sharp, and your background is left alone unless you've chosen one.

Like backgrounds, it's done on your own computer and is off while your camera is. With graphics doing the work, it adds next to nothing. On the processor alone it uses a little less than a background, and the two together take about two and a quarter cores at 1080p and 60 frames a second. Tala remembers it for the next call. It needs Tala 0.9.2 or newer.

## Sharing your screen

![Sharing a slide, with the bar saying so and everyone's video in a column beside it](https://raw.githubusercontent.com/wiki/kz6fittycent/tala/images/call-screen.png)

The screen share button in the call's controls opens your desktop's own picker, where you choose a whole screen or a single window. Cancel it and nothing is shared.

While you share, a bar above the call says so, with **Stop sharing**. Your shared screen also shows in the call, as the others see it, so you can follow along while you present. If you share the whole screen while Tala is in view, that picture shows itself inside itself; sharing a single window avoids it. Closing a window you're sharing stops the share too.

When someone else shares their screen, it takes the main space, uncropped, with everyone's video in a row below it, or beside it or hidden, as you chose under **View**. With people beside the screen, your own video heads their column. Seeing other people's screens needs Tala 0.5.1 or newer, and sharing your own needs 0.6.0.

Sharing has been tried on GNOME under Wayland. Other desktops should work if they provide the screen-sharing portal, but haven't been tried.

## Servers with and without the High Performance Backend

Tala uses whichever your server has set up. With Talk's [High Performance Backend](https://nextcloud-talk.readthedocs.io/en/latest/quick-install/), a media server carries the call.

Without it, everyone connects directly to everyone else. That suits small calls: each extra person adds to what your computer and connection have to send, so a large call can struggle. Direct connections may also fail between some networks unless your server has a TURN server set up, which your administrator can add.

Calls in conversations hosted on another server still need the High Performance Backend.

## Incoming calls

![An incoming call with Accept and Decline](https://raw.githubusercontent.com/wiki/kz6fittycent/tala/images/incoming-call.png)

While Tala is running, including from the tray, an incoming call rings and shows **Accept** and **Decline**. If the window is hidden, it opens for the call. On Wayland, the desktop may not let it come to the front, so look for the popup too.
