# 0001: Build a scraper and a loader as separate tools

- Status: Accepted
- Date: 2026-12-22

## Context

The project has to acquire gallery images and get them onto the TV. These jobs depend on different things: one on gallery websites, the other on a TV on the home network.

## Decision

Build two tools: a scraper to acquire the images, and a loader to put them on the TV.

The proposed link between them is a library folder holding each finished image and a small record of its title, artist, gallery, source link and licence.

## Consequences

- Images can be reviewed, or removed, before they reach the TV.
- Either tool can be replaced without changing the other. If loading over the network fails, the images can still be loaded by hand.
- The loader has to remember what it has already loaded, to avoid duplicates.
