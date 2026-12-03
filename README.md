# Ink Sleigh Post / 墨橇夜递

A first-person Christmas Eve throwing game in the browser, painted as a moving Chinese ink-wash scroll.

You are Santa, sitting in the sleigh. The reindeer's heads and antlers fill the lower part of your view. You steer the sleigh over a sleeping mountain village, then fold a gift into a paper plane and throw it at a chimney. Wind and rain push the plane around. The harder the weather, the harder the throw.

> The repository was first published as *Paper Plane Surf*. The design has been rewritten twice since then. The GitHub URL is unchanged on purpose.

## How it plays

- **Fly the sleigh.** Mouse or touch drag sets pitch and bank. It is arcade flight: the sleigh cannot crash and pulls up on its own before terrain. How you hold the sleigh when you throw matters: the plane inherits the sleigh's speed, heading and bank.
- **Throw.** Hold to fold a gift into a paper plane and show a short aim hint. Release to throw. The hint only draws the first part of the path, so the wind decides the rest.
- **Wind.** Wind changes with altitude and over time. You can see it as drifting ink-stroke streaks and read it in the way the reindeer's breath and the scarf move. A gust can push a plane past a roof or lift it over one.
- **Rain.** Rain soaks the paper. A wet plane is heavier, loses lift and its nose droops, so rain shortens the glide. Rain also comes in squalls that shove the plane sideways.
- **Targets.** A chimney is worth the most: the gift drops inside and a vermilion seal stamp appears on the roof. A stocking under the eaves and a lit window (left as bare paper) are worth less. A plane that lands in snow is a miss.
- **A night.** You have a limited number of gifts. Calm snow first, then wind, then wind and rain together. Dawn ends the run. Score is accurate deliveries, with a combo for several houses in one gust window.

## The three-second hook

You look over the heads of the reindeer at a sleeping ink-wash village under a pale moon. The lead reindeer's nose is the only colour on screen, a vermilion disc like a painter's seal, and it pulses once. A brush stroke in your hand folds itself into a paper plane. You flick it. It glides through streaks of rain, a gust bends it, and it drops into a chimney. A small red seal appears on the roof.

## Why this game

Most browser flight games are the same: hold to climb, avoid things. This one is a throwing puzzle with readable glide physics and a clear way to fail (wind, rain). Santa's night delivery is a Western story. Painting it in the ink-wash style gives it a look people will recognise at once and rarely see in a game. The red nose doubles as a seal stamp, so the only colour in the picture always tells you where to look.

It is also a good test for a GPU. The look depends on full-screen shader work: ink edge detection, paper texture, wet-in-wet fog, and thousands of brush-stroke rain and snow particles. On a CPU with software rendering it should run as a slideshow. On a GPU it should run at 60 fps. That difference is easy to see and easy to test.

## Visual style

The look follows an ink-wash brief I wrote earlier for a different flying toy: rice paper, five ink tones, and a single vermilion accent.

- **Ground:** warm rice-paper white (about `#efe8d8`) with a faint paper-fibre texture over the whole frame.
- **Ink:** five tones only, from scorched black to a clear wash. Distant mountains fade to almost blank paper. Near roofs and the reindeer are dark, with uneven brush outlines, dry-brush gaps and light texture strokes.
- **Night:** a pale moon, a darker wash at the top of the sky, mist as wet-in-wet ink blooms. Snow is bare paper plus short light-ink flakes. Rain is thin vertical brush strokes. Windows are left blank, not yellow.
- **Colour:** vermilion only: the lead reindeer's nose, the delivery seal, and rarely a gift knot. No candy red, no pine green, no shine.
- **Rule:** no rain, ink or snow stuck to the screen or "lens". Weather lives in the world only.

## Stack

- Three.js + TypeScript (Vite)
- Custom ink-wash post-process (edge lines, paper, bleed, vignette) and instanced brush-stroke particles
- A small flight model for the plane: launch velocity from the sleigh, lift, drag, gravity, a wind field, and a wetness value from rain
- Web first (itch.io / static hosting)

## Status

**Pre-prototype. There is no playable build in this repository yet.** This is my first game. I'm a solo creative coder: I make videos, animations and images with code, and I build my own tools with AI coding assistants. There are no wishlists, downloads or revenue. Everything above is a design, not a description of finished work.

## What I'd like Devin to work on

See [ROADMAP.md](ROADMAP.md). I've picked a short list on purpose:

- **Shaders and rendering:** the ink-wash post-process, wet fog, brush-stroke rain and snow, built to run on a GPU.
- **Performance:** hold 60 fps on a T4 and keep a mid-range phone playable.
- **Bug fixing and QA:** have a playtest bot fly and throw, record video, and report overshoots, unreachable targets and visual glitches.
- **Automated testing:** scripted throws under fixed wind and rain seeds, so the physics can be tested and tuned.
- **Build and release:** automatic web builds to itch.io.

I'll keep game feel, art direction and the final say on what is fun for myself. I plan to share build-in-public clips on X, tagging @devinai.
