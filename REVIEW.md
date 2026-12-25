# REVIEW — MAKE IT MOVE. (15 s Showreel)

## Creative calls and directions not built

**Chosen concept:** *the traveling vermilion circle*. A single flat `#FF3B00` disc is introduced inside `MAKE`, floods the frame into `IT`, returns as the period of `MOVE.`, and is then physically followed through six craft worlds on exact 120 BPM bar lines (every bar = 60 frames at 30 fps) until it lands back as the period of `MAKE IT MOVE.` at 12.56 s and holds a completely still poster from 13.00–15.00 s.

- Medium: Swiss screenprint poster meeting studio-lit liquid chrome and wet pigment CGI — bone `#F2EFE8`, ink `#111113`, vermilion `#FF3B00`, cobalt `#1F48FF`; static seeded print grain overlay (5.5% multiply, identical on both sides of every bridge frame so seam pixels still match); Archivo Black 400 display (`ReelDisplay`), Inter 700 (`ReelSans`).
- Techniques integrated (all user-requested families): kinetic typography (sliced/sheared `MAKE`, slit-rise letters, subline wipes), smooth motivated transitions (bridge-frame iris, zoom-through dot, cobalt portal, vortex-to-big-bang match, particle-disc match, square tunnel, 3D portal exit), 2D + 3D animation (DOM/SVG choreography + Three.js PBR sculptures and extruded letter corridor), abstract geometry (quarter-circle splits, checkerboard, Bauhaus pinwheel/grid, nested 3D square frames), fluid simulation (real precomputed 128×72 Navier–Stokes stable-fluids solver: semi-Lagrangian advection, 18 Jacobi pressure iterations, vorticity confinement, 121 RGBA snapshot frames blended at 60 Hz in shader), particles (24,000 WebGL points advected by an analytic divergence-free ABC flow field, morphing onto pixel-sampled `ENERGY` targets then packing to r=270 disc), distortion (spiral vortex UV warp, RGB channel-split scan band adapted from registry `scan-band`, chromatic fringes in S2/S6 dives), creative masking (CSS `mask-image` stripe slicing, SVG even-odd iris holes, WebGL `FLOW` letter stencil with computed keyline stroke), compositing (`mix-blend-mode: difference` binary inversion blocks, multiply grain, risograph contour overprint, multi-layer canvas/DOM/SVG stacking), lighting & depth (custom PMREM softbox environment with warm key/cool rim/overhead strips, clearcoat lacquer, soft contact shadows, HalfFloat render-target radial motion blur + ACES post in corridor, depth-of-field point size/alpha in particles, studio fog), seamless camera movement (continuous dolly dives in S1/S2, curved S-curve slalom in S6 that threads two `O` counters dead-center).
- Directions considered and not built: (1) dark neon shader-glitch reel — relies on defaults banned by `SPEC.md` (dark void, neon glow, generic RGB glitch everywhere); (2) paper collage / stop-motion cutout reel — weaker fit for real 3D PBR lighting and fluid surface shading; (3) pure type-only Swiss reel — wouldn't showcase 3D, fluids, and particles natively.
- Sound: no HeyGen sign-in and no local music model (`auth status` `configured: false`), so per `/hyperframes` sound rules **no code-synthesized music, chimes, or tones** were made. Placed **24 real foley SFX clips** from HyperFrames' bundled library (`impact-bass-1`, `whoosh`, `whoosh-cinematic`, `pop`, `click`, `glitch-3`, `riser`). Excluded `whoosh-short` (byte-identical to `whoosh`) and `impact-bass-2` (source clipping). Transients placed from measured `hyperframes audio` onsets: bass/click/pop transients land one frame (+0.033 s) after picture hits (`mediaStart = onset - 0.033`); `whoosh-cinematic` swell peaks on the 6.00 s particle burst; the single `riser` is trimmed to `mediaStart=0.865 s` (source active window 0.865–4.52 s, peak at 3.472 s, silence after 4.52 s) so its peak lands at **12.50 s** exactly on the chrome-ball impact. SFX assigned greedily to 4 non-overlapping lanes (2–5).

## What was measured and inspected

- `hyperframes check --json` on final composition: **ok = true, 0 errors and 0 warnings in every section** (`lint`, `runtime`, `layout`, `motion`, `contrast`, `craft`, `audio`). No warnings kept on purpose.
- `hyperframes snapshot --review`: `review-beats.jpg` (14 scene start/mid frames), `review-seam-01..06.jpg` (5-frame strips across each bar-line cut at −0.2, −0.1, 0, +0.1, +0.2 s), and `review-phone.jpg` (360 px width) all opened and inspected.
- Extra targeted snapshots inspected at exact bridge and mid-move instants (`1.97/2.0`, `3.97/4.0`, `5.97/6.0`, `7.92/8.0`, `9.9/10.0`, `11.82/11.95/12.0`, plus hero peaks).
- Beat-frame descriptions (stranger's-eye read of each frame in `review-beats.jpg`):
  1. 0.3 s — Huge black `MAKE` sliced into horizontal bands sliding over each other, a vermilion disc at its right, black and cobalt bars on bone paper.
  2. 1.0 s — Giant black `IT` over an offset cobalt square on solid vermilion with a dashed black arc circle around it.
  3. 2.3 s — Liquid-chrome twisted knot cradling a glossy red sphere inside thin metallic rings and a circular text ring, above black `MATTER` on warm white.
  4. 3.0 s — The chrome/red sculpture rotated with new specular streaks, `MATTER` and a red diamond below.
  5. 4.3 s — `FLOW` letterforms filled with red, white and cobalt liquid marbling and thin bone outlines on solid cobalt.
  6. 5.0 s — `FLOW` holding still while red and bone fluid swirls inside its letters, `FORCE · FRICTION · FORM` below.
  7. 6.3 s — A dense cloud of thousands of black, vermilion and cobalt beads swirling in 3D space on bone.
  8. 7.0 s — Those beads gathered into the readable word `ENERGY` surrounded by a halo ring of loose particles.
  9. 8.3 s — Bauhaus poster: black `RHYTHM`, cobalt half-disc, blue/black checkerboard, black squares, vermilion ring and rhythm bars on bone.
  10. 9.0 s — Bone `RHYTHM` on ink black with a dark diagonal scan band and inverted geometric blocks below.
  11. 10.3 s — Inside a bright gallery corridor (blue walls, red fins, ceiling light strips, glossy floor), a giant red `M` rushing past left and a chrome `O` ring framing a red portal circle ahead.
  12. 11.0 s — Camera passing a red `I` monument on the left while flying toward a chrome `O` gate and blue `N`.
  13. 12.3 s — Poster in progress: `MAKE IT` above rising `MOVE` letters, a chrome ball dropping through the air, cobalt slash emblem at top-right.
  14. 13.5 s — Finished poster: `MAKE IT` / `MOVE` with vermilion period, cobalt slash monogram, and `MOTION DESIGN · SHOWREEL 2026` between two ink rules.

## Review findings and fixes applied

- **P0 · S4 shader link error:** vertex default `highp` vs fragment `mediump` on `u_disc` -> set fragment `precision highp float`. Verified render.
- **P0 · S6 camera clipping letters:** initial waypoints used letter X centers (`letterX`), putting camera inside slalom letters -> waypoints now put camera on the *opposite* side (`±0.95`) and `0` at `O` gates, with smoothstep interpolation that stays within safe side lanes and threads `O` centers at `x=0`. Verified at 10.25–11.45 s.
- **P1 · S2 sculpture overlapped `MATTER` and reflected too much black:** outer rings/knot scaled & re-centered to (960, 400), orbit ring tightened to r=402, brighter silver environment panels added -> knot now fills ring cleanly above `MATTER`.
- **P1 · S3 fluid saturated to dark maroon:** high continuous dye injection over-saturated both dyes -> reduced source injection & dissipation, separated lanes, and replaced color model with vivid vermilion/bone suminagashi ribbons + thin ink contour lines. Also widened dye sampling into letters (`fuv` zoom 0.70).
- **P1 · S5 muddy gray squares & cluttered wedges:** difference squares had opacity <1 producing gray blocks -> pure opacity 1 in a dedicated lane below `RHYTHM`; quarter-circle wedges now burst out and clear by 0.30 s; S5 frame 0 gated to exact bone + r=270 disc so S4→S5 pixels match.
- **P1 · S6 bridge tint and floor sliver at exit:** corner vignette tinted final vermilion and a floor strip remained at 11.85 -> vignette fades out by 1.74 s and an opaque CSS `#FF3B00` exit iris covers 100% by local 1.84 s (`11.84–12.00` pure bridge).
- **P1 · S3 vortex end snap:** cubic hole closure left a large white remnant at 5.9 s -> constant-speed linear hole closure (`cE = cU`) from 1.58–1.92 s.
- **P1 · S7 missing space, minus-sign emblem, smudge shadow, ball arc too compressed:** space span had cancelling negative margin -> fixed `0.30em` space with `white-space: pre`; slash rotated `-28°` into a monogram cut; removed floating gray shadow ellipse; ball arc changed to `pow(u, 1.55)` from y=24 so flight is visible through frame.
- **P2 · Subline phone readability:** 32 px sublines were ~6 px at 360 px width -> raised both sublines to 46 px and adjusted mask/rule positions; S7 period diameter tuned to 168 px and nudged to baseline.
- Defaults check: no dark voids with centered tiny objects, neon glow/bloom orbs, purple gradients, glass cards, serif italics, numbered `01` labels, mono HUD labels, pills, corner labels/brackets, corner logo, cross-dissolves between worlds, or post-landing text drift on final holds. S5 uses two chromatic fringe tints (`#FF3B00` and brightened cobalt `#5B78FF`) strictly inside the moving scan band.

## Weakest shot / what would change with more time

S5 packs Bauhaus split, stripe-mask `RHYTHM`, shutter inversion, scan band, difference blocks and square tunnel into 2.0 s — deliberately the fastest, densest bar of the reel, and slightly less contemplative than the cleaner S2/S3/S6 bars. With more time I would test moving `RHYTHM` to a 4-beat extended phrase or giving the scan band a second slower return pass so the chromatic band gets an extra 0.2 s of screen dominance. With more time I would also add a licensed 120 BPM music bed from the HeyGen catalog (after sign-in) or an original licensed track and sidechain-duck the foley mix.

## Post-render verification (measured on `renders/MAKE_IT_MOVE_showreel.mp4`)

Audio was **measured instrumentally and not heard by ear** (per workflow rules, loudness, peak and transient alignment are stated as measurements, not subjective listening judgments).

- Render path: `hyperframes render --quality delivery --workers 1 --fps 30` — 450 frames captured and encoded in 1m 24.1 s (`screenshot capture · hardware gpu`, capture 1m 8.7 s, encode overlapped, assemble 0.4 s).
- `ffprobe`: container duration **15.000000 s**, size **27,514,869 bytes (26.2 MB)**; video **H.264, 1920×1080, yuv420p, r_frame_rate 30/1, nb_frames 450**, mean bitrate 14.67 Mbps; audio **AAC stereo, 48000 Hz**.
- Audio loudness / peaks (`hyperframes audio` on MP4): **−14.0 LUFS integrated**, −12.9 LUFS short-term max, sample peak **−1.0 dB**, true peak **−1.0 dBTP**, clipping count **0**. This hits the −16 to −14 LUFS social range and ≤−1 dBTP ceiling without a music bed. Decoded audio length = 15.000 s. Impact-window RMS peaks measured at ~`6.04 s` (target 6.033), `8.58 s` (target 8.553), `12.55 s` (target 12.533); 5 ms onset detector found transients at `8.555 s` and `12.535 s` (+2 ms vs intended +33 ms post-picture offset). A few early hits had overlapping whoosh/pop beds already above the fixed onset threshold, so windowed RMS peaks (all with strong lift ratios 1.9–1000× over pre-window) confirm sound presence and timing at all six impact bars. Audio is intentionally percussive foley with breathing room between hits rather than a continuous music bed; there is no licensed music track (HeyGen not signed in, no local music model).
- Decoded video inspection: two 12-frame contact sheets decoded directly from the MP4 (`select` + `tile`) opened and visually inspected — sharp typography, exact palette, chrome highlights and period lockup all intact after H.264 encoding.
- Full-video frame audit: decoded all **450 frames** at 160×90 grayscale -> every frame non-empty (`minMeanLuma = 14.32` during S5's intentional ink-black shutter cover). Frames `390..449` (13.00–15.00 s final poster hold) have mean frame-to-frame luma difference **0.0008 / 255** (max 0.021 — H.264 quantization noise only), confirming the 2.0 s poster is genuinely dead still.
- Encoded-MP4 seam pixel continuity (last frame of outgoing bar vs first frame of incoming bar, full-res 1920×1080 RGB):
  - 2.00 s (frames 59→60): mean abs RGB diff **0.00**, 0.000% pixels diff >24.
  - 4.00 s (frames 119→120): mean abs RGB diff **0.00**, 0.000% pixels diff >24.
  - 6.00 s (frames 179→180): mean abs RGB diff **0.02**, 0.013% pixels diff >24 (bone singularity core anti-aliasing).
  - 8.00 s (frames 239→240): mean abs RGB diff **0.11**, 0.122% pixels diff >24 (vermilion disc edge codec rounding).
  - 10.00 s (frames 299→300): mean abs RGB diff **0.00**, 0.000% pixels diff >24.
  - 12.00 s (frames 359→360): mean abs RGB diff **0.00**, 0.000% pixels diff >24.

## Known environment notes

- HyperFrames plan/usage check returns `{"status":"unknown","reason":"consent_required"}` (not signed in for usage reporting; not bypassed with `--allow`).
- `doctor` flags host available RAM low (many IDE Java processes hold ~31 GB); rendering succeeded first try on 1 worker without closing user applications. FFmpeg/FFprobe 9.1 portable binaries live outside the project (`~/hyperframes-tools/...`) and are passed via `HYPERFRAMES_FFMPEG_PATH` / `HYPERFRAMES_FFPROBE_PATH`.

