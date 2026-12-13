# redlib (Bear themes)

This branch is an overlay, not a code fork. It holds only:

- `themes/` - extra Redlib themes: `bear-red-graphite` (light) and `bear-red-graphite-dark` (dark), ported from Bear's Red Graphite / Dark Graphite palettes.
- `.github/workflows/bear-image.yml` - daily job that checks out the newest [Nachtalb/redlib](https://github.com/Nachtalb/redlib) release, copies `themes/*.css` into `static/themes/`, builds with the fork's own `Dockerfile.distroless`, and pushes `ghcr.io/sdenike/redlib:latest` plus `<release>-bear-<overlay sha>`.

Upstream code is never modified, so Nachtalb's updates ride along untouched. To add a theme, drop a CSS file in `themes/` (the class name must equal the file name, all lowercase because Redlib lowercases `REDLIB_DEFAULT_*` values, followed by a space or `)` in selectors) and push; the workflow rebuilds.

The `main` branch is the untouched fork of Nachtalb/redlib. Licence: AGPL-3.0, same as upstream.

Fonts: the themes ask for "Bear Sans UI" and fall back to the system font. Bear's fonts are not included.
