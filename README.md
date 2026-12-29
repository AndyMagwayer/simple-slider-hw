# simple-slider-hw

## Deploy:

## Expose a slide counter without adding duplicate image state

The selected index in [script.js](script.js) is passed into `showImage(index)`, which hides all images and shows one. There is no positional indicator in [index.html](index.html). When adding a visible or screen-reader-friendly counter, update it only after a valid selection with one-based `index + 1` of `images.length`, and test it alongside navigation.
