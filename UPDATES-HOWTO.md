# "What's new" posts — no code required

The public page `updates.html` reads **`updates.json`** and renders it. To
publish a note, add one object to `posts` in that file; nothing else changes.
No HTML, no CSS, no build step.

## Add a post

```json
{
  "date": "2026-12-01",
  "tag": "Sharing",
  "title": "A short, specific title",
  "summary": "One or two sentences on why this matters to the person reading.",
  "points": [
    "The change, in the user's words.",
    "What they will notice.",
    "What stays the same."
  ]
}
```

- **date** — `YYYY-MM-DD`; the page sorts newest first.
- **tag** — one or two words, e.g. `Sharing`, `Reliability`, `Privacy`, `Tester builds`.
- **title** — a sentence fragment, not a ticket name; never a build number.
- **summary** — optional, but it is what people actually read.
- **points** — optional; three or four short lines work best.

## Tone and rules

- Write about what a person sees or experiences. "Notifications register again
  after a long break", not "fixed the token refresh race".
- No internal identifiers: no `BUG-`, `PNY-`, file paths, table or function names.
- No dates for future work and no promises of when something ships; say
  "in the next tester build" only when it is already built.
- Never include other people's data — no names, screenshots or log lines from a
  real account.
- One post per theme; if a release has unrelated fixes, split them.

## Check it

- The JSON must parse. `python3 -c "import json;json.load(open('updates.json'))"`.
- Preview the site locally: `python3 -m http.server 8000` in this folder, then
  open <http://localhost:8000/updates.html>.
- If `updates.json` fails to load, the page shows a short message instead of the
  list; it links to the JSON so nothing is lost.
