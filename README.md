# Hussein Khaled - photography portfolio

The live site is https://hussein-153.github.io/My-Portfolio/ and it is served
straight from this repository's `main` branch by GitHub Pages.

No build step, no framework, no dependencies. Open a file, change a line, save.

## What each file is

| File | What it holds |
| --- | --- |
| `index.html` | Every word on the page, the order of the photographs, the series tiles, the small script at the end that opens a series and runs the reveal |
| `style.css` | All the styling. The palette, the type, the band rhythm, the vine on the burgundy, the layout at each width |
| `engrave.svg` | The carved vine that sits on the burgundy bands. One tile, repeated. See "The carved vine" below |
| `images/` | The 34 photographs, plus `og.jpg`, the picture that shows when the link is shared |
| `README.md` | This file |

## How to publish

```
git add -A
git commit -m "what you changed"
git push origin main
```

GitHub Pages rebuilds about a minute later. Open the live URL and hard-refresh
(or open it in a private window) to see the change; browsers hang on to an old
copy of `style.css` for a while.

Everything is on `main`. There is no build step and no branch to merge into.

## Change a caption

In `index.html`, find the words inside `<figcaption class="pf-cap">...</figcaption>`
and type the new ones.

## Swap a photograph

1. Put the new file in `images/` (JPEG, about 1000px on the long side keeps the
   whole folder under a few MB).
2. Find that photograph's `<figure>` block in `index.html`.
3. Change the file name in both `href="images/old.jpg"` and `src="images/old.jpg"`.
4. Set `width` and `height` to the new file's real pixel size.

The width and height are what keep the page from jumping while a photograph
loads, so they must match the file. A mismatch shows up as a page that shivers
as it loads, not as a broken image.

The alt text in the same block is what a screen reader says and what shows if
the image ever fails to load. Keep it a plain description of the photograph.

## Move a photograph into another series

Cut the whole `<figure> ... </figure>` block and paste it inside another section's
`<div class="pf-grid">`.

## Change what a shared link shows

`images/og.jpg` is the picture that appears when the link is pasted into WhatsApp,
Instagram or Facebook. The `og:title` and `og:description` tags in the `<head>` of
`index.html` are the title and the sentence under it.

## Colours and type

The block at the top of `style.css` marked `:root` holds the palette:

- `--sand`, `--sand-light`, `--sand-deep`, `--sand-edge` - the cream bands and
  the hairlines on them
- `--wine`, `--wine-deep` - the burgundy bands
- `--ink`, `--body`, `--body-soft`, `--body-faint` - the type on cream
- `--cream`, `--cream-soft`, `--cream-faint` - the type on burgundy. These three
  are the same cream at full strength, 0.8 and 0.66. The faint one is what the
  small labels use, and it is deliberately no fainter than that: at 0.66 the
  smallest labels still measure 4.63:1 against the lightest part of the vine,
  which is above the 4.5:1 minimum for small text. Darkening the burgundy or
  fading `--cream-faint` further is what would break that.
- `--line`, `--line-soft`, `--line-cream` - hairlines
- `--font-text`, `--font-display` - the two font families

Change a value there and it changes everywhere it is used.

## The bands

The page is a stack of full-width bands. The opening band and the tiles are
cream; a series you open, and Contact, become burgundy bands that run to the
edges of the window. That alternation is what gives the page its rhythm, so
keep a cream band between two burgundy ones.

The cream bands carry nothing but type and the photographs on purpose. All of
the decoration lives on the burgundy.

## The carved vine on the burgundy

`engrave.svg` is one tile, 240 by 640 pixels: a stem climbing the height and
curving left and right, with flowers whose centres are small stars, lobed
pointed leaves on both sides, buds and a berry cluster branching off. It is our
own drawing, not a stock asset and not traced from anything.

`style.css` lays that one tile down as a repeating background on
`.pf-group[open]`, which is the rule that makes an open series a burgundy band:

```
background-image: url("engrave.svg");
background-size: 200px 533px;
background-repeat: repeat;
```

so on a wide screen a column of vine appears every 200px with quiet ground
between the columns. Under 620px wide it is `170px 453px`, smaller so one
column still fits a phone with its ground. That is the strip rhythm: columns
far enough apart to leave the ground mostly empty. Do not shrink it much below
that or the vine stops reading as a vine and becomes scattered marks.

The three things worth knowing before you touch it:

**It is carved, not painted.** The drawing is laid down twice. One copy is
black, shifted about a pixel down and right, and sits under the other copy,
which is a lighter burgundy (`#7b2231`), shifted about half a pixel up and
left. Light catches the upper-left edge, the shadow falls on the lower-right,
and the eye reads a groove pressed into the surface. That is the whole trick.

**How strong it is lives in the SVG, in ten numbers.** Open `engrave.svg` in a
text editor and look at the start of the file. There is a full-tile `<rect>`
holding the ground colour, then ten `<g>` groups. The first five are the black
shadow copy; the last five are the lighter burgundy copy. Each group's
`stroke-opacity` or `fill-opacity` is how strongly that part of the drawing
shows:

- shadow copy: `0.180`, `0.216` and `0.240`
- face copy: `0.160` and `0.220`, with a `0.064` for the few shapes that are
  cut shallowest

Halve all of them and the vine becomes half as present. Raise them and it comes
forward. Nothing else needs to change. The second copy's colour is the `#7b2231`
in those five groups, and the `translate(...)` numbers on each group are the
shadow's offset and the face's lip, roughly one pixel each.

**The tile carries its own ground.** The first `<rect>` in `engrave.svg` is
filled `#460d16`, the same burgundy as `--wine`. The tile paints the whole band
surface, so if you ever change `--wine` you must change that `fill` to match, or
you will see the tile as a visible rectangle against the band.

The cream bands stay clean. The vine is only ever on burgundy.

## The series tiles

Under the intro, each series is a drawn icon in a hairline circle, with the
series name in serif and its number underneath. Tapping a tile opens that
series as a burgundy band with its photographs; tapping the cross closes it.
The tiles are built from plain `<details>` and `<summary>` elements, so they
open and close with scripting turned off, and a keyboard can reach them.

The series are, in order: `places` (01), `sea` (02), `desert` (03), `flowers`
(04), `still-life` (05), `animals` (06), `portrait` (07), then `contact`.

To add a series, copy one whole `<details class="pf-group" id="...">` block,
give it a new `id`, change the icon in its `<svg>`, the number, the name, and
the one-line note in `<p class="pf-lead">`, then put its photographs inside its
`<div class="pf-grid">`. Add a matching link in `<nav class="pf-nav">` so the
top menu still points at it.

The tiles sit in `<div class="pf-index">`, under the small "Select a series"
label. How many fit on a line at each width is set by the `.pf-index` rules in
`style.css`.

A series' photographs sit in a `<div class="pf-grid">` four across on a wide
screen, two across under 620px. A photograph that needs the whole width goes in
a `<div class="pf-wide">` instead, inside the same series. There is one of
these, the Cairo Tower picture in Places.

## The photographs are circles, the frame is not

Each photograph is shown as a circle, but a circle crops the picture, so it is
only ever a preview. Tapping a circle opens the whole photograph, uncropped, in
a dark overlay with its caption; the Close button or a tap on the dark area
takes it away. With scripting off the circle is a plain link that opens the
image file itself, so the full frame is always reachable.

This is a rule, not a preference: no photograph on this site is ever shown only
cropped. Any new crop-shaped preview needs the same way back to the full frame.

The contact links are pills for the same reason: they are the actions on that
band. The one row that is not an action, "Based in", stays plain text. The
phone number is `01015474799` and its link is `tel:+201015474799`.

## The series menu

The bar above the tiles is the series menu. Each link points at a section's
`id` (`#places`, `#sea` and so on), opens that series and scrolls to it, and it
works with scripting turned off too.

Motion lives at the end of `index.html` and in the `motion` block of
`style.css`. Photographs and section headings carry the class `pf-reveal`; they
ease in as they arrive, and the menu underlines whichever series is open. On a
phone the text menu is hidden and the tiles are the only menu. Anyone whose
device asks for reduced motion gets the page with no movement.
