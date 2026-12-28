# 0003: Fit images to the 65" Frame

- Status: Accepted
- Date: 2026-12-22

## Context

The artwork must fit the 65" Frame. Samsung [recommends 3840 × 2160](https://www.samsung.com/au/support/tv-audio-video/using-art-mode-on-the-samsung-frame-tv/) for Frames of 43" and larger, which is 16:9.

Few artworks are exactly that shape. These counts come from the National Gallery of Art's data on 2026-12-22, using the main open-access image of each work. "4K" means at least 3840 px wide after cropping.

| Most of the image that may be cropped | Paintings (of 2,937) | Paintings in 4K | All works in 4K (of 63,912) |
| --- | --- | --- | --- |
| 2% | 26 | 25 | 291 |
| 5% | 70 | 69 | 685 |
| 10% | 141 | 140 | 1,614 |
| 20% | 404 | 399 | 6,239 |

"All works" includes prints, drawings and photographs of objects, many of which won't suit a wall. Some images may include a frame or background, which the data doesn't show.

## Decision

- Save every image as a 3840 × 2160 JPEG.
- Accept an image only if at most 10% of its area would be cropped.
- Never stretch or enlarge an image.

## Consequences

- Artworks fill the screen with little missing.
- Most artworks are rejected, including nearly all portraits.
- A centred crop can still cut something important, so crops need a quick look before loading.

## Alternatives considered

- **Crop up to 20%.** More art qualifies, but more of each picture is cut off.
- **Show the whole artwork with a mat around it.** That loses nothing and opens up far more art, but the picture no longer fills the screen.
