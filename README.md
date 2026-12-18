# Smart Scroll – Full Page Smart Screenshot and Table Export

**Version 1.5 · Capture beyond the visible.**

Smart Scroll (formerly Universal Scrolling Screenshot) captures user-selected web content, with native-resolution scrolling screenshots and structured table export.

![Smart Scroll capture interface](assets/01-capture-1280x800.png)

## Install

Chrome Web Store: [Install Smart Scroll](CHROME_WEB_STORE_URL_PLACEHOLDER) — replace this placeholder with the existing listing URL before publication.

Requires Chrome 127 or later. For development testing, extract the extension ZIP, open `chrome://extensions`, enable Developer mode and load the folder containing `manifest.json`. Keep the source tab active and use the side panel for lengthy operations.

## Features

### Capture more than the visible screen

Capture entire current webpages, selected scroll containers, visible content or a drawn region. Scroll in both directions and preserve native capture detail.

### Smart Capture

Expand supported scrollable and paginated tables in the full webpage, preserving surrounding content. Supported numbered article pages can be captured separately.

### Table export

Choose direct data access where verified, rendered HTML, same-document pagination or virtual-grid scanning. Export Excel or CSV, or preview and edit the result.

### Local result workspace

Zoom, crop, annotate, highlight, apply solid redaction and export supported images as PNG, JPEG or image-based PDF with width-aware paper selection.

### Control long operations

Use progress estimates, pause/resume and Stop & Save at supported boundaries. Large captures can use lossless SVG; memory and format limits still apply.

### Privacy and diagnostics

Local processing, optional history (off by default), and six selectable diagnostic logging levels.

## How to use

1. Open a supported webpage and invoke Smart Scroll.
2. Choose Capture or Tables. Smart Capture offers expansion when it detects supported tables or pagination.
3. Choose the relevant scope. Keep the source tab active and use the side panel for longer operations.
4. Review the output and any partial/validation warnings, then save the appropriate file.
5. Use Logs to troubleshoot; inspect logs and remove sensitive details before sharing.

## Limitations

Compatibility depends on the website and browser. Cross-origin frames, proprietary grids, inaccessible data, infinite content and changing layouts may prevent complete capture. Coverage checks measure captured pixels and available row counts, not semantic accuracy. Large-image editing, clipboard and OCR may be unavailable. PDF is image-based; OCR is experimental and depends on the browser’s TextDetector API. No bundled OCR engine is included.

## Privacy and support

- [Privacy policy](https://cyberarchon.github.io/universal-scrolling-screenshot/privacy.html)
- [Support](https://cyberarchon.github.io/universal-scrolling-screenshot/support.html) · CyberArchon@outlook.com
- [FAQ](https://cyberarchon.github.io/universal-scrolling-screenshot/faq.html)
- [Version history](https://cyberarchon.github.io/universal-scrolling-screenshot/changelog.html)
- [Optional donation](https://cyberarchon.github.io/universal-scrolling-screenshot/donate.html)

History is opt-in. Redaction affects edited output only; originals and history may still contain sensitive content.

## Release status

Version 1.5 is a rebranding and packaging update based on 1.1.10. Complete installed-Chrome regression testing before submitting it. See [CHANGELOG.md](CHANGELOG.md) for internal milestones.

Developed by **Ramesh Babu (CyberArchon)**. Copyright © 2026 Ramesh Babu. All rights reserved unless otherwise stated.
