# Changelog

## gganimslide 0.2.1

- Addressed CRAN review: software names in DESCRIPTION quoted with
  correct case; no direct console output
  ([`plot_components()`](https://joellattmann.github.io/gganimslide/reference/plot_components.md)
  now returns an object with a
  [`print()`](https://rdrr.io/r/base/print.html) method).

## gganimslide 0.2.0

### New features

- `categorical = TRUE` in
  [`ggppt()`](https://joellattmann.github.io/gganimslide/reference/ggppt.md)
  and
  [`ggtex()`](https://joellattmann.github.io/gganimslide/reference/ggtex.md):
  reveal each group (bar, box, colour group) of a step on its own.
- Negative numbers in `animate` remove a step again (exit animations in
  PowerPoint).
- [`ggppt()`](https://joellattmann.github.io/gganimslide/reference/ggppt.md):
  `width`, `height`, `left`, `top` to size and place the plot.
- [`ggtex()`](https://joellattmann.github.io/gganimslide/reference/ggtex.md):
  `verbose = FALSE` stops the LaTeX code from being printed.

### Breaking changes

- Component order is no longer recorded automatically. For
  `scope = "all"` / `"all_but_theme"`, make the plot with
  [`steps()`](https://joellattmann.github.io/gganimslide/reference/steps.md)
  or write the plot code directly into the call. The default
  `scope = "layers"` is unaffected.
- [`ggtex()`](https://joellattmann.github.io/gganimslide/reference/ggtex.md):
  `file` no longer has a default and must be given.

### Bug fixes

- [`ggppt()`](https://joellattmann.github.io/gganimslide/reference/ggppt.md):
  the panel border is drawn unclipped, so all four sides show in
  PowerPoint.

## gganimslide 0.1.0 (beta)

First public release.

- [`ggppt()`](https://joellattmann.github.io/gganimslide/reference/ggppt.md):
  animated PowerPoint slides with one editable vector shape per step and
  native entrance animations (`appear`, `fade`, `wipe_*`; on click,
  after or with the previous step).
- [`ggtex()`](https://joellattmann.github.io/gganimslide/reference/ggtex.md):
  animated beamer slides (multi-page PDF + `\only<>` overlay code).
- `animate = c(3, 4, 5)`: layers before 3 are static, the last number
  also reveals everything after it.
- `scope = "layers"` / `"all"` / `"all_but_theme"`: reveal only geoms,
  or every `+` component (labs, scales, coords, facets, themes).
- Component order is recorded automatically while gganimslide is loaded;
  [`steps()`](https://joellattmann.github.io/gganimslide/reference/steps.md)
  as fallback;
  [`plot_components()`](https://joellattmann.github.io/gganimslide/reference/plot_components.md)
  shows the numbering.
- 16:9 slides by default;
  [`ppt_deck()`](https://joellattmann.github.io/gganimslide/reference/ppt_deck.md)
  for decks with several plots.
