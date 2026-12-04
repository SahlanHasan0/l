# Sahlan Hasan — HOLOCORE V15 Ultimate Motion Edition

This package preserves the V15 layout, content, startup sequence, Identity File rotation, 5D cube, particle/neural backgrounds, project interactions, article archive, dark/light themes, and all existing visual styling.

## What was fixed

- **Desktop motion preference conflict:** the previous V15 source used multiple `prefers-reduced-motion: reduce` CSS blocks and JavaScript checks. When a desktop OS/browser reported reduced motion, those rules disabled nearly all CSS keyframes, stopped GSAP/ScrollTrigger setup, and disabled pointer-driven effects. This could explain why desktop looked static while a phone with a different OS motion setting still animated.
- **Full motion is now the default** on desktop and mobile, regardless of the OS flag, so the intended V15 animation system appears consistently.
- Removed the visible Full Motion / Reduced Motion control. Full Motion is always enabled, and any old saved reduced-motion choice is cleared on page load.
- Added a fallback CDN sequence for GSAP and ScrollTrigger: jsDelivr first, cdnjs second.
- Added native IntersectionObserver/Web Animations API scroll-reveal fallback if both GSAP CDNs are unavailable or blocked.
- Improved canvas frame scheduling by using a single requestAnimationFrame loop with an elapsed-time frame gate instead of a `setTimeout` followed by another `requestAnimationFrame` (double-scheduling).
- Reused research-field line buckets across frames to reduce short-lived allocations and garbage-collection spikes.
- Increased animation frame targets while preserving particle counts, 5D geometry, visual effects, and existing canvas detail.

## Upload to GitHub Pages

Upload the contents of this folder to the repository's publishing root:

- `index.html`
- `README.md`
- the complete `assets/` folder

Do not upload the outer folder as a nested directory. Preserve any existing `CNAME`, `.github/` workflows, and repository-specific configuration files.

## Motion behavior

- Full Motion is always enabled by default.
- There is no visitor-facing motion toggle; the separate audio mute control remains available.
- Any legacy saved reduced-motion choice from earlier builds is cleared on page load.

## External dependencies

- GSAP 3.15.1 and ScrollTrigger 3.15.1 are loaded from jsDelivr, with cdnjs fallback.
- tsParticles and Font Awesome remain external CDN dependencies from the original V15 source.
- No backend, Node.js, build process, or separate local CSS/JS files are required.

## Testing note

This build receives static validation for script syntax, style parsing, duplicate IDs, local asset references, JSON-LD, and ZIP integrity. Live rendering and real-device GPU/audio behavior should still be confirmed in the target desktop browser and phone after publishing.

## Identity File reveal timing fix

This build corrects the startup handoff: the Identity File's 360-degree activation and identity audio begin before the hero reveal event, and the hero visual now enters at the start of the hero animation rather than at the final beat. The Identity File is therefore visible during its full activation turn instead of appearing after the animation has mostly completed. The native fallback follows the same timing. All other V15 Ultimate features and assets are retained.
