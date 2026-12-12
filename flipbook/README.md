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
| `layout=auto\|spread\|single` | Force two-page spreads or one page at a time. Default `auto` shows spreads only when the frame is wider than ~480px. |
| `debug=1` | Show a diagnostics panel: frame size, spread/single mode, decoder warnings. Useful for troubleshooting an embed. |
| `quality=` | Rendered page width in px, 400–2000 (default 1000) |

Works with PDFs of single pages, spreads, or both (a single-width cover followed by spreads, like CRUSH).
Pages are rendered in the browser, so large PDFs take a few seconds to load; keep PDFs under ~20 MB.
Libraries: StPageFlip (MIT), PDF.js (Apache-2.0).
