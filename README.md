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

The block at the top of `style.css` marked `:root` holds the palette: `--sand`
and `--sand-light` (the cream bands), `--wine` and `--wine-deep` (the burgundy
bands), `--ink` and `--body` (the type on cream), `--cream` (the type on
burgundy), and the two font families. Change a value there and it changes
everywhere it is used.

## The bands

The page is a stack of full-width bands. The opening band and the tiles are
cream; a series you open, and Contact, become burgundy bands that run to the
edges of the window. That alternation is what gives the page its rhythm, so
keep a cream band between two burgundy ones.

## The series tiles

Under the intro, each series is a drawn icon in a hairline circle, with the
series name in serif and its number underneath. Tapping a tile opens that
series as a burgundy band with its photographs; tapping the cross closes it.
The tiles are built from plain `<details>` and `<summary>` elements, so they
open and close with scripting turned off, and a keyboard can reach them.

To add a series, copy one whole `<details class="pf-group" id="...">` block,
give it a new `id`, change the icon in its `<svg>`, the number, the name, and
the one-line note in `<p class="pf-lead">`, then put its photographs inside its
`<div class="pf-grid">`. Add a matching link in `<nav class="pf-nav">` so the
top menu still points at it.

## The photographs are circles, the frame is not

Each photograph is shown as a circle, but a circle crops the picture, so it is
only ever a preview. Tapping a circle opens the whole photograph, uncropped, in
a dark overlay with its caption; the Close button or a tap on the dark area
takes it away. With scripting off the circle is a plain link that opens the
image file itself, so the full frame is always reachable.

The contact links are pills for the same reason: they are the actions on that
band. The one row that is not an action, "Based in", stays plain text.

## The series menu

The bar above the tiles is the series menu. Each link points at a section's
`id` (`#places`, `#sea` and so on), opens that series and scrolls to it, and it
works with scripting turned off too.

Motion lives at the end of `index.html` and in the `motion` block of
`style.css`. Photographs and section headings carry the class `pf-reveal`; they
ease in as they arrive, and the menu underlines whichever series is open. On a
phone the text menu is hidden and the tiles are the only menu. Anyone whose
device asks for reduced motion gets the page with no movement.
