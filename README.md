# Lede

A free Bootstrap 6 theme for authors and books. Book pages with excerpts and praise, events, a shop, a press kit, a journal and sign-in pages, in light and dark mode, with ten colour presets.

**[See the live demo](https://gb-themes.github.io/lede/)** · [Download the latest release](https://github.com/gb-themes/lede/releases/latest)

For the back office behind the site there is [Lede Admin](https://github.com/gb-themes/lede-admin) in the same look ([demo](https://gb-themes.github.io/lede-admin/)).

## What you get

- 27 ready pages: home, book, author, events, shop, press kit, journal, article, contact, search, archive, profile, sign-in and password pages, legal pages, a brand page and a 404
- A [Components page](https://gb-themes.github.io/lede/components.html) with every Lede block and every Bootstrap 6 element, live, with the code to copy
- Light, dark and automatic mode; ten colour presets, each checked for WCAG AA contrast
- Clear form errors, loading states and inline editing; motion that stays still for people who ask for less
- No build tools needed: plain HTML, CSS and a little JavaScript; system fonts, so nothing to download

## Quick start

1. Download `lede-<version>.zip` from the [releases](https://github.com/gb-themes/lede/releases) and unpack it.
2. Serve the folder (Bootstrap 6 loads its JavaScript as a module, which browsers block on pages opened from disk):

   ```sh
   cd lede
   python3 -m http.server 8080
   ```

3. Open <http://localhost:8080/>.

## Make it yours

Edit the pages in `src/pages/` and the shared parts (header, menu, footer) in `src/partials/`, then rebuild the pages with [Node.js](https://nodejs.org/):

```sh
node src/build.mjs
```

Colours, fonts and corners can be changed with the customizer (the palette button on every page) and exported as `custom.css`. On a real site, remove `data-gb-demo` from the `<html>` tag in `src/layout.html` to drop the demo notice.

## Status

Lede is built on Bootstrap 6.0.0-alpha.2 and is still below 1.0: expect changes between releases, listed in the [changelog](CHANGELOG.md). It is made for current browsers (Chrome, Edge, Firefox, Safari) and tested in Chrome; reports from other browsers are welcome.

## Questions and contributions

Questions, bugs and ideas are welcome as [issues](https://github.com/gb-themes/lede/issues). How to contribute is in the [contributing guide](https://github.com/gb-themes/.github/blob/main/CONTRIBUTING.md); please report security problems privately, as described in the [security policy](https://github.com/gb-themes/.github/blob/main/SECURITY.md).

## Licence

MIT, © Ganesh Butcha. Bootstrap is MIT, © The Bootstrap Authors. The pictures are generated and free to use; see [CREDITS.md](CREDITS.md) for every asset and its source.
