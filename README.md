# hello-streamer

Lightweight IPTV streaming web app — watch live channels in the browser.

**Live:** https://iptv-v2-zeta.vercel.app

## Features

- HLS live playback in the browser via [hls.js](https://github.com/video-dev/hls.js)
- Categorized channel list (`channels.js` / `channels.json`) with logos and groups
- Concurrent stream health checker (`check_streams.py`) with source priority and TLS verification
- Static deployment (Vercel) with no backend

## Run locally

Serve the directory with any static server, then open it:

```bash
python -m http.server 8000
# http://localhost:8000
```

## Project layout

| Path | Purpose |
| --- | --- |
| `index.html` | Player UI and channel browsing |
| `channels.js`, `channels.json` | Channel metadata / playlist |
| `check_streams.py` | Concurrent stream availability checker |
| `android/` | Android companion shell |

## License

MIT — see [LICENSE](LICENSE).
