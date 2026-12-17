# Site tweaks to tackle

Found on 2026-12-10 while building the `/bio` page.
Updated 2026-12-16: #2, #3, #5 and the extras are done. #1 and #4 are still to do.
The folder name begins with an underscore, so Jekyll doesn't publish it.

**Setup:** Jekyll site, live at https://www.josiahherfurth.com. Preview with `jekyll serve`.
Josiah makes the commits, so leave changes uncommitted.

## 1. Shrink the images (biggest win)

Instagram visitors now go from `/bio` straight to these pages, mostly on phones.
Many photos are straight from the camera (4000 to 5700px wide).

Image weight per page, measured from a local build. "Upfront" images load immediately;
the rest wait until the visitor scrolls. Project page totals include their "more work" cards.

| Page | Upfront | On scroll |
|---|---|---|
| Hollow Man | 78 MB | 6 MB |
| Lost Boys | 50 MB | 9 MB |
| Sketches | 39 MB | 4 MB |
| Masterworks of Horror | 32 MB | under 1 MB |
| Beyond the Valley | 24 MB | 6 MB |
| Homepage | 22 MB | none |
| Cat in a Horror Game | 19 MB | 3 MB |
| Ministry | 17 MB | none |
| Dreamlocked | 12 MB | 7 MB |
| Chair 01 | 12 MB | 4 MB |
| Doodle Cards | 5 MB | 3 MB |
| About | 5 MB | none |

Largest single files, all under `assets/images/`:

- `cat-game/cat-in-a-horror-game-gameplay.gif`: 16.1 MB, only 600x338
- `hollow-man/hollow-man-bts-12.JPG`: 10.9 MB
- `masterworks/team-photo.JPG`: 10.3 MB
- `ministry/thon-2026.png`: 9.6 MB (a photo saved as PNG)
- `hollow-man/hollow-man-bts-11.JPG`: 8.3 MB
- `masterworks/moh-gameplay.gif`: 7.7 MB, only 800x367
- `lost-boys/lost-boys-sets-1`, `-2`, `-3`, `-5`, `-6` (`.JPG`): 6.5 to 7.7 MB each

Suggested approach:

- [ ] **Confirm the originals are backed up** outside this folder before overwriting anything.
      (Asked 2026-12-16: no or not sure, so no images have been touched.)
- [ ] Resize photos to about 2000px on the long edge, JPEG quality around 75 to 80.
      Keep the same filenames (including `.JPG` capitals) so no links break.
- [ ] Give the homepage cards smaller copies. `chair-01/perspective-1.jpg` (5760px) and
      `masterworks/moh-poster.jpg` (4200px) are used as card thumbnails.
- [ ] Replace the two GIFs with short muted looping MP4s. The Cat GIF is a `banner_image`,
      so `_layouts/project.html` needs to support a video there.
      The Masterworks GIF is in a gallery slider, so `_includes/gallery-slider.html` does too.
      `_pages/ministry.md` already has a video banner to copy from.
- [ ] Convert `thon-2026.png` to JPEG and update its link in `_pages/ministry.md`.
- [ ] Add `loading="lazy"` to the images in `_includes/portfolio-section.html`,
      `_includes/gallery-grid.html` and `_includes/gallery-slider.html`.

Watch out for: the homepage grid is positioned by Shuffle.js (`assets/js/script.js`), which
measures image heights. Lazy images need `width`/`height` or a fixed `aspect-ratio`, or the
cards may overlap. Test the filters and the sliders afterwards.

Resizing makes the site faster but won't shrink the repo, because git keeps the old versions.

## 2. Update the old tagline in the site description

- [x] In `_data/settings.yml`, `description` still says
      "Creator of Spaces, Stories, & Games for People."
      The current tagline is `hero-subtitle` in the same file:
      "a storyteller building worlds in film, games, and spaces."

Google can show this text in search results for every page without its own description.
Suggested: "Josiah Herfurth is a storyteller building worlds in film, games, and spaces."

Done 2026-12-16, worded like the homepage hero instead, at Josiah's request. `description` is
gone from settings: `_includes/site-description.html` now builds it from the hero, and `/bio`
uses the same hero text.

## 3. Redirect the old project links

Both return a 404 on the live site, and the old bio.site page links to them:

- [x] `/spaces/chair-01` should go to `/chair-01/`
- [x] `/games/robodog` should go to `/robodog/`

Either use the `jekyll-redirect-from` plugin (add it to `Gemfile` and `_config.yml`, then add
`redirect_from` to each project), or add two small HTML pages that forward visitors.
Other projects may have had `/spaces/`, `/games/` or similar addresses too. Ask Josiah, or check git history.

Done 2026-12-16 with HTML pages in `_pages/redirects/`. To add another, copy one and change
`permalink` and `redirect_to`. The addresses come from Josiah's old Squarespace site, which had a
section per project type. Josiah confirmed these are the only two current projects affected.

## 4. Add link previews to every page

- [ ] `_includes/head.html` has no Open Graph tags, so links shared in messages and social
      apps can look plain. Add title, description, URL and image.

`_layouts/bio.html` has a working set to copy, and `{% include site-description.html %}` gives the
default description. For project pages, use `page.image`, with a
default image for pages that don't have one. Some `image` values are full URLs
(`how-did-we-get-here.md` uses a YouTube thumbnail), so handle both kinds. Do this after
the image resizing, since preview images should be small.

## 5. Make the filter bar's "All" label consistent

The homepage filter bar exists twice, and the last button is worded differently in each:

- [x] `_includes/portfolio-section.html` (the bar above the project grid) says "Show All"
- [x] `_includes/header.html` (the bar that docks in the navbar on desktop as you scroll) says "All"

Ask Josiah which wording to use, then change both the visible text and the `data-text` value
on that button. `data-text` reserves space for the bold version, so the two need to match.
CSS makes the labels uppercase, so they show as "SHOW ALL" and "ALL". Check that the longer
label still fits in the navbar at about 992px wide.

Done 2026-12-16: "Show All" in both, as Josiah intended in commit 368ad01. It needed `nowrap`,
plus narrower button padding from 992 to 1060px (`.header-filters` in `_navigation.scss`).

## Smaller extras (optional)

- [x] `/about/` returns a 404, while `/about` works. Setting `permalink: /about/` in the page's
      front matter makes both work, as `/bio/` and the project pages already do. `/ministry` is set up the same way and probably has the same problem.
- [x] The footer email is plain text. Making it a `mailto:` link would let people tap it.
- [x] `_includes/head.html` sets `maximum-scale=1`, which can stop visitors pinching to zoom.

The permalink change alone would have broken `/about.html` and `/ministry.html`, so both
now redirect. Keep those redirect pages.

## Mobile menu (added and done 2026-12-16)

- [x] The hamburger menu felt delayed. It now fades in at once (0.12s) instead of sliding open.
- [x] The open menu collided with page titles and was hard to read on light pages. It now has an
      opaque shade to 215px with a 40px fade, and white links and hamburger on light pages.
      If a link is added to the menu, increase `$menu-shade-solid` in `_navigation.scss`.
- [x] The links felt disconnected from the hamburger and were only 21px tall. They now right-align
      with its bars and are about 41px tall.

## Mobile filter bar (added and done 2026-12-16)

- [x] A tapped filter stopped under the edge fade. The bar now scrolls it clear of the fade.
- [x] Tapping an arrow now scrolls the bar instead of toggling the filter under it.
- [x] Links like `/#design` now scroll the bar to that filter.
      Always scroll the bar with `scrollPills()` in `script.js`. iPhones can scroll past the end
      when given an out-of-range position, and desktop Chrome hides that mistake.
- [x] The bar sits 44px up (higher over the home indicator), and the footer leaves room for it.

GitHub Pages builds with Jekyll 3.10 and Sass 3.7.4, much older than a local `jekyll serve`, so
newer Sass features such as `@use` and `math.div` can work locally and fail or break on deploy.

## Already decided, so leave as is

- The Instagram icon stays on `/bio` only, not in the footer.
- The "All" filter is labelled "Show All", to make clear that it filters.
- Pinch to zoom stays enabled. The old `maximum-scale=1` came with the Kross theme. If zooming
  happens by accident somewhere, fix that element instead of blocking zoom site-wide.
- No logo or navbar on `/bio`. The "View Full Website" button does that job.
