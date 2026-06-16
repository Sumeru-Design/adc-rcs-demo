# adc-rcs-demo

Interactive iOS prototype of an **RCS (Rich Communication Services)** voucher experience for Abbott's **MyFreeStyle** program — built to pitch RCS as a patient-engagement channel.

## The flow

1. **Messages inbox** — an unread, verified message from MyFreeStyle.
2. **Tap in** → the voucher chat: a verified-sender rich card with the FreeStyle Libre 3 Plus voucher and an **Add to Apple Wallet** action.
3. **Add to Apple Wallet** → the native iOS PassKit approval sheet (Cancel / Add) showing the coupon pass with barcode.
4. On **Add**, the pass saves and a follow-up confirmation message arrives.

## Run locally

It's a single static page — no build step.

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Or just open `index.html` in a browser.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The full interactive prototype (markup, styles, and logic) |
| `Voucher.png` | In-message voucher card image |
| `MFS-Logo.png` | MyFreeStyle profile / avatar logo |
| `FreeStyle-Logo.png` | FreeStyle wordmark used on the Wallet pass |

## Notes

- Best viewed in a WebKit browser (Safari/Chrome) for the Apple Wallet styling and `` glyph.
- Green message bubbles reflect how RCS renders on iPhone (iOS 18+).
- The barcode and voucher field values are **demo placeholders**, not real data.
- This is a visual prototype. In a production build the wallet button maps to an RCS *Open URL* action pointing to a hosted `.pkpass` (iOS) or `https://pay.google.com/gp/v/save/<jwt>` Google Wallet link (Android).
