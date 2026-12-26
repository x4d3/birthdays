# CLAUDE.md

Static French-language birthday page: no build, dependencies to install, or tests.

- `index.html`: all markup, CSS and JavaScript. Alpine.js 3 is loaded from a CDN.
- `dobs.json`: the data. See `README.md` for the format.
- `site.webmanifest`: home-screen install metadata.

Run with `python3 -m http.server 8000`; `fetch` does not work over `file://`.

## Conventions

- User-visible text is in French; code and docs are in English.
- Design for mobile first: check at 320px wide, and keep tap targets at least 44px high.
- Keep CSS handwritten in `index.html`; don't add a CSS framework or a build step.
- Use the CSS variables in `:root` for colours, and check both light and dark mode.
- Keep calendar event `UID`s stable, otherwise importing the `.ics` again creates duplicates.
- Keep asset paths relative so the page works from any base path.
- `name` is the unique key: it is used as the DOM id, the `x-for` key and the target of `father`/`mother`.
- Parse dates with `parseDob`, not `new Date('YYYY-MM-DD')`, which is UTC and can shift the day.
