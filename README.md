# Hussein Khaled - photography portfolio

The whole site is three things:

- `index.html` - every word on the page, and the order of the photographs
- `style.css` - colours, type, spacing
- `images/` - the photographs

No build step. Open a file, change a line, save. GitHub Pages republishes itself
about a minute after a change.

## Change a caption

In `index.html`, find the words inside `<figcaption class="pf-cap">...</figcaption>`
and type the new ones.

## Swap a photograph

1. Put the new file in `images/` (JPEG, about 1000px on the long side).
2. Find that photograph's `<figure>` block in `index.html`.
3. Change the file name in both `href="images/old.jpg"` and `src="images/old.jpg"`.
4. Set `width` and `height` to the new file's real pixel size.

The width and height are what keep the page from jumping while a photograph loads,
so they must match the file.

## Move a photograph into another series

Cut the whole `<figure> ... </figure>` block and paste it inside another section's
`<div class="pf-grid">`.

## Change what a shared link shows

`images/og.jpg` is the picture that appears when the link is pasted into WhatsApp,
Instagram or Facebook. The `og:title` and `og:description` tags in the `<head>` of
`index.html` are the title and the sentence under it.

## Colours and type

The block at the top of `style.css` marked `:root` holds `--gold`, `--cream`,
`--page` (the burgundy ground) and the two font families.

## The series menu

The bar under the intro is the series menu. Each link points at a section's
`id` (`#places`, `#sea` and so on), so it works with scripting turned off too.
Adding a series means adding a section with an `id` and a matching link in the
`<nav class="pf-nav">` block.

Motion lives at the end of `index.html` and in the `motion` block of
`style.css`. Photographs and section headings carry the class `pf-reveal`; they
ease in as they arrive, and the menu underlines whichever series is on screen.
Anyone whose device asks for reduced motion gets the page with no movement.
