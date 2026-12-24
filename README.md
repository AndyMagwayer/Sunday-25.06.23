# Sunday-25.06.23

Open [index.html](index.html) for the standalone CSS demo.

## Retain a readable accent when gradient text is unavailable

The logo, navigation links, and hero title in [`main.css`](main.css) apply `-webkit-background-clip: text` and `-webkit-text-fill-color: transparent`. When adapting the palette, check these elements with background clipping disabled, because the transparent text may become unreadable without the gradient. Keep a solid text-color fallback for browsers or user styles that disable the gradient.
