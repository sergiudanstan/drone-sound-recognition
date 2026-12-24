# Drone Sound Recognition Dashboard

[![CI](https://github.com/sergiudanstan/drone-sound-recognition/actions/workflows/ci.yml/badge.svg)](https://github.com/sergiudanstan/drone-sound-recognition/actions/workflows/ci.yml)
[![CodeQL](https://github.com/sergiudanstan/drone-sound-recognition/actions/workflows/codeql.yml/badge.svg)](https://github.com/sergiudanstan/drone-sound-recognition/actions/workflows/codeql.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/sergiudanstan/drone-sound-recognition/badge)](https://scorecard.dev/viewer/?uri=github.com/sergiudanstan/drone-sound-recognition)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Interactive browser dashboard for exploring how drone-like acoustic signatures can be recognized from microphone input, an uploaded audio file, or a synthesized drone sound.

**[Open the educational audio dashboard](https://sergiudanstan.github.io/drone-sound-recognition/)** · [Releases](https://github.com/sergiudanstan/drone-sound-recognition/releases)

> Exploratory audio-visualization demo, not a validated detection, surveillance or safety system. The displayed evidence strength is illustrative and does not establish a drone's identity, position or intent.

## Project structure

- `index.html`: interface and controls.
- `styles.css`: dashboard presentation.
- `app.js`: browser audio and canvas implementation.
- `tests/smoke.mjs`: browser integration checks using simulated input.

## Privacy and permissions

The application code processes microphone input and chosen audio files in the browser, with no server-side audio processing or upload endpoint in this repository. Microphone access requires browser permission; use the Stop control to end a session. Choose files you are authorized to use, and do not record other people without permission. The hosted page itself is served by GitHub Pages.

## Quick start

```bash
python3 -m http.server 5174
```

Open `http://127.0.0.1:5174` from this folder.

## Notes

- The dashboard uses the Web Audio API and canvas visualizations.
- The output is framed as evidence strength, not a definitive drone detector.
- Microphone access requires a secure browser context; `localhost` and `127.0.0.1` satisfy that requirement in modern browsers.
- MATLAB was not needed for this version because the recognition logic is implemented directly in the browser for live interaction.

## Development

```sh
npm ci --ignore-scripts    # test tooling only (playwright-core)
npm test                   # headless Chrome smoke test
```

The test serves the folder locally, grants the microphone permission to the browser context and replaces `getUserMedia` with a synthetic oscillator stream, so it does not need a real microphone or a permission prompt. It exercises the simulated-drone path and the (stubbed) microphone path. It needs Google Chrome (`PW_CHANNEL=chromium` for Playwright's Chromium).

See [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md) and [CHANGELOG.md](CHANGELOG.md).
