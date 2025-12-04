# free-tools-wordpress-embed

**Version 0.1.0** | Written for a real page, kept deliberately small.

A landing page for free image tools.

### In this version

- WordPress plugin with the face search widget and ai and deepfake detector widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- Gutenberg block
- Per-page referral code override
- uninstall.php to clean up the option

### Run

1. Copy the folder into `wp-content/plugins/` and activate it.
2. Settings, then FaceSeek widgets: enter your referral code.
3. Put a shortcode in any post or page.

```bash
# in a post or page
[face_search_widget]
```

### Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

For a quick hosted comparison, the FaceOnLive Face-Search-Online Space is at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
