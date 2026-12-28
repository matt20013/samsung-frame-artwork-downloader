# Architecture decision records

Each record covers one decision. **Accepted** means Matt has decided it. **Proposed** means it is a recommendation awaiting a decision.

| ADR | Decision | Status |
| --- | --- | --- |
| [0001](0001-separate-scraper-and-loader.md) | Build a scraper and a loader as separate tools | Accepted |
| [0002](0002-use-open-access-galleries.md) | Collect from open-access galleries, starting with the National Gallery of Art | Proposed |
| [0003](0003-fit-images-to-the-65-inch-frame.md) | Produce 3840 × 2160 images, cropping at most 10% | Accepted |
| [0004](0004-load-over-the-local-network.md) | Load images over the home network with `samsungtvws` | Proposed |

## Open questions

- **Where does it run?** A Mac run by hand, or something always on that refreshes the art on a schedule. The loader must be able to reach the TV on the home network.
- **Does uploading work on this TV?** It is a 2025 model, and loading relies on an unofficial interface. See [0004](0004-load-over-the-local-network.md).
