# Sahlan Hasan — HOLOCORE V15

V15 restores the **V13 homepage design** while keeping the full-screen HOLOCORE initialization page. It does not apply the V14 site-wide glassmorphism layer.

## What changed

- Homepage content, section styling, 5D cube, portrait Identity File, animations, GSAP/ScrollTrigger, particle/neural backgrounds, projects, archive, FAQ and contact are based on V13.
- The initial HUD remains full-screen and dark, with the V14-style refined startup panels and hand cue below the Initialize button.
- Scrolling is locked while the startup gate is visible; the boot footer no longer advertises scrolling. Normal page scrolling returns after the boot sequence completes.
- FAQ question typography uses natural word spacing. Individual hover-word spans no longer get distributed across the row as separate flex columns.

## Deploy

Upload the contents of this folder to the root of the GitHub Pages repository: `index.html`, `README.md`, and the full `assets/` folder. No build step, Node.js, backend or separate local CSS/JS files are required. GSAP/ScrollTrigger and the particle library load from CDN.

## Audio

The visitor must press **TAP TO INITIALIZE** once to unlock sound in browsers that block audible autoplay before interaction.
