<p align="center">
  <img src="assets/logo.png" width="96" alt="ura raytracer">
</p>

<h1 align="center">ura raytracer</h1>

<p align="center">
  light through a dark room · samples gather · a night panel in SDL2
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ura-0.0.1-2F74E8" alt="ura 0.0.1">
  <img src="https://img.shields.io/badge/deps-core%20%7C%20graphics-555" alt="deps">
  <img src="https://img.shields.io/badge/link-SDL2%20%2B%20libm-555" alt="link">
</p>

<p align="center">
  <video src="assets/demo.mp4" width="480" autoplay muted loop playsinline>
    <img src="assets/demo.gif" width="480" alt="path-traced room with rolling balls">
  </video>
</p>

```
┌──────────────────────────────────────┐
│  each frame adds one more sample.    │
│  noise falls. the room wakes.        │
│  Pool::new + @run bands the rows. │
└──────────────────────────────────────┘
```

## Run

```
ura install
ura main.ura
./main
```

Needs `libsdl2` on the machine (`apt install libsdl2-dev` / `brew install sdl2`).

## Keys

| key | action |
|---|---|
| arrows / page up·down | move the camera |
| `R` | reset samples |
| `Esc` | leave |

## What it shows

- `@/graphics` `Window` + `Promise` open
- `@heap` arena for pixel / accumulation buffers
- `Pool::new` + `@run` — one band per worker, `wait()` per frame
- `Array.reserve` · `Range` · flat `Vec3` math
- progressive path tracing (one sample per frame)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/render-dark.svg">
  <img src="assets/render-light.svg" alt="rays bounce through the cornell-style room into the pixel buffer">
</picture>

Demo clip is `assets/demo.mp4`.

## Stack

- [uranest/ura](https://github.com/uranest/ura)
- [uranest/core](https://github.com/uranest/core)
- [uranest/graphics](https://github.com/uranest/graphics)
- [uranest.github.io/website](https://uranest.github.io/website)
- [github.com/uranest](https://github.com/uranest)
