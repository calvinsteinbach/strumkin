# Strumkin

A cute tuner for guitar and ukulele. The little instrument on screen *is* the needle: it leans left when your string is flat, leans right when it's sharp, and cheers when you're in tune. Play some music and it dances along.

**[Try it in your browser](https://calvinsteinbach.github.io/strumkin/)**. On an iPhone, open it in Safari, tap Share, then "Add to Home Screen".

| Tune | Dance |
| --- | --- |
| <img src="docs/tune.png" width="280" alt="Guitar character in tuning mode"> | <img src="docs/dance.png" width="280" alt="Ukulele character dancing"> |

## Features

- Two characters: guitar and ukulele
- Automatic string detection, or tap a string to hear its reference tone and lock onto it
- Guitar tunings: standard, drop D, half step down
- Ukulele tunings: standard (high G), low G, baritone
- Dance mode that reacts to each strum, with a demo song if you have no instrument at hand
- Audio is analysed on the device; nothing is recorded or uploaded

The interface is in German on German devices and in English everywhere else, including the note names (German H = English B). Add `#de` or `#en` to the address to force a language.

## Run it

The app lives in `index.html`, with no build step or dependencies. `manifest.webmanifest` and `sw.js` make it installable and let it run offline. The bundled fonts, Figtree and Grandstander, are under the SIL Open Font License.

```sh
python3 -m http.server 8000
```

Open <http://localhost:8000>. Browsers only allow microphone access on `localhost` or over HTTPS, so testing on a phone needs an HTTPS address.

## Status

Working web prototype. It has been tested with synthetic audio, not yet with real instruments or on an iPhone. The goal is a native iPhone app.
