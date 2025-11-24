# shopify-ai-avatar (Shopify theme section)

Many fake accounts use AI-generated faces. Check an avatar with the detector.

## Quick start

- [ ] Add `sections/faceseek-widget.liquid` and `templates/page.face-check.json` to your theme.
- [ ] Create a page and pick the `face-check` template.
- [ ] Set the referral code in the theme editor.

```bash
# theme editor: Pages, then the face-check template
```

## When the widget does not show up

- Open the browser console and look for blocked requests to faceseek.online.
- Check that your ad blocker or Content-Security-Policy is not removing the script.
- Make sure you replaced `YOURCODE`, and that the code only contains letters, digits, dash and underscore.
- Shopify may block third-party scripts on checkout pages; keep this on a normal page.

## The embed

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Elsewhere

For a web-based option instead of running your own, take a look at https://faceecho.com.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

## License

MIT
