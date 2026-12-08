# DEEPVORA AI CAPTIONS — Beta

A creator-first caption editor prototype.

## Included in this build
- Responsive dark/gold dashboard
- Video/audio upload and preview
- Browser-side Whisper transcription (first run downloads model assets)
- Auto / English / Telugu language selection
- Editable transcript
- Four caption preview styles and basic size/position controls
- SRT and TXT export

## Important current limitations
- This is a frontend beta, not a production FluxoCut-equivalent yet.
- Whisper tiny is a lightweight model; mixed Telugu-English transcription quality can vary.
- The current caption timing is phrase/chunk-level, not precise word-by-word timing.
- MP4 rendering, timeline editing, word-level karaoke highlighting, accounts, cloud processing and production hosting are not included yet.
- Browser support and available memory affect transcription. Use a modern desktop browser and shorter clips for best results.

## Run locally
Open `index.html` in a modern browser with internet access. Some browsers restrict ES modules on file:// URLs; if so, run a local static server:
`python -m http.server 8000`
Then open `http://localhost:8000`.

## Publish free with GitHub Pages
1. Create a GitHub repository named `deepvora-ai-captions`.
2. Upload `index.html` to the repository root.
3. In Settings → Pages, select Deploy from a branch, choose `main` and `/root`.
4. Save and wait for GitHub Pages to publish.
5. Connect a custom domain later through Pages settings and your domain registrar.

This project is a prototype. Before public launch, add file-size limits, robust error handling, browser/device testing, privacy terms, accessibility, and a production-grade transcription/export pipeline.
