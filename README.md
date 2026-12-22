# GlyphGaze — Eye ASCII Studio

A tiny static, mobile-first webpage for generating animated ASCII-style eye art from a photo and recording a short WebM video.

## Run locally

Open `index.html` in Chrome/Edge. No installation, API key, hosting, upload, AI service, or backend is required.

## Deploy to Render

1. Create a GitHub repository and upload `index.html` and `README.md` to it.
2. In Render select **New → Static Site**, connect the repository.
3. Set Build Command to `echo ready` and Publish Directory to `.` (repository root).
4. Deploy. Static hosting may be free within Render's current included usage.

## How it works

Canvas draws sampled image pixels as changing ASCII glyphs. It introduces slight image drift and a blinking-like horizontal scan pulse. This is *not* an AI-generated realistic blink and does *not* infer eyelids from a single still photo. For true photorealistic blink, use a blinking source video or a more sophisticated face/eye animation model.

Uses `canvas.captureStream()` + `MediaRecorder` to export a WebM video. Browser support varies. No video is uploaded anywhere.
