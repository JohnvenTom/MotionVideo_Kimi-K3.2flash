---
workflow: hyperframes
flow: automation
storyboard: no
message: "MAKE IT MOVE. — a 15-second motion design showreel where one vermilion circle travels through seven craft worlds and returns as the final period."
destination: portfolio opening reel / studio pitch / social master
aspect: "16:9"
language: en
audience: creative directors, motion studios, design leads, brand commissioners
length: 15
angle: one continuous object and one disciplined print-to-CGI ink palette unify kinetic type, 3D chrome, real fluid simulation, particle morphing, Bauhaus geometry, optical distortion and a 3D letter corridor
---

# Brief — MAKE IT MOVE. (Showreel 2026)

## Intent (user request, preserved)

Create a bold, dynamic 15-second motion graphics showreel that feels like the ultimate portfolio piece of an exceptionally talented motion designer. Showcase kinetic typography, smooth transitions, 2D and 3D animation, abstract geometry, fluid simulations, particles, distortion, creative masking, compositing, lighting, depth, and seamless camera movement. Keep pacing fast, confident, visually surprising, and art-directed rather than a random collection of effects. Push creativity, polish, timing, and visual impact as far as possible.

## Locked decisions (stated by user)

- Length: 15 seconds exact (450 frames at 30 fps).
- Orientation: landscape 16:9 assumed from unspecified portfolio master (1920×1080, 30 fps).
- Voiceover and captions: omitted (not requested; type carries the message).
- All twelve requested technique families must be visible on screen, woven into one concept.

## Inferred / defaulted decisions (autonomous run — no stops requested)

- Route: `general-video` contract, executed with the unified `hyperframes` skill (`flow: automation`, `storyboard: no`).
- Creative concept: **the traveling vermilion circle**. It enters as a geometric counterweight in `MAKE`, floods the frame, dives into the viewer's eye, becomes the pupil inside a liquid-chrome torus, collapses through a fluid vortex into a particle singularity, condenses from 24,000 particles into a solid disc, splits into Bauhaus geometry, opens a rectangular tunnel into a 3D extruded `MOTION` letter corridor, and finally falls out of the exit portal as a chrome sphere that squashes into the **period** of `MAKE IT MOVE.`
- Bar grid: **120 BPM** → 15 frames per beat, 60 frames per bar. Scenes cut on exact bar lines at 0, 2, 4, 6, 8, 10, 12 s; finale lockup holds dead still from 13.0 to 15.0 s (2.0 s read).
- Palette / medium: screenprint + Swiss poster + studio CGI. Bone `#F2EFE8`, ink `#111113`, vermilion `#FF3B00`, cobalt `#1F48FF`; risograph overprint where vermilion and cobalt overlap; Archivo Black display + Inter 900/700 grotesk; 2.2% monochrome grain.
- Typography on screen (minimal, large, held cleanly):
  - S1: `MAKE` / `IT` / `MOVE.` (the period is the vermilion circle we enter)
  - S2: `MATTER` (flanking giant type + curved ring type `FORM · WEIGHT · LIGHT · SURFACE`)
  - S3: `FLOW` (fluid-filled stencil letterforms) + `FORCE · FRICTION · FORM` (32 px, held >1.2 s)
  - S4: `ENERGY` (formed purely by ~24,000 particles, held cleanly before disc collapse)
  - S5: `RHYTHM` (horizontal slice strips + diagonal RGB distortion band)
  - S6: 3D extruded letters `M O T I O N` forming the corridor itself
  - S7: `MAKE IT` / `MOVE` + vermilion circle period + `MOTION DESIGN · SHOWREEL 2026` (32 px, held >2 s)
- Transitions: 0 hard cuts between bars; every bar line is a motivated bridge-frame match:
  1. Zoom into the period dot → solid vermilion bridge → circular iris out to 3D chrome (`s1 → s2`).
  2. Dolly through chrome ring → cobalt portal circle expands to full frame → cobalt fluid blooms from zero dye (`s2 → s3`).
  3. Vortex suction collapses fluid and letters into a bone core on cobalt → exact same core on cobalt frame 0 of S4 explodes into particles and a bone color-flood (`s3 → s4`, match cut on fastest frame).
  4. Particles pack into a solid vermilion disc r=270 on bone → identical disc on bone at S5 frame 0 splits into geometry (`s4 → s5`).
  5. Geometric nested frames fly past camera into solid vermilion → identical vermilion bridge iris-opens into 3D letter corridor (`s5 → s6`).
  6. Camera dives into solid vermilion portal disc at end of 3D corridor → identical vermilion bridge iris-opens onto poster finale (`s6 → s7`).

## Sound

- HeyGen is not signed in and no local music model is installed; per `/hyperframes` sound rules no synthetic/code-written music or chimes are generated and no music-catalog track is fetched.
- Instead, a **measured foley sound-design pass** from HyperFrames' bundled real SFX library accompanies visible actions: bass impacts on slams, rotated whooshes on fast whips and camera dives, clicks/pops on geometric snaps, low glitch texture on the optical distortion sweep, and one trimmed cinematic riser cresting on the finale impact.
- Transients are placed from measured `hyperframes audio` onset data (first strong transient 1 frame after picture hit; riser peak aligned to payoff). Final audio loudness and timing are measured on the rendered MP4 and reported as measured (not heard).
- To add a licensed music bed later: drop an MP3/WAV into `assets/` and place an `<audio id="bgm" ... data-track-index="20">` on `index.html` at volume ~0.18 with ducking under the foley hits.

## Assets

- Local vendored `assets/vendor/three.min.js` (r160) and `assets/vendor/gsap.min.js` (3.14.2): zero runtime CDN fetches.
- Bundled fonts: `Archivo Black` (weight 400), `Inter` (400/700/900).
- Bundled real SFX files copied into `assets/sfx/`: `impact-bass-1`, `whoosh`, `pop`, `click`, `glitch-3`, `riser`, `whoosh-cinematic` (pre-existing local HyperFrames library files; `whoosh-short` excluded because byte-identical to `whoosh`, `impact-bass-2` excluded for source clipping).
- No external images, footage, logos, or personal media supplied.

## Run shape and review

- Build all scenes in one context, run `check --json` to 0 errors, review every seam frame and `snapshot --review` sheets, write `REVIEW.md`, open `preview --background --no-open` and verify HTTP 200, then render single-worker `delivery` MP4 to `renders/MAKE_IT_MOVE_showreel.mp4`, decode frames to verify picture, measure audio with `audio` CLI, and deliver both the MP4 and Studio preview link.
