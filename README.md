<p align="center">
  <img src="starlore-og.jpg" alt="Starlore — hand gesture webcam game" width="100%">
</p>

<h1 align="center">Starlore · 星语秘境</h1>

<p align="center">
  <b>Play with your hands. No controller, no headset, no install.</b><br>
  A hand-gesture webcam game built with Three.js + MediaPipe — my first AI-assisted game.
</p>

<p align="center">
  <a href="https://wendygreat.github.io/starlore/"><b>▶ Play the demo</b></a>
  &nbsp;·&nbsp;
  <a href="https://abc123.ct.ws/starlore/">Mirror (backup)</a>
</p>

---

## What is this

Starlore is a small fantasy puzzle game you play with your bare hands. Your webcam tracks
your hand, a glowing ring follows your fingertip, and you gather starlight by pinching —
the same motion as picking something up in real life.

Six hand-painted realms: **Firefly Awakening**, **Deepsea Colonnade**, **Cloudlight Terrace**,
**Moonlit Altar**, **Duskfall Ruins**, **Astral Temple**.

## How to play

| Step | What to do |
| --- | --- |
| 1 | Open the demo in **Chrome / Edge** and allow camera access |
| 2 | Hold your hand in front of the camera until the green skeleton appears |
| 3 | Move the glowing ring over a star, then **pinch** (or make a loose fist) to collect it |
| 4 | Circle the target with the **inner ring** — targets outside it cannot be taken |
| 5 | Mouse mode is always available if you just want to look around |

Hand too small / too far? Open **Settings** and raise `Trigger` sensitivity, or enable
**Hover auto-collect** (hold the ring on a target for 0.75s and it is picked up for you).

## Why it is "exercise"

Every level requires you to move your whole arm through space — reach, sweep, hold steady.
It is a light, low-impact movement break rather than a workout, and pinching / opening your
hand repeatedly is a gentle hand exercise. Play standing up if you can.

## Tech

- **Three.js** — rendering, bloom, particle fields
- **MediaPipe Tasks Vision (HandLandmarker)** — 21 hand landmarks per frame, on-device
- **No build step** — one HTML file plus a local hand model, works from a static host
- Camera requires a **secure context**: `https://` or `localhost`

## Run it locally

```bash
# any static server works
python -m http.server 8080
# then open http://localhost:8080/index.html
```

`hand_model.js` (the 9.9 MB hand landmark model, base64) must sit **next to** `index.html`.

## Support

If you enjoyed it, you can <a href="https://www.paypal.com/ncp/payment/XP5Q29CNLN2M6">buy me a coffee</a>. ☕

## License

Personal project, shared for fun and learning. Please keep the credit line if you fork it.
