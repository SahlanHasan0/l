# Sahlan Hasan — Portfolio V6 / Holographic Interface

This release keeps the V5 hero direction and adds a futuristic boot sequence, a projected five-dimensional hypercube, a circular identity portrait with a short startup rotation, and an optional soundtrack system built from the audio files supplied for this site.

## What's new

- Full-screen 0–100 boot loader with a circular progress ring and the supplied loading effect.
- Custom Canvas projection of a 5D hypercube (32 vertices / 80 edges) replacing the old rotating orbital-circle / dodecahedron motif.
- Portrait image becomes circular in the identity frame and performs a one-time cyberpunk rotation during the identity intro cue.
- Audio sequence: loading cue → identity activation sound → looping ambient soundtrack.
- Persistent bottom mute/unmute control. Sound playback is attempted on page load; browsers that block audible autoplay require one tap on the bottom audio control.
- Insights publisher is removed. Existing article content remains in a read-only archive with search and share; no edit or delete controls or write operations remain.
- The nav monogram now uses the supplied portrait thumbnail, and the nav status line is replaced with a short cyberpunk quote.
- The original profile information, projects, timeline, skills, testimonials, FAQ, links, theme switcher, project modals, and GitHub Pages layout are retained.

## Files

- `index.html` — complete static website.
- `assets/sahlan-portrait.webp` — profile photo supplied for the redesign.
- `assets/boot-sequence.wav` — supplied loading sound, normalized for audibility and padded to align with the boot meter.
- `assets/identity-activation.mp3` — supplied portrait/identity activation sound.
- `assets/ambient-soundtrack.mp3` — supplied looping ambient soundtrack.

## Deploy to GitHub Pages

1. Extract the ZIP.
2. Upload `index.html`, `README.md`, and the entire `assets` folder into the root of your repository.
3. Commit the files and enable GitHub Pages under **Settings → Pages**.

## Audio autoplay note

Browsers commonly block audible autoplay on a first visit. The site attempts the loading cue automatically. When the browser blocks it, visitors can tap the floating audio button at the bottom to start the identity sound and ambient loop. The same button mutes/unmutes playback at any time. The soundtrack is user-provided; keep the source files or replace them with audio you have permission to publish.

## Notes

- No audio begins after the user mutes it.
- Ambient playback pauses while the tab is hidden and resumes when the visitor returns, if sound remains enabled.
- The boot sequence is visual and timed; it does not claim to measure download progress of all external resources.
- The article archive reads Firebase articles if Firebase config is provided; otherwise it shows the bundled sample articles. Publishing, editing, and deleting are intentionally disabled in this release.
- Public client-side websites cannot prevent visitors from inspecting HTML, CSS, or JavaScript.
