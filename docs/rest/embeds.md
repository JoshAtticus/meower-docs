# Link embeds — `/embed`

## `GET /embed?url=<url>`

Auth required. Fetches a web page server-side and returns Open Graph /
Twitter-card metadata for rendering a link preview:

```json
{"error": false, "url": "…", "title": "…", "description": "…",
 "image": "https://…", "site_name": "…", "favicon": "https://…", "large": true}
```

- `url` — 8–2000 chars, must resolve to a public IP (internal addresses are
  refused); at most 3 redirects and 512 KiB of HTML.
- Results are cached: 6 h on success, 15 min on failure.
- Ratelimit: 30 per 60s per user.
- 404 `noPreview` when the page is unreachable or has no usable metadata.
