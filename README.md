# simple-slider-hw

## Deploy:

## Known issue at the end of the image list

The current previous/next handlers try to wrap by assigning `currentImage`, but the value passed to `showImage()` is `firstImage`. Clicking past either end can therefore try to read an image outside the list after hiding the current slide. Check the wrap logic in [`script.js`](script.js) if the gallery appears empty.
