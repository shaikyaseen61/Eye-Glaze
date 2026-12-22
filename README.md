# Eye-Glaze — Eye ASCII Animation Studio

[Live website & version selector](https://eye-glaze.onrender.com/)

## Version history

| Version | Live demo | Source | Highlights |
| --- | --- | --- | --- |
| **V2.0 — Latest** | [Launch V2.0](https://eye-glaze.onrender.com/V2.0/) | [V2.0 source](V2.0/index.html) | Eye detection with manual crop fallback, six cinematic presets, secret message mode, social-media aspect ratios, MP4/WebM export depending on browser support |
| **V1.0 — Original** | [Launch V1.0](https://eye-glaze.onrender.com/V1.0/) | [V1.0 source](V1.0/index.html) | Original standalone ASCII image animation prototype with four colour modes |

The original V1.0 HTML is preserved without modification. New releases live in their own version directories so visitors can compare them.

## Run locally

Open the root `index.html` in a browser to select a release, or open the HTML file inside a version folder. V2 auto-detection loads a MediaPipe runtime and model from public CDNs; manual cropping does not require it. No paid AI API or backend is needed.

## Hosting

The repository is deployed as a Render static site from the `main` branch. The root directory contains the version selector and both version folders. Browser video recording and export formats depend on device capabilities. Eye-Glaze creates stylized animations; it does not generate anatomically realistic blinking from a still photograph.
