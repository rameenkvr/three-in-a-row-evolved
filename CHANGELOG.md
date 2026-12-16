# Changelog

## 5.0 — GitHub release
- Split HTML, CSS, JavaScript and soundtrack assets.
- Added custom SVG logo and favicon, saved theme selection, documentation and deployment setup.
- Retained V4 audio, gameplay modes, AI, XP and celebrations.

### Validation
Chromium in-memory preview passed Classic win/draw, Vanish removal, Hard AI response, all three embedded MP3 playback tests, theme switching, Blitz timeout and 390px mobile width. JavaScript syntax passed Node check. Direct file/HTTP navigation was blocked in the test environment, so deployed asset loading and storage persistence still require a smoke test after publishing. Audio listening quality was not independently assessed.
