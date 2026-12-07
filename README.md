# Code Lilies

A bouquet of flowers generated entirely from code. Every petal, stem and leaf is a cloud of thousands of coloured points drawn with raw WebGL. There are no libraries, no images and no build step. The faint grey threads behind the flowers are lines joining points that sit in the same horizontal band, like loom or string art.

Inspired by a "Who needs flowers? If u can code them!" reel.

## Features

- Six procedural flower types: lily, tulip, daisy, poppy, sunflower and rose
- Pick the type and colour of each flower separately
- Sliders for size, edge fuzz and thread density
- Toggle the wilted flower, the bud and the leaves
- Shuffle for a new random variation, Reset to start over
- Drag to rotate the bouquet in 3D
- Stream any song by pasting a Spotify or YouTube link (Customize, then Stream a song). It plays in the official player, so it is licensed. This audio is not included in saved videos
- To load a song for every visitor, put a YouTube link in `const DEFAULT_SONG = "";` near the top of the script in `index.html`. The player appears on load and starts on the visitor's first click, tap or key press, because browsers block sound until then
- Save the current view as a PNG
- Every image and video opens in a preview first, so you can download it or discard it
- Save a short looping video (3, 4 or 6 seconds) of the bouquet, either swaying gently or doing a full 360 degree spin, with an optional caption. The file is MP4 or WebM depending on the browser

## Run it

Open `index.html` in any modern browser. There is nothing to install.

## How it works

- `addFlower()` builds each bloom from layers of petals. Each petal is a curved centre line with a width profile, a cupped cross-section, a wavy edge, and colour that changes along its length.
- Randomness comes from a seeded generator, so a given seed always gives the same bouquet.
- `buildThreads()` groups surface points into horizontal bands and joins pairs from the same band with a line placed behind the flowers.
- Rendering is one point-sprite draw call plus one line draw call, with a small hand-written WebGL setup.

## Customise the code

In `buildScene()`, the `F` array holds each flower's position (`c`), facing direction (`a`) and size (`L`). Add or edit entries in the `KINDS` and `PALETTES` objects at the top of the script to create new flower shapes and colours.

## Live demo

Add your GitHub Pages link here once it is published.
