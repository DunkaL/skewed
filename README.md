# Skewed

A single-page demo showing how to build diagonally "skewed" section dividers
with pure HTML and CSS — no JavaScript, no build step.

![Skewed page screenshot](screenshot.JPG)

## Demo

Open `index.html` in any modern browser:

- double-click the file, or
- run `start index.html` on Windows (or `open index.html` on macOS).

## How it works

Each section (`.cus-div`) creates its own slanted edge through a pseudo-element:

- `:after` inherits the section background (`background: inherit`), is stretched to
  `height: 120%` and pushed behind the content with `z-index: -1`;
- the diagonal comes from `transform: skewY(3deg)` — `#skew3` uses `-3deg` and
  `transform-origin: right bottom` so the slant alternates direction;
- the sections' own `z-index` values (10 → 6) control which slanted edge overlaps
  which;
- text stays unskewed because only the pseudo-element is transformed, not the
  `.content` block.

## Project structure

```
index.html         — markup, five stacked sections
style.css          — layout, colors and the skew effect
closeup-photo.jpg  — background image of the first section
screenshot.JPG     — preview image used in this README
```

## Customization

- **Slant angle** — change `3deg` / `-3deg` in the `#skew1:after` … `#skew4:after` rules.
- **Section colors** — edit the `background` of `#skew1` … `#skew5`.
- **Hero image** — replace `closeup-photo.jpg` or update the `url()` in `#skew1`.
- **Spacing** — adjust the `padding: 200px 50px` on `.content`.

## Tech stack

HTML5, CSS3 (`transform`, pseudo-elements, `background-size: cover`).
