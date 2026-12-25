# simple-slider-hw

## Deploy:


## Adding slides dynamically requires refreshing references

[script.js](script.js) stores the result of `document.querySelectorAll('#slider img')` at startup. This is a static NodeList, not a live collection. If a future editor appends a photo after initialization, navigation still uses the old collection. Re-query after modifications and keep the selected index within its updated bounds.
