# 0004: Load images over the home network

- Status: Proposed
- Date: 2026-12-22

## Context

The loader needs a way to put images into Art Mode. The open-source Python library [`samsungtvws`](https://github.com/xchwarze/samsung-tv-ws-api) lists full Art Mode support, including uploads. It is a community project, not a Samsung one. [Another project](https://github.com/ow/samsung-frame-art) uses it to upload to 2020, 2021 and 2022 Frames.

The target TV is a 2025 model. The owner of a 50" Frame whose model code (LS03F, `25_PTM_FTV`) points to 2025 [reports that uploads work](https://github.com/NickWaterton/samsung-tv-ws-api/issues/33), but only after a small code change: the TV says it is on standby while showing art, so the library wrongly concludes that Art Mode is off. That report is about a variant of the library maintained by Nick Waterton.

## Proposal

Write the loader in Python using `samsungtvws`. Before building it, upload one image to the actual TV as a test, and use that to choose between the main library and the Waterton variant.

## Consequences

- Loading can be automatic, after the connection is approved on the TV.
- The loader must run on the same network as the TV. The library warns that connections across subnets may fail.
- A Samsung software update could break it. Loading by hand is the fallback.
- Python is the natural choice for the scraper too, though the two tools don't have to share a language.
