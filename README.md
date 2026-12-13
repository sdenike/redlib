# redlib (Bear themes)

This branch is an overlay, not a code fork. It holds only:

- `patches/` - small patches applied to the upstream source before the build (see below).
- `themes/` - extra Redlib themes: `bear-red-graphite` (light) and `bear-red-graphite-dark` (dark), ported from Bear's Red Graphite / Dark Graphite palettes.
- `.github/workflows/bear-image.yml` - daily job that checks out the newest [Nachtalb/redlib](https://github.com/Nachtalb/redlib) release, applies `patches/*.patch`, copies `themes/*.css` into `static/themes/`, builds with the fork's own `Dockerfile.distroless`, and pushes `ghcr.io/sdenike/redlib:latest` plus `<release>-bear-<overlay sha>`.

Apart from `patches/`, upstream code is never modified, so Nachtalb's updates ride along. To add a theme, drop a CSS file in `themes/` (the class name must equal the file name, all lowercase because Redlib lowercases `REDLIB_DEFAULT_*` values, followed by a space or `)` in selectors) and push; the workflow rebuilds.

The `main` branch is the untouched fork of Nachtalb/redlib. Licence: AGPL-3.0, same as upstream.

Fonts: the themes ask for "Bear Sans UI" and fall back to the system font. Bear's fonts are not included.

## Patches

- `0001-private-listings-for-named-account.patch` - serves `/user/<name>/saved` and `/user/<name>/upvoted` (pages and `.rss`) only when `<name>` equals `REDLIB_PRIVATE_LISTINGS_USER`. Upstream refuses these listings because Reddit gives a session cookie its own account's private listings. Set the variable only when the session in `REDLIB_REDDIT_COOKIE_FILE` belongs to that account, and only on an instance that nobody else can reach: anyone who can open the instance can read those listings. Unset, the behaviour is upstream's.

If a patch stops applying after a new Nachtalb release, the build fails and `latest` stays on the previous image. Regenerate the patch against the new release with `git diff` and push.
