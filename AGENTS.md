# pydata-helsinki.fi

Static site for the PyData Helsinki meetup group, deployed to Cloudflare Pages.

## Build

`just build` (= `uv run build.py`) renders everything into `_site/`:

- One YAML file per event in `events/` → `/events/<slug>/index.html` + `index.md`
  with schema.org Event JSON-LD
- `templates/*.j2` (Jinja2) → `index.html`/`index.md`, `/events/index.html`/`index.md`,
  `feed.xml`, `sitemap.xml`, `llms.txt`; each `*.html.j2` page template has a `*.md.j2` twin
- `events.ics` (iCalendar) and `events.json` (JSON Feed; fetches the deployed
  feed to keep `date_modified` stable, so the build needs network access)
- Static passthrough (the `STATIC` list in `build.py`): `for-speakers/`,
  `for-companies/`, `assets/`, `slides/`, etc.

`just new-event <slug>` scaffolds an event YAML; `community.yaml` holds the
scraped member count.

## Conventions

- Every HTML page has a markdown twin at `index.md` next to it. Generated pages
  get theirs from the `.md.j2` templates; `for-speakers/index.md` and
  `for-companies/index.md` are maintained by hand in sync with their HTML.
- `templates/llms.txt.j2` links the markdown pages and feeds. When adding or modifying
  content pages other than individual events, consider updating `llms.txt`.

## Meetabit

Events are mirrored by hand to the
[PyData Helsinki community on Meetabit](https://www.meetabit.com/communities/pydata-helsinki)
through the Meetabit MCP server; the event YAML is the source of truth.

- Check the community's existing events before creating one. An unlisted or
  draft event is missing from public lists but still exists.
- The event name starts with "PyData Helsinki", e.g. "PyData Helsinki at Sievo".
- Each talk is a talk record with the speaker's name, not a line in the
  description. Lightning talk titles start with ⚡️.
- The description stays short. The event page on this site is attached as a
  link, with `?utm_source=meetabit` appended.
- A new event is a draft until published. Publishing emails nobody.

## Vendored JS libraries

`assets/atcb.min.js` (add-to-calendar-button) and `assets/maplibre-gl.{js,css}`
are vendored copies, not CDN links. To update:

```sh
curl -sSL -o assets/atcb.min.js https://cdn.jsdelivr.net/npm/add-to-calendar-button@2
curl -sSL -o assets/maplibre-gl.js https://unpkg.com/maplibre-gl@5/dist/maplibre-gl.js
curl -sSL -o assets/maplibre-gl.css https://unpkg.com/maplibre-gl@5/dist/maplibre-gl.css
sed -i '' '/sourceMappingURL=/d' assets/atcb.min.js assets/maplibre-gl.js assets/maplibre-gl.css
```

Then record the new version numbers (from the file headers) and date in
`assets/README.md`.
