# Reverse Face Search, Explained: Node.js API client

![stack](https://img.shields.io/badge/stack-Nodejs%20API%20client-blue) ![license](https://img.shields.io/badge/license-MIT-green)

A plain explanation of what a face search can and cannot tell you, with a tool built in. This repo is a Node.js API client for people new to reverse image and face search, with the face search widget on the page.

> Written for a real page, kept deliberately small.

## Setup

1. Node 18 or newer; no dependencies to install.
2. Set `FACE_API_URL` and `FACE_API_KEY` from the provider's API docs.

```bash
node -e "import('./src/client.mjs').then(async m => console.log(m.normalise(await new m.FaceApiClient().search('me.jpg'))))"
```

## The embed code

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Replace `YOURCODE` with your own referral code. Keep the "Powered by" line; it is part of the snippet.

## How it works

A dependency-free ES module client using `fetch` and `FormData` (Node 18+): rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. Endpoint, key and field name come from environment variables you set from the provider's docs.

## Good to know

- Read the provider's terms and rate limits before you automate anything.
- Only search with photos you have the right to use.

Similar faces are not the same person; results need checking.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

## Roadmap

- TypeScript declarations
- Streaming uploads
- CLI wrapper

## See also

Hosted alternative: https://faceecho.com

## License

MIT
