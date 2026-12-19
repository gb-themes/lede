# Changelog

Notable changes to Lede. Versions follow [semantic versioning](https://semver.org/); below 1.0, a minor version may include breaking changes, marked **Breaking**.

## 0.2.0

A new look: a centred box on a textured grey page.

- **Breaking**: the page is a centred box (75rem) on a grained grey page, with a dark strip above a grey header; the menu sits in bevelled cells, the current one raised under a dark edge, and an accent line closes the header
- **Breaking**: the home page opens with a photo showcase: one picture across the box, a big uppercase title, the text on an accent panel (`gb-hero-photo`, `gb-hero-caption`) and arrows on the edges. The dark band, its slide dots and the classes `gb-hero-lead`, `gb-hero-point`, `gb-hero-art`, `gb-showcase-nav`, `gb-leaf` and `gb-section-title` are gone
- **Breaking**: a plain `gb-panel` sits flat on the box; add `gb-box3` for the white card it used to be. Block titles are uppercase in two tones over a double hairline
- **Breaking**: body text is sans-serif; quotes and book excerpts keep the serif
- New: an intro row under the showcase (`gb-intro`, `gb-trio`) with white-framed pictures (`gb-frame`), and three showcase photos in `assets/images/hero/`, each with a smaller crop for phones
- New properties `--gb-page`, `--gb-rule`, `--gb-shine` and `--gb-pad`
- Buttons are sentence case with a soft gloss on the accent; links in running text are semi-bold
- Components: the type description matches the fonts in use
- The accent button's top shade is a little darker, so its label keeps AA contrast up to the top edge in every colour preset

## 0.1.2

- Components: five example blocks without a title are plain `div`s instead of `section`s, which clears the HTML checker's "Section lacks heading" warnings

## 0.1.1

Fixes for what the benchmarks of the first public release found.

- The hero band also carries a plain background colour: it is painted with `border-image`, which contrast checkers do not read, so they reported light text on the page colour
- Green and red status colours are deeper, so success and error text, badges, buttons and progress bars pass AA contrast (the brighter Bootstrap defaults gave 2.8:1 to 4.4:1)
- Carousel dots sit 12px apart, which gives each one the room a touch target needs
- Components: the hidden loading skeleton no longer repeats `aria-hidden`

## 0.1.0

First release.

- 27 pages for an author's site: home, book, author, events, shop, press kit, journal, legal and sign-in pages, a brand page
- A Components page with every Lede block and every Bootstrap 6 element, live, with the code to copy
- Light, dark and automatic mode; ten colour presets, each checked for WCAG AA contrast
- Logo mark and book covers drawn by hand; photos generated, see [CREDITS.md](CREDITS.md)
- Demo notice (`<html data-gb-demo>`; remove the attribute on a real site), cookie banner and an RSS feed
