# Changelog

Notable changes to Lede. Versions follow [semantic versioning](https://semver.org/); below 1.0, a minor version may include breaking changes, marked **Breaking**.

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
