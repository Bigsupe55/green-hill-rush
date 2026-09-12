# Green Hill Rush

A Sonic-themed browser racer: outrun five rivals through Green Hill Zone. Play it on the
GitHub Pages link in the repo sidebar.

[![topics](https://img.shields.io/badge/built%20with-vanilla%20JS-f7df1e)](index.html)

## What it is

One `index.html` file, about 1,400 lines. No dependencies, no build step, no bundler,
nothing to install. Open the file and it runs.

- **Canvas rendering** with a `requestAnimationFrame` game loop
- **Web Audio API** for music and effects, synthesized in-browser rather than shipping
  audio files
- **Five rival racers** with their own pacing, plus rings, speed boosts, and lap tracking
- **`localStorage` high scores**, so your best run survives a reload

Everything lives in one file on purpose. It made the whole thing sendable as a single
link, and there is something clarifying about a game with no import graph.

## Running it locally

```bash
open index.html
```

That is the entire process. There is no server, no `npm install`, and no configuration.

## A note on the source material

This is a non-commercial fan project, made once as a birthday gift, adapted from an
earlier "Neon Road Rage" racer of mine. Sonic the Hedgehog and Green Hill Zone are the
property of Sega. No assets from any Sega game are used here: the visuals are drawn to
canvas and the audio is synthesized at runtime.
