<p align="center">
  <img src="starlore-og.jpg" alt="Starlore — a hand-gesture webcam game" width="100%">
</p>

<h1 align="center">Starlore · 星语秘境</h1>

<p align="center">
  <b>Play with your hands. No controller, no headset, no install.</b><br>
  A hand-gesture puzzle game in the browser, built with Three.js + MediaPipe.<br>
  My first AI-assisted game.
</p>

<p align="center">
  <a href="https://wendygreat.github.io/starlore/"><b>▶ Play in your browser</b></a>
  &nbsp;·&nbsp;
  <a href="https://wendygreat.itch.io/starlore">itch.io page</a>
  &nbsp;·&nbsp;
  <a href="https://abc123.ct.ws/starlore/">Mirror</a>
  &nbsp;·&nbsp;
  <a href="https://wendy.is-great.net/?p=24">Dev log (EN)</a>
  &nbsp;·&nbsp;
  <a href="https://wendy.is-great.net/?p=21">开发日志（中文）</a>
</p>

<p align="center">
  <sub>Same build on every mirror — pick whichever loads fastest where you are:<br>
  GitHub Pages · itch.io · InfinityFree mirror</sub>
</p>

<p align="center">
  <img src="screenshot-menu.png" alt="Starlore title screen" width="49%">
  <img src="screenshot-gameplay.png" alt="Collecting starlight with a pinch" width="49%">
</p>

---

## What is this

Starlore is a small fantasy game you play with your bare hands. Your webcam tracks your hand,
a glowing ring follows your fingertip, and you gather starlight by **pinching** — the same motion
as picking something up in real life. No controller, no VR headset, no download: one web page,
one camera, and your hand.

It runs entirely on your device. The camera feed never leaves the browser.

## Six realms

<p align="center">
  <img src="screenshot-realms.png" alt="Six realms" width="100%">
</p>

| # | Realm | Mode | What happens |
| --- | --- | --- | --- |
| 01 | **Firefly Awakening** | Collect · Intro | The forest at night, fireflies drifting. Learn the ring, learn the pinch. |
| 02 | **Deepsea Colonnade** | Collect · Chase | Stars drift and dodge behind columns; your hand has to follow. |
| 03 | **Cloudlight Terrace** | Collect · Twin chase | Two lights move out of phase — pick the one inside your ring. |
| 04 | **Moonlit Altar** | Puzzle · Sequence | Collect in the right order; the altar remembers what you took first. |
| 05 | **Duskfall Ruins** | Defend · Waves | Stars arrive in waves; let too many slip and the sky dims. |
| 06 | **Astral Temple** | Defend · Elite | Everything at once, faster. The last stretch of sky. |

Each realm has its own sky, fog and palette — fireflies, deep water, cloud light, moonlight,
dusk, aurora.

## How to play

| Step | What to do |
| --- | --- |
| 1 | Open the demo in **Chrome / Edge** (desktop) and allow camera access |
| 2 | Hold your hand in front of the camera until the green skeleton appears |
| 3 | Move the glowing ring over a star, then **pinch** (or make a loose fist) to collect it |
| 4 | Only what sits inside the **inner ring** can be taken — line it up first |
| 5 | Mouse mode is always there if you just want to look around |

Hand too small, too far, or the light is dim? Open **Settings** and raise `Trigger` sensitivity,
or turn on **Hover auto-collect** (hold the ring on a target for 0.75 s and it is picked up for you).

## Why it counts as a movement break

Every level asks you to move your whole arm through space — reach, sweep, hold steady — and to
open and close your hand again and again. It is a light, low-impact break for people who sit at a
desk, not a workout and not a treatment. Play standing if you can, take a rest when your wrist or
shoulder feels tired, and ask a doctor first if you have an old injury.

## Tech

- **Three.js** — rendering, bloom, particle fields
- **MediaPipe Tasks Vision (HandLandmarker)** — 21 hand landmarks per frame, on-device
- **No build step** — one HTML file plus a hand model, works from any static host
- The 10 MB hand model loads **on demand** (with a progress readout), so the page opens in seconds
- Camera requires a **secure context**: `https://` or `localhost`

## Run it locally

```bash
# any static server works
python -m http.server 8080
# then open http://localhost:8080/index.html
```

`hand_model.js` (the 9.9 MB hand landmark model, base64) must sit **next to** `index.html`.

## Short description (ready to copy)

> **Starlore** — a fantasy game you play with your bare hands. Your webcam tracks your hand, a
> glowing ring follows your fingertip, and you gather starlight by pinching. Six hand-painted
> realms, no controller, no headset, no install — just open the page and wave.

Keywords: hand gesture game · webcam game · play with your hands · no controller · no headset ·
browser game · Three.js · MediaPipe · motion control · arm movement break · desk stretch game

## Support

If it made you smile, you can <a href="https://www.paypal.com/ncp/payment/XP5Q29CNLN2M6">buy me a coffee</a>. ☕

## License

Personal project, shared for fun and learning. Please keep the credit line if you fork it.
