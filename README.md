# simple-slider-hw

## Deploy:

## How the first slide is chosen

[`script.js`](script.js) queries the images under `#slider` and calls `showImage(0)` on load. The DOM order in [`index.html`](index.html) therefore defines the opening slide, with no separate configuration list. Keep at least one image in that container; the startup routine has no empty-list guard.
