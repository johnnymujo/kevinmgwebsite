# Universal PDF flipbook

One viewer for any zine/PDF. Upload a PDF to `flipbook/pdfs/`, then embed:

```html
<iframe src="https://johnnymujo.github.io/kevinmgwebsite/flipbook/?pdf=pdfs/crush.pdf"
        width="100%" height="760" style="border:0;max-width:100%" allowfullscreen title="Zine"></iframe>
```

## Options (add to the URL, join with `&`)
| Option | Meaning |
|---|---|
| `pdf=` | PDF path (relative to `flipbook/`) or full URL. **Required.** A PDF on another site must allow cross-origin access (CORS). |
| `title=` | Browser tab title |
| `bg=` / `accent=` | Background / next-button color, hex without `#` (e.g. `accent=ff6600`) |
| `cover=auto\|yes\|no` | Treat first and last PDF pages as lone covers (default auto) |
| `spreads=auto\|no` | Auto-split two-page-wide PDF pages into single pages (default auto) |
| `quality=` | Rendered page width in px, 400–2000 (default 1000) |

Works with PDFs of single pages, spreads, or both (a single-width cover followed by spreads, like CRUSH).

**Single-page PDFs:** pages are paired into spreads automatically on desktop (one page at a time on phones).
By default page 1 is a lone cover and the last page a lone back cover (pairs: 2–3, 4–5, …).
If page 1 is the start of a spread instead, add `&cover=no` (pairs: 1–2, 3–4, …).
Pages are rendered in the browser, so large PDFs take a few seconds to load; keep PDFs under ~20 MB.
Libraries: StPageFlip (MIT), PDF.js (Apache-2.0).
