<p align="center"><img src=".github/assets/hero.png" alt="Accurova Payment: Client-facing payment details page for Accurova: payment schedule and PayNow details" width="100%"></p>

# accurova-payment

Client-facing payment details page for Accurova: payment schedule and PayNow details. Replaces the Pixieset share gallery that previously held the PayNow QR.

A single static page. No build step and no dependencies apart from Google Fonts. Styled with Julian Unified UI; `brand/tokens.css` is managed by `tbjsync`, so don't edit it by hand.

## Payee picker

The page leads with a large "Who are you paying?" choice so clients don't pay the wrong account. Each panel then confirms the recipient ("You're paying …") with a Business or Personal badge, followed by the QR.

- **Business** (default): PayNow QR, PayNow to UEN `201628225CIUI`, and a compact 50/50 payment schedule.
- **Personal**: personal PayNow QR and mobile number. Link to it directly with `#personal`.

The "After you pay" section (WhatsApp / email confirmation) shows on both tabs.

## Screenshots

Shown with demo payment details. The QR code, UEN and company name in this picture are not real, so do not pay to them.

![Payment page with the payee picker, QR code and UEN](docs/screenshots/payment-page.png)

## Files

| Path | What |
|---|---|
| `index.html` | The page: markup, styles and script in one file |
| `brand/tokens.css` | Unified UI design tokens (synced from `thebooleanjulian-branding`) |
| `assets/paynow-business.jpg` | Bank-generated PayNow QR image, served by **Save QR** |
| `assets/paynow-business-qr.jpg` | The QR cropped from it, shown on the page |
| `assets/paynow-personal-qr.jpg` | Personal PayNow QR (mobile +65 9856 6543), shown and served by **Save QR**. If the file is missing, its card hides instead of showing a broken image |
| `assets/accurova-mark.png` | Logo mark and favicon |

When replacing a QR image, decode it first and check that the payload has the right proxy: `SG.PAYNOW` with the UEN or `+6598566543`.

## Save QR

On iPhone/iPad, **Save QR** opens the share sheet so "Save Image" puts the QR in Photos, where banking apps can import it. A plain download would go to Files. Every other device downloads the image.

## Run locally

```sh
python -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` straight from disk also works, but copy-to-clipboard falls back to the legacy copy command there.

## Deploy

Not deployed yet. The intended target is Cloudflare Workers static assets, like the other Accurova static sites; the domain is still to be decided.

## Stack

- One static `index.html`, no build step and no JavaScript dependencies
- Julian Unified UI tokens (`brand/tokens.css`, managed by tbjsync)
- Served by Cloudflare Workers static assets at [payment.accurova.com](https://payment.accurova.com)

<!-- tbj:license:start · managed by tbj-brand — edits inside are overwritten -->
## License

This project is dual licensed.

- **Community Edition** — [GNU Affero General Public License v3 (AGPLv3)](LICENSE). Free to use, modify, and self-host. If you distribute a modified version or run it as a network service, you must make the corresponding source available.
- **Commercial License** — for organisations that want to embed, modify, or distribute this software without AGPLv3's obligations. See [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).
<!-- tbj:license:end -->
