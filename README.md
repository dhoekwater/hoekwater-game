# The Game

The game/ folder is the whole game. There are 9 files that
have to stay together in the same folder.
 - index.html				link/point at this for the game
 - index.js				loader
 - index.wasm				the game engine
 - index.pck				game data
 - index.audio.worklet.js		idrk
 - index.audio.position.worklet.js	idrk
 - index.png				idrk
 - index.icon.png			idrk
 - index.apple-touch-icon.png		idrk

You can rename the game folder itself to whatever just don't rename the files inside.

To put it on a website just upload the whole folder into the site so it ends up at
something like: yourwebroot/game/

Go to hoekwater.com/game/ - and it should be there.

If you want to test it out locally just cd into the game/ dir and start a local webserver with
`python3 -m http.server 8080`
and you can check it out at localhost:8080
