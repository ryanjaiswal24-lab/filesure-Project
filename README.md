# Tarangini Packaging: a company’s story

A single static page. No build step, no login. **The company and all figures are made up.**

## Run it
Open `index.html` in a browser.

## Where to change things (all in `index.html`)
| To change | Look for |
|---|---|
| Filing data | `<script id="sample" type="application/json">` |
| Colours | `:root{` |
| Audit checks | `function analyse` |
| Summary, chart, timeline | `function summary`, `chart`, `events` |
| Tabs | `function render` |

Keep the JSON valid (no trailing commas), or the page shows that the data could not be read. Write `<` as `\u003c` inside it.

## Publishing a change
Edit, check the page locally, then commit to `main`. GitHub Pages republishes automatically.

See `AUDIT_NOTES.md` for how data issues are handled.
