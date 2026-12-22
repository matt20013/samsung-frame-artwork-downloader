# 0002: Collect from open-access galleries

- Status: Proposed. That art comes from galleries is decided; which galleries, and how, is not.
- Date: 2026-12-22

## Context

Several large galleries publish catalogue data for programs to use, so the scraper may not need to pick apart web pages. The image must also be large enough for a 4K screen.

| Gallery | Access | Suitability |
| --- | --- | --- |
| [National Gallery of Art, Washington](https://github.com/NationalGalleryOfArt/opendata) | Downloadable data files | Lists each image's pixel size and open-access status, so candidates can be picked before downloading |
| [Cleveland Museum of Art](https://openaccess-api.clevelandart.org) | API with a CC0 filter | Lists pixel sizes. JPEGs are about 3400 px on the long side, just under 4K; larger files are TIFF |
| [The Met](https://metmuseum.github.io) | API, no key, 80 requests a second | Doesn't list pixel sizes, so each image must be checked |
| [Rijksmuseum](https://data.rijksmuseum.nl/tutorials/search/) | Search API, no key | Image size and licence filtering still to be checked |
| [Art Institute of Chicago](https://api.artic.edu/docs/) | API, no key, 60 requests a minute | Documentation allows public-domain images up to 1686 px wide, too small for 4K |

## Proposal

Use galleries' published data and open-access images only. Start with the National Gallery of Art, then add Cleveland and the Met. Leave out the Art Institute of Chicago.

## Consequences

- Reuse rights are clear, and the scraper is less likely to break when a website is redesigned.
- Modern works still in copyright will mostly be missing.
- Galleries without open data, however good their collections, are excluded unless this is revisited.
