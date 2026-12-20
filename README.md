# simple-slider-hw

## Deploy:

## Distinguish photo cropping from a loading error

[main.css](main.css) places every photo in a 400 × 300 viewport and uses `object-fit: cover`. To see whether a missing edge is just a crop, temporarily change `cover` to `contain` in DevTools. If the entire photo is still absent, inspect the external image request from [index.html](index.html).
