# Roadmap

A four-week plan for a first game. It assumes AI coding tools do much of the engineering, including Devin if my indie-credits application is approved. I keep art direction and game feel. Nothing here is done yet.

## Week 1: one throw works

- One ink-wash night village: a few houses, chimneys, a moon, mist
- First-person view from the sleigh seat, with reindeer heads and antlers in front; the lead reindeer's nose is vermilion
- Arcade sleigh flight: pitch and bank, no crashing
- Hold to fold a plane, release to throw; the plane inherits the sleigh's velocity and glides with lift, drag and gravity
- A chimney takes the gift and prints a seal; restart and a simple score

## Week 2: weather and look

- Wind field that changes with altitude and time, shown as ink-stroke streaks
- Rain: wetness on the plane, less lift, nose droop, squalls that push it sideways
- Stockings and lit windows as extra targets, with clear hit, near-miss and miss feedback
- Paper texture, brush-stroke snow and rain, wet fog, vignette (nothing on the "lens")
- Sound, a quiet title card, touch controls

## Week 3: depth and testing

- A night of calm, then wind, then wind and rain; limited gifts; dawn ends the run
- Combo scoring for several houses in one gust window
- Playtest tooling: scripted flights and throws under fixed weather seeds, with video and a report of hit rate, unreachable targets and frame time

## Week 4: release

- Automatic web builds to itch.io
- Performance pass: 60 fps on a GPU, playable on mid-range phones
- A 30-second build-in-public clip for X, tagging @devinai

## Where I want Devin's help

1. Shaders and rendering
2. Performance
3. Bug fixing and QA (playtest bot with video)
4. Automated testing (seeded wind and rain throws)
5. Build and release
