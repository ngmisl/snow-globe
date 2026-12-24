# Snow Globe

A sendable Three.js snow globe with its own music. Inside the glass: a log cabin with lamplit rooms, a decorated spruce, a snowman and a street lamp in fresh snow. Outside: an alpine valley under the northern lights, with the globe resting on a slice of trunk inside a wreath of cut pine.

Open `index.html` in a browser, or visit the GitHub Pages site:
https://ngmisl.github.io/snow-globe/

Or on Nostr, as an nsite:
https://5ajzu6nsms5bbbpy43984z8vn2222xfzjmy9equ070yj27aa5vsnow-globe.nsite.lol/

- Drag to turn, with inertia; scroll or pinch to lean in
- Tap the globe, press Space or use **Shake it** for a flurry
- **Morning** / **Nightfall** lighting
- **Music** starts with your first tap or key press (browsers don't allow it sooner) and remembers if you turn it off
- **Personalize** the greeting and sign-off, then **Copy link** and send it: whoever opens it sees your words. They travel after the `#` in the link, so they never reach a server

Single self-contained HTML file, no build step, no network requests.

## Music

A medley of just under four minutes for music box, harp and strings, synthesised live with the Web Audio API and looped:

1. *Snowfall*, a small waltz written for this globe
2. *Silent Night* (Franz Xaver Gruber, 1818)
3. *Greensleeves / What Child Is This* (traditional)

The notes are plain text in `createMusic()`, one string per bar: `"G2 D3 B3 F#4|D5:1 B5:1.5 A5:.5"` is the chord, then the melody as `pitch:beats`.

## How it looks the way it does

- The glass is drawn as an optical pass: it magnifies the scene, folds it back at the rim, splits colour slightly and carries reflections and frost
- Light is computed in HDR, then bloomed and graded; window light falls on the snow pane by pane
- The trees are real needles, instanced; everything static is merged to keep draw calls low
- Resolution drops automatically if the device can't hold its frame rate, and `prefers-reduced-motion` is respected

## Credit

Made with ❤️ by [aunova](https://aunova.net).

Inspired by this Instagram reel: https://www.instagram.com/reel/DhQPyrSBIjr/

Embedded in the page: [Three.js](https://threejs.org) (MIT), and the typefaces [Pinyon Script](https://fonts.google.com/specimen/Pinyon+Script) and [Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond) (SIL Open Font License 1.1).

## Licence

MITNC-1.0. See [LICENSE](LICENSE).
