# Raytracer

A small path tracer in Ura: glass, mirrors, soft shadows, SDL2 window.

<p align="center">
  <img src="assets/logo.png" width="96" alt="ura raytracer">
</p>

<p align="center">
  <img src="assets/demo.gif" width="480" alt="path-traced room converging over samples">
</p>

```
  camera ──▶ rays ──▶ scene
                         │
                         ▼
                    accumulate samples
                         │
                         ▼
                    SDL2 Window
```

<p align="center">
  <img src="assets/render-light.svg" width="480" alt="rays into the pixel buffer">
</p>

## Run

```
ura install
ura main.ura
./main
```

Needs SDL2 (`apt install libsdl2-dev` / `brew install sdl2`).

## Keys

| Key | Action |
|---|---|
| arrows / page up·down | move camera |
| `R` | reset samples |
| `Esc` | quit |

## Demo video

Same frames: `assets/demo.mp4`.

## Depends on

`@/core` · `@/math` · `@/posix` · `@/graphics` · `@/cstd`

## See also

- [uranest/graphics](https://github.com/uranest/graphics)
