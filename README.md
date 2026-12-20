# sleep-noise-library

Recorded places for the Sleep Noise app (Android), served straight from this repo through the jsDelivr CDN.
Every file is CC0, public domain, PDM or CC BY; see `CREDITS.md` and `LICENSES.md`.

## Layout

```
manifest.json                       places, sounds and starting points the app reads (schema 1)
places/<id>/sound.opus              48 kHz stereo Ogg Opus, 64 kbps VBR, loudness-matched (-20…-25 LUFS)
places/<id>/loop.mp4, poster.jpg    8 s silent video loop for the Place page (daytime), where licensed
places/<id>/photo.jpg               place photo (the app also ships these, for offline use)
CREDITS.md, LICENSES.md             per-file attribution (generated)
```

Built by `redesign/sleep-noise/kit/build_library.py` in the app repo, which also writes the app's offline
snapshot (`assets/catalog.json`) from the same data, so the two never drift.

## CDN URLs

```
https://cdn.jsdelivr.net/gh/xdevsoft0/sleep-noise-library@<tag>/manifest.json
https://cdn.jsdelivr.net/gh/xdevsoft0/sleep-noise-library@<tag>/places/fire/sound.opus
```

jsDelivr caches tagged files forever: add or change media, rebuild, commit, push a new tag (`v2`, `v3`…) and
bump `AppConfig.libraryRef` in the app. The app downloads `manifest.json` (ETag-cached), then each `file`
relative to the same base, and checks `bytes` and `sha256` before using it. Files must stay under 20 MB.
