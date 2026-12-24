<p align="center">
  <img src="assets/logo.png" width="96" alt="ura raytracer">
</p>

<h1 align="center">ura raytracer</h1>

<p align="center">
  a path-traced room · glass, mirror, rolling balls · live in an SDL2 window
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ura-0.0.1-2F74E8" alt="ura 0.0.1">
  <img src="https://img.shields.io/badge/deps-core%20%7C%20graphics%20%7C%20cstd-555" alt="deps">
  <img src="https://img.shields.io/badge/link-SDL2%20%2B%20libm%20%2B%20pthread-555" alt="link">
</p>

<p align="center">
  <img src="assets/demo.gif" width="480" alt="path-traced room with rolling balls">
</p>

```
┌──────────────────────────────────────┐
│  balls roll. the buffer clears.      │
│  8 samples per pixel, every frame.   │
│  workers pull rows off one counter.  │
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
| `R` | reset the camera |
| `Esc` | leave |

## What it shows

- `@/graphics` `Window` + `Promise` open
- `@heap` arena for pixel / accumulation buffers
- `Pool::new` + `@run` — one job per CPU (up to 64), rows handed out by a `Mutex` counter, `wait()` after each sample
- `Array.reserve` · `Range` · `Vec3` operators (`+ - * / +=`)
- path tracing: diffuse, mirror and glass, up to 5 bounces, 8 samples per pixel per frame

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/render-dark.svg">
  <img src="assets/render-light.svg" alt="scene and camera feed trace(); main.ura shows it in an SDL window, record.ura writes PPM frames">
</picture>

Demo clip is `assets/demo.mp4`.

## Built with

| Tool | Used for |
|---|---|
| [Ura](https://github.com/uranest/ura) | the compiler |
| [core](https://github.com/uranest/core) | Ura standard library: Array, Range, String, Heap, Pool, Mutex, io |
| [graphics](https://github.com/uranest/graphics) | window, color and events over SDL2 |
| [cstd](https://github.com/uranest/cstd) | C standard library bindings: math and `clock_gettime` |
| [SDL2](https://github.com/libsdl-org/SDL) | the window, keys and pixels under graphics |

More about Ura: [uranest.github.io/website](https://uranest.github.io/website)
