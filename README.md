# bouquet 💐

**Live:** https://vivekpatel51.github.io/bouquet/ (add a message with `?msg=Happy%20birthday`)

An animated 3D bouquet drawn in glowing points and lines: three Stargazer-style lilies, two Phalaenopsis orchid sprays, three chrysanthemums, four spray roses, baby's breath, silver-dollar eucalyptus and leatherleaf fern, tied with a ribbon in kraft paper.

The art style comes from [Kenzamn/lily](https://github.com/Kenzamn/lily) (`lily.html`). Its `petalSurface()`, `frame(center, axis)`, seeded randomness, hair fibres and connecting lines are reused and extended here. Rendering uses three.js, the intro is a GSAP timeline, and there is no build step.

![desktop](docs/screenshots/desktop.png)

| Phone (390×844) | Phone landscape |
|---|---|
| <img src="docs/screenshots/phone.png" width="260"> | <img src="docs/screenshots/phone-landscape.png" width="420"> |

## Run locally

From this folder:

```sh
npx serve .
```

Then open the URL it prints (usually http://localhost:3000). Any static file server works. Opening `index.html` straight from disk won't work, because ES-module import maps need http.

### URL options

| Param | Effect |
|---|---|
| `?msg=Happy%20birthday` | Shows a message that fades in at the end. It is cleaned first: control and bidi characters and `< >` are removed, it is capped at 160 characters, and it is inserted with `textContent`. If empty, nothing is shown. |
| `?q=high\|med\|low` | Forces a quality tier. By default this is picked automatically: phones get `med`, and weak GPUs or low-memory phones get `low`. |
| `?debug` | Shows a lil-gui tuning panel (bloom, wind, hair, brightness, orbit, replay) and an fps readout. It is never loaded without this flag. |
| `?still` | Skips to the finished bouquet and freezes the camera. Used for `og-image.png`. |
| `?zoom=0.56&ty=1.3` | Camera framing for stills. |
| `?solo=lily\|orchid\|mum\|rose\|breath\|green` | Renders a single flower type. Add `&anim=1` to loop its bloom. |

### Flower test pages

`tests/` has one page per generator (`tests/lily.html`, `tests/orchid.html`, …). Each loops closed → open → closed, so you can check the unfurl in isolation.

## Music

The whole album plays: C418, *Minecraft – Volume Alpha* (24 tracks). The page opens on a **tap to open 💐** screen, because phones block autoplay. That tap starts the bloom and the music together, fading in from silence.

**Playlist**
- **Order:** by default it starts on Mice on Venus, continues through the album in track order and loops.
- **Source:** the player reads `music/playlist.json`, so no song details are hard-coded.

**Controls** (a glass pill at the bottom, every button 44 px)
- **Buttons:** ⏮ ⏯ ⏭, 🔀 shuffle, 🔁 repeat-one, 🔇 mute and ♫ song list.
- **Shuffle:** plays every song once in a random order before any song repeats.
- **Keyboard:** Space plays or pauses, ← goes to the previous song, → to the next, and Esc closes the song list.
- **Fades:** songs crossfade over 2 s, and skipping fades over 0.5 s.
- **Title:** "Sweden — C418" fades in on each change, then dims.

**Song list** (opened with ♫)
- **Phone:** a bottom sheet about 60% of the screen tall. Swipe down or tap outside to close it.
- **Desktop:** a 320 px panel on the right.
- **Search:** filters by title and ignores accents, so "equin" finds Équinoxe.
- **Playing song:** highlighted with an animated equaliser. The list scrolls to it when opened.
- **Picking a song:** crossfades to it, and the playlist continues from there.
- **Scrolling:** the list scrolls on its own, without moving the page or the bouquet.

**Behind the scenes**
- **Two decks:** audio runs through two `<audio>` decks routed into Web Audio gain nodes. iOS ignores `audio.volume`, so the fades have to go through Web Audio.
- **Loading:** only the current song and the next one are fetched, never the whole album.
- **Errors:** a song that fails to load is skipped quietly.
- **Saved settings:** the last song, shuffle, repeat and mute are saved in `localStorage`. Playback still always waits for the tap.

**Files** are named `music/NN-slug.mp3`: 128 kbps MP3s from ffmpeg, keeping the title, artist and track tags. Re-encode a track like this:

```sh
ffmpeg -i "<source>.mp3" -map 0:a -c:a libmp3lame -b:a 128k -map_metadata 0 -id3v2_version 3 music/18-sweden.mp3
```

Each `playlist.json` entry looks like `{ "n": 11, "title": "Mice on Venus", "artist": "C418", "file": "music/11-mice-on-venus.mp3", "duration": "4:41" }`, and the list is sorted by track number.

`?still` and `?solo=` skip the tap screen and the music.

## How it works

- **Generators.** Each flower type is a function `makeX(center, axis, seed, palette)` that appends point and line geometry to shared buffers:
  - `makeLily`: 6 recurved tepals using the original petal maths, with freckles, long stamens and rust anthers.
  - `makeOrchid`: an arching spray with 5–7 blooms that shrink toward the tip, plus 3 end buds. Each bloom has 3 sepals, 2 broad petals and a cupped magenta labellum.
  - `makeMum`: 170–290 quilled tube petals in a golden-angle spiral. They are incurved (football) or hooked (spider).
  - `makeRose`: about 20–26 cupped petals in a Fibonacci spiral, with an `open` amount for half-open roses.
  - `makeBreath`: an L-system (`X → F[+X][-X]FX | F[-X]F[+X]X`, `F → FF`) with hundreds of tiny floret clusters.
  - `makeEucalyptus` and `makeFern`: the greenery.
- **Bloom on the GPU.** Every vertex stores its open position, a mid-shape control point and a closed bud position. The vertex shader blends them along a quadratic Bézier, driven by each flower's bloom value, so petals unfurl on the GPU with no per-frame CPU work.
- **Arrangement.** Heads sit on a dome and are relaxed so they don't overlap. Lilies and orchids are at the back and top, mums and roses in the middle, and breath and greenery fill the gaps and the edge. Stems are curves that cross at a binding point.
- **Determinism.** `GLOBAL_SEED = 20261206` and each flower gets its own seed, so the bouquet is identical on every load. Shape and point sampling use separate random streams, so the shapes don't change between quality tiers.
- **Animation.** The intro is a GSAP timeline of about 8 s: stems draw upward, the wrap and ribbon draw in, greenery unfurls, flowers bloom back to front, and baby's breath sparkles last. After that it idles with layered-sine wind (a different phase per stem), points drifting off the petals, and a slow pulse on the bloom pass.
- **Rendering.** The whole bouquet is 4 draw calls (points, connection lines, hair lines, drifting motes) plus the `UnrealBloomPass` passes. That's about 18 GL calls per frame in total.
- **Controls.** OrbitControls: drag to rotate, pinch to zoom. The slow auto-orbit resumes 4 s after you let go. `touch-action:none` stops page scroll and bounce.

## Performance

| Tier | Points | DPR cap | Notes |
|---|---|---|---|
| high | about 420k | 2 | desktop |
| med | about 213k | 2 | phones (about 50%) |
| low | about 150k | 1.5 | weak GPU or low-memory phone |

If the frame rate stays under 30 fps for 3 s after the intro, the page lowers its render resolution, at most once per 3 s.

These numbers were measured with Playwright (headless Chromium, ANGLE/D3D11) on an RTX 4070 laptop, where all tiers hold at 60 fps (vsync-capped). The 30 fps target on a real mid-range phone has not been measured on hardware yet. Check it on a device with `?debug`.

## Deploy to GitHub Pages

```sh
git init && git add . && git commit -m "bouquet"
gh repo create bouquet --public --source=. --push
gh api -X POST repos/{owner}/bouquet/pages -f "source[branch]=main" -f "source[path]=/"
gh api repos/{owner}/bouquet/pages/builds/latest     # wait for "built"
```

The site is then at `https://<user>.github.io/bouquet/`. Update `og:url`, `og:image` and `twitter:image` in `index.html` to that absolute URL so the link shows a preview card in iMessage and SMS.

Versions are pinned through the import map on jsDelivr: `three@0.187.0`, `gsap@3.15.1` and `lil-gui@0.21.0` (debug only). `pmndrs/postprocessing` was reviewed but not used, because three's built-in `UnrealBloomPass` gave the soft halo this style needs with one less dependency.

## Credits

The petal geometry and point-and-line style are adapted from [Kenzamn/lily](https://github.com/Kenzamn/lily). The bloom-as-a-growth-value idea comes from [codeKonami/Procedural-Flower](https://github.com/codeKonami/Procedural-Flower). Built on [three.js](https://threejs.org) and [GSAP](https://gsap.com).
