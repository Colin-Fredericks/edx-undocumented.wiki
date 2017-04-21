On each page with a video, there is a div with the class "video". This holds many other tags, and eventually an iframe that delivers the video itself.

The video div has a data attribute, "data-video-player-state". This stores a LOT. One of the things is a full set of controls for the player. Here's how to get at them.

First, make sure the video player is loaded and ready. You'll probably need to poll for it; our code does it every 200ms by setting `state = thisVid.data('video-player-state')` and seeing if `typeof state.videoPlayer !== 'undefined'`. Once that's true, we also need to look to see if `state.videoPlayer.player.getPlayerState() !== 'undefined'`, and if that's ready, you're good to go.

You can get, among other things:

* The time is: `state.videoPlayer.currentTime`
* A play function: `state.videoPlayer.play()`
* A pause function: `state.videoPlayer.pause()`
* A seek function: `state.videoPlayer.player.seekTo(time)`
* Whether the video is playing: `state.videoPlayer.isPlaying()`

You can see this at work in the [pop-up video links](https://github.com/Colin-Fredericks/hx-js#video-links) and [pop-up problems](https://github.com/Colin-Fredericks/hx-js#pop-up-assessments) used in [hx-js](https://github.com/Colin-Fredericks/hx-js).