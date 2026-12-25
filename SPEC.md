# SPEC — MAKE IT MOVE. (15 s Motion Design Showreel)

```text
GOAL:    Make a creative director think "I want to hire whoever directed this" within 3 seconds and still be watching the poster at 15.0.
OUTPUT:  HyperFrames, 1920×1080, 30 fps, H.264 MP4 (yuv420p, high quality CRF 16) + real measured foley SFX.
TIME:    15.0 s × 30 fps = 450 frames (0..449). 120 BPM → 1 beat = 0.5 s = 15 frames; 1 bar = 2.0 s = 60 frames.
         Scenes occupy exact bars: S1 [0,60), S2 [60,120), S3 [120,180), S4 [180,240), S5 [240,300), S6 [300,360), S7 [360,450).

LOOK:
  Medium: contemporary Swiss screenprint poster colliding with studio-lit liquid chrome and wet pigment CGI.
          The frame behaves like a physical print/plate object: plates flood, masks cut, ink overprints, geometry is die-cut.
  Grounds (alternate by bar, never two murky dark bars in a row):
    S1 Bone #F2EFE8 → Vermilion #FF3B00 flood at local 0.56 s.
    S2 Bone #F2EFE8 studio field with warm radial falloff (#FAF7F0 center → #E6E0D2 edge).
    S3 Cobalt #1F48FF exact flat ground (pure #1F48FF when dye=0 so S2 cobalt bridge matches to the byte).
    S4 Starts Cobalt #1F48FF at frame 0 (matches S3 singularity field), bone #F2EFE8 shockwave flood by local 0.28 s.
    S5 Bone #F2EFE8 for 0.00–0.48 s, Ink #111113 from internal beat cut 0.50–2.00 s (tunnel frames in ink/vermilion/cobalt/bone).
    S6 Vermilion/cobalt/ink studio corridor in WebGL (warm key light on bone floor, vermilion lacquer & chrome letters; ends full-frame #FF3B00 portal).
    S7 Bone #F2EFE8 poster field with 2 px ink structural rules (not HUD corner brackets).
  Inks: Ink #111113 (structural type/shapes), Vermilion #FF3B00 (the circle protagonist + one focal accent per frame),
        Cobalt #1F48FF (secondary accent and overprint plate; vermilion+cobalt overprint → #3B1B3A deep plum-black, never purple gradient).
  Texture: 2.2% deterministic monochrome grain (canvas/shader hash of pixel + floor(t*24) so grain is seek-deterministic), halftone dot
           shading only inside fluid overprint zones, no glassmorphism, no neon bloom, no lens flares.
  Typography:
    Display: "Archivo Black", weight 400 (never synthetic 900), tracking −0.055em, line-height 0.86.
    Secondary: "Inter", weight 900 (hero support) / 700 (single reading line per scene at 46 px, tracking +0.06em, uppercase).
    Sizes: hero words 260–760 px; sublines 32–36 px (≥2.9% of frame height, above 28 px floor).
  Light & depth (3D scenes):
    Custom studio PMREM environment built from emissive softbox rectangles: warm key #FFF0DA (intensity 4.5, upper-left),
    cool rim #DCE8FF (intensity 3.2, rear-right), overhead strip #FFFFFF (intensity 5.0, long narrow), vermilion bounce card #FF3B00 (1.4).
    Materials: liquid chrome metalness 1.0, roughness 0.07–0.12, envMapIntensity 1.2; vermilion lacquer clearcoat 1.0, clearcoatRoughness 0.08, roughness 0.22.
    Contact shadow: soft dark ellipse opacity 0.32 beneath floating sculptures; depth haze in corridor via FogExp2 #1A1420 density 0.045 (localized corridor fog, not ground void).
    Post (in-shader): subtle radial chromatic dispersion (0–8 px only at peak velocity), radial zoom blur on fast dolly (8 taps, 0–0.035 strength), gentle vignette 8%.

OBJECTS (must read without explanation):
  1. The Vermilion Circle: exact flat #FF3B00 disc. Sizes and centers locked across seams:
     - S1 end / S2 bridge: full-screen #FF3B00.
     - S3 start / S4 start field: exact flat #1F48FF.
     - S3 final singularity core & S4 frame 0 core: bone #F2EFE8 disc r=12 px at (960, 540) on #1F48FF.
     - S4 end disc & S5 start disc: solid #FF3B00 disc radius 270 px centered (960, 540) on #F2EFE8.
     - S5 end / S6 start: full-screen #FF3B00.
     - S6 end / S7 start: full-screen #FF3B00 (exit portal disc fills frame).
  2. Chrome Torus-Knot + Vermilion Sphere (S2): mirror-chrome trefoil knot R=1.28 tube=0.40 (220×36 segments) cradling a glossy vermilion
     sphere r=0.92, slow axial rotation + vertex-shader liquid ripple; orbiting thin bone rings. Reads immediately as metal sculpture.
  3. Fluid Tank (S3): 160×90 real 2D Navier–Stokes stable-fluids solver (semi-Lagrangian advection, 18 Jacobi pressure iterations, vorticity
     confinement, 3 dye channels), precomputed at load for 122 fixed steps (dt=1/60) into Uint8 RGBA frames (~7 MB). WebGL fragment shader
     computes surface normals from dye gradients for wet specular lighting, refraction, vermilion+bone over cobalt, stencil-masked inside
     `FLOW` letter mask texture (drawn from Archivo Black at load) and warps both dye and mask through spiral suction at exit.
  4. Particle Field (S4): 24,000 WebGL GL_POINTS with custom vertex/fragment shaders (no additive neon glow; opaque pigment beads with
     soft anti-aliased rim and tiny specular highlight). Deterministic attributes: seed random direction, curl-noise flow phase,
     target position sampled from `ENERGY` rasterized on an offscreen 2D canvas (Archivo Black 330 px, ~24k filled pixels sampled),
     per-particle stagger delay. Depth cues: perspective size attenuation, focal-plane depth-of-field size/alpha softening, bone floor grid.
  5. Sliced Typography & Bauhaus Set (S5): `RHYTHM` built as 6 horizontal strip divs each containing a full-width copy offset by −i×stripH;
     geometric primitives: vermilion half-discs, cobalt quarter-circles, ink bars, checkerboard tiles, difference-blend squares;
     diagonal RGB separation band adapted from registry `scan-band`; final nested 3D square frames (`perspective: 1100px`, translateZ flight).
  6. Letter Corridor (S6): custom polygon `THREE.Shape` glyphs M, O (with counter-hole), T, I, O, N extruded via `ExtrudeGeometry`
     (depth 1.1, bevelEnabled true, bevelThickness 0.07, bevelSize 0.06, bevelSegments 4) placed along a curved path in Z with alternating
     vermilion lacquer / chrome / cobalt lacquer materials, glossy floor plane with reflected light strips, 3 rect area lights / point lights,
     camera flies forward with bank/roll and tracks the letter rhythm, entering a chrome-ringed solid vermilion portal disc at Z end.
  7. Finale Chrome Ball & Period (S7): analytic ray-traced chrome sphere in a small transparent WebGL canvas (ray-sphere intersection,
     studio softbox env function, Fresnel rim, warm/cool reflections) arcs down and lands on beat 12.50 s, squashes, and is replaced at 12.60 s
     by a crisp CSS vermilion circle (r=84 px) aligned to the `MOVE` baseline. Expanding vermilion+cobalt shockwave rings settle by 12.9667 s.

MOTION:
  Enter: expo.out (arrivals land long and clean) over 0.22–0.36 s (7–11 frames); exits power3.in over 0.14–0.24 s (4–7 frames).
  Camera / portal / color flood: power3.inOut or power2.inOut over 0.30–0.48 s; never linear except constant orbit/spin and clock tweens.
  Springs: back.out(1.15) on position/scale only (damping ≈0.75); never bounce opacity or color; never bounce UI.
  Stagger: letters 0.022–0.035 s (0.7–1 frame); words 0.08 s; geometric tiles 0.012–0.02 s. Overlap next element when previous is 40% done.
  Motion blur (authored, not global filter pass): fast DOM movers tween blur 0→10 px→0 and scaleX smear up to 1.35 on horizontal whips;
    WebGL post applies radial/directional multi-tap blur only while camera velocity uniform > 0. Landed titles are pixel-still (no breathing/drift).
  Holds: S1 `MAKE` holds 0.24–0.52 s (internal punch beat), `IT` 0.68–1.12 s, `MOVE.` 1.20–1.68 s; S2 `MATTER` flank type holds 2.45–3.50 s;
    S3 `FLOW` holds 4.45–5.55 s and subline `FORCE · FRICTION · FORM` 4.45–5.70 s; S4 `ENERGY` crisp and readable 7.05–7.55 s;
    S5 `RHYTHM` holds readable 8.55–9.45 s; S7 final lockup 100% still 13.00–15.00 s (60 frames = 2.00 s).

SHOTS (local seconds inside each scene; global = scene start + local):
  S1 s1-type [0.00–2.00, global frames 0–59]:
     0.00 frame 0 already bold: bone ground, cropped ink bar, giant `MAKE` at x=128 partially revealed, vermilion disc r=150 at (1490,540).
     0.00–0.26 `MAKE` wipes in via clip-path + scale 1.18→1.0 expo.out; thin ink grid rules draw outward from center line.
     0.34–0.52 `MAKE` letters shear/slice horizontally (2 layers clip-path top/bottom halves slide ±70 px) with micro blur.
     0.52–0.68 Vermilion disc rockets to center and scales ×16 flooding full frame #FF3B00 (power3.in); `MAKE` halves blast outward.
     0.68–1.14 `IT` in bone Archivo Black 740 px punches onto vermilion with cobalt hard offset plate (18 px) + rotating ink bar; lands by 0.90.
     1.14–1.68 Ink #111113 diagonal slab wipes across (`clip-path` polygon) carrying bone `MOVE` at 330 px + vermilion period circle at (1665,790) r=96;
       cobalt accent bar locks underneath. Holds crisp 1.28–1.66.
     1.68–1.96 Camera dives into the period: period scales to cover 2400 px (power3.in), `MOVE` scales to 3.2 with blur 22 px and fades by 1.94;
       by local 1.93 frame is solid #FF3B00 (bridge for S2).
     Handoff: solid #FF3B00 bridge at global frame 59 → S2 frame 0 solid #FF3B00.
  S2 s2-chrome [0.00–2.00, global 2.00–4.00]:
     0.00 frame 0 solid #FF3B00 bridge overlay on bone ground. Bridge circle hole opens from center `circle(0%)→circle(150%)`? (Overlay clip circle
     shrinks 150%→0% over 0.0–0.34 s expo.inOut revealing bone ground, chrome torus knot + cradled vermilion sphere already turning in 3D;
     ink ring stroke tracks iris edge radius then fades as it leaves frame.)
     0.20–0.55 Giant `MATTER` flanks (`MAT` left edge cropped, `TER` right edge? Keep single readable word: `MATTER` split into `MA` top-left and `TER` bottom-right
       is hard to read — instead place `MATTER` 205 px Archivo Black in ink across lower third, masked baseline rise by 0.48 s, holds to 3.55 s global).
       Curved circular SVG text ring `FORM · WEIGHT · LIGHT · SURFACE · ` diameter 1120 px rotates 28° over the bar in bone/ink around sculpture.
     0.45–1.62 Sculpture rotates 140° with liquid vertex ripple, vermilion sphere counter-rotates; camera slowly dollies from Z=7.2 to Z=5.4;
       chrome softbox highlights sweep continuously.
     1.58–1.96 Camera dives through the torus knot opening (Z 5.4→1.1, FOV 38→52, radial blur/chromatic uniform peaks at 1.88).
       At 1.66 a cobalt #1F48FF portal circle overlay at screen center (960,540) expands radius 0→1500 px (power3.inOut) covering full frame by local 1.95.
     Handoff: local 1.95–2.00 pure #1F48FF → S3 local 0 outputs exact pure #1F48FF (dye gain = 0).
  S3 s3-fluid [0.00–2.00, global 4.00–6.00]:
     0.00–0.34 Dye gain 0→1 (`power2.out`): vermilion, bone and ink fluid jets flood from center vortices over exact #1F48FF cobalt.
       Shader keeps un-dyed pixels exact #1F48FF. Surface-normal specular + refraction gives wet glossy pigment relief.
     0.16–0.42 Giant `FLOW` stencil mask opens via horizontal scale/clip so swirling fluid is visible INSIDE the letters while outside remains clean cobalt
       with a 6 px bone keyline stroke around letter outlines and faint oversized `FLOW` outline echo. `FLOW` lands by local 0.40.
     0.42–1.62 `FLOW` holds dead still in screen space while the fluid inside boils/swirls (continuous motion behind stable typography!).
       Subline `FORCE · FRICTION · FORM` (Inter 700, 46 px, bone) reveals once at 0.42 and holds to 1.78 (1.36 s). Three small cobalt/bone geometric bars
       rotate around frame perimeter edges (secondary motion 50% amplitude, never overlapping text).
     1.62–1.98 Vortex suction: spiral angle ∝ (1−r)^2 × 9.0 and radial pull suck both fluid and `FLOW` mask + subline into (960,540).
       Background cobalt darkens locally toward vortex throat while outer field stays #1F48FF; by local 1.98 fluid & type converge to a bone core
       of radius 12 px at (960,540) on #1F48FF field (outer vortex ring collapses to r<40 px so cut frame matches S4 frame 0).
       Implementation of exact bridge at 1.966–2.00: crossfade to exact #1F48FF + bone r=12 core over final 0.05 s? NO crossfade of worlds:
       vortex contraction collapses a cobalt full-screen flood from outer radius inward (iris-in of pure cobalt with bone core at center)
       — the vortex pulls an opaque #1F48FF disc with a bone r=12 center hole from r=2200 down to r=12 px, so at local 1.96 screen IS pure #1F48FF except the r=12 bone core!
     Handoff: global frame 179 = #1F48FF + bone r=12 disc at (960,540) → global frame 180 identical pixels.
  S4 s4-particles [0.00–2.00, global 6.00–8.00]:
     0.00 frame 0: exact #1F48FF ground + bone core r=12 px at (960,540) (initial particle positions collapsed inside r<12 px).
     0.00–0.28 Bone #F2EFE8 color-flood disc expands from (960,540) r=0→2300 px (expo.out) turning ground bone, carrying the exploding pigment particles
       on its leading edge; the r=12 bone core IS the leading tip of this bone flood — physically seamless!
     0.00–0.55 Particles burst outward from core with `expo.out` radial velocity into a swirling 3D cloud (curl-noise vertex shader turbulence).
     0.55–1.10 Cloud swirls in curl-noise eddies, camera dollies from z=+16 to z=+7 (perspective depth + DOF size/alpha on near/far beads).
     0.78–1.12 Particles converge with per-particle stagger onto `ENERGY` target pixels (`uMorph` 0→1, power4.inOut per particle window);
       by local 1.05 word `ENERGY` is sharp and centered, ink #111113 letters with vermilion & cobalt bead accents (~18% accent beads).
     1.05–1.62 `ENERGY` holds readable (0.57 s+ with crisp word silhouette; small straggler orbit around perimeter only).
     1.62–1.90 `uDisc` 0→1 (`power3.in`) packs particles into filled circle r=270 px at (960,540) in vermilion #FF3B00 (`uVermilion` color mix 1);
       a solid CSS vermilion disc r=270 at (960,540) underneath particle canvas becomes fully covered — at local 1.90 disc is solid vermilion.
     1.90–2.00 Solid vermilion disc r=270 on #F2EFE8 holds still.
     Handoff: global frame 239 = r=270 #FF3B00 disc on #F2EFE8 → S5 frame 0 identical CSS disc.
  S5 s5-geometry [0.00–2.00, global 8.00–10.00]:
     0.00 frame 0: exact CSS vermilion disc r=270 at (960,540) on bone #F2EFE8.
     0.02–0.36 Disc splits into 4 quarter-discs rotating/sliding outward (scale 1.0→1.35, translate to corners) while Bauhaus primitives snap in:
       cobalt half-circle arch left, ink vertical bars right, vermilion ring, 6×6 checkerboard strip bottom-left — geometric rhythm stagger 0.025 s.
       Giant `RHYTHM` (ink on bone) builds in 5 horizontal slice strips from alternating ±xPercent (stagger 0.03 s, expo.out) landing by local 0.34.
     0.48–0.56 Internal beat punch-in at local 0.50 (global 8.50, exact beat 17): color-flood cut to Ink #111113 ground via cobalt shutter bars snapping shut/open;
       `RHYTHM` in bone 268 px with diagonal RGB scan band sweeping across (local 0.52–0.98, adapted from registry `scan-band`: red/cobalt? On ink ground use
       vermilion #FF5A3C + electric cyan-bone? Stay palette-true: vermilion #FF3B00 and cobalt #4A6BFF channel offsets visible on dark ground, bone core).
     0.55–1.48 Per-letter scaleY wave (`sin(phase)` amplitude 0.22, computed deterministically via proxy clock onUpdate or per-letter sine tween with repeat finite)
       runs once across `RHYTHM` while difference-blend squares pass behind/over letters (compositing), and geometric bars step on eighth notes (0.25 s).
     1.48–1.96 Nested square tunnel: 14 concentric square frames (stroke 22 px, alternating vermilion, bone, cobalt, bone) in CSS 3D `perspective: 1100px`
       launch toward/past camera along Z with staggered timing; background behind tunnel is solid vermilion #FF3B00 so as last frame exits camera at local 1.94,
       frame is pure #FF3B00 (frames fill/cover edges and center is vermilion backdrop). Make tunnel center converge to vermilion: place solid #FF3B00 plane
       behind frames that scales up from center at 1.70→1.94 (`scale` 0→60) so center fills vermilion cleanly by 1.94.
     1.94–2.00 Pure #FF3B00 hold.
     Handoff: global frame 299 = pure #FF3B00 → S6 frame 0 pure #FF3B00 bridge.
  S6 s6-corridor [0.00–2.00, global 10.00–12.00]:
     0.00 frame 0: pure #FF3B00 bridge overlay. Iris hole opens (`circle(150%)→circle(0%)` on bridge clip-path, 0.0–0.30 s power2.inOut) onto 3D corridor already in motion.
     0.00–1.90 Camera flies continuously along a gentle S-curve through 14 large extruded 3D letters spelling `M O T I O N · M O T I O N` receding down Z
       (alternating offset left/right like a slalom of monuments, some giant `O` rings placed dead-center so camera threads THROUGH their counters!).
       Chrome, vermilion lacquer and cobalt lacquer bevels catch warm key/cool rim light; glossy dark floor reflects softbox strips; depth fog separates planes;
       `O` counters pass around lens at local 0.45 and 1.25 (huge parallax whoosh moments).
     1.62–1.96 Camera locks onto end-of-corridor chrome-ringed solid vermilion disc portal (radius 3.2 at Z=-58) and dives straight into it (Z → portal),
       radial blur + chromatic peak at 1.90; by local 1.94 portal disc fills entire frame pure #FF3B00 (matches bridge color exactly, toneMapped false material).
     Handoff: global frame 359 = pure #FF3B00 → S7 frame 0 pure #FF3B00 bridge.
  S7 s7-finale [0.00–3.00, global 12.00–15.00]:
     0.00 frame 0: pure #FF3B00 bridge overlay. Iris opens `0.0–0.32 s` (`power2.inOut`, thin cobalt ring tracking iris radius) onto bone poster:
       ink ground plane lines (3 crisp 3 px horizontal/vertical rules that draw once and stop), giant `MAKE IT` (Archivo Black 216 px) and `MOVE` (Archivo Black 292 px)
       stacked left-aligned at x=148, baselines y=415 and y=748, ink #111113, inside overflow-hidden line masks.
       Subline `MOTION DESIGN · SHOWREEL 2026` Inter 700 46 px tracking 0.08em at x=154, y=875, revealed once 0.68–0.90 local, holds to end.
       Cobalt accent rectangle bar (width 220 px, height 22 px) above `MAKE IT` at (154,168) snaps in 0.10–0.34 and stays.
     0.00–0.50 `MAKE IT` letters rise/slide inside mask (yPercent 112→0, blur 10→0, stagger 0.024 s, expo.out) landing by local 0.44 (global 12.44).
     0.22–0.62 `MOVE` letters land similarly (stagger 0.03 s) by local 0.58 (global 12.58).
     0.05–0.50 (global 12.05–12.50) Chrome ray-traced sphere flies from upper-right arc (1420, 190) down to period slot (period flex slot right after MOVE measured
       once after fonts load — layout measured BEFORE building timeline tweens; measured once after fonts load), y = baseline 748 − 74 = 674.
       Sphere falls on `power2.in` gravity curve with slight rotation of reflections, lands at local 0.50 (global 12.50 EXACT BEAT 25).
     0.50–0.60 Squash (scaleY 0.74, scaleX 1.22 over 0.05 s then rebound) → swaps to flat vermilion circle r=84 at local 0.56 (global 12.56) with scale 1.18→1.0 expo.out by 0.66.
       Simultaneously 3 concentric shockwave rings (vermilion 10 px, cobalt 6 px, ink 3 px) expand r=84→980 and fade by local 0.94 (global 12.94);
       `MOVE` and `MAKE IT` block does ONE crisp punch scale 1→1.03→1.0 settling dead still by local 1.00 (global 13.00 EXACT BAR LINE).
     1.00–3.00 (global 13.00–15.00) FINAL POSTER HOLD: every typographic element and the vermilion period is 100% still for 60 frames (2.0 s).
       Only a subtle specular sheen passes once over the small chrome/cobalt accent detail? Keep whole poster dead still except a slow 3° rotation of a tiny geometric
       registration ring integrated next to subline (optional — better: pure still poster, confidence at the end).

BANNED:
  - All SPEC defaults: dark navy/black void with small centered objects; neon glow/bloom/orbs/rings; lens flares; purple or blue gradients; glass cards;
    cream-paper + serif italic accent; numbered "01 / 02" labels; small mono caps HUD labels; pill chips/buttons; everything centered;
    everything fading/sliding up at once; text moving while read or drifting after landing; corner labels/HUD brackets/frame borders as decoration;
    three cards in a row / KPI grids; logo docked in corner.
  - This film also bans: gradient meshes in ground fields (only solid inks or physical studio light falloff); rainbow palettes outside the 4 inks;
    glitch everywhere (RGB split restricted to S5 scan band and brief S2/S6 dive peaks); unseeded Math.random / Date.now / rAF loops / CSS infinite animations;
    `<canvas>` without preserveDrawingBuffer; WebGL color management shifting bridge hex values (set toneMapped:false / raw sRGB output so #FF3B00 and #1F48FF are exact);
    fading transitions between worlds (bridges are opaque geometric masks/physical fills, never cross-dissolves).

QA (frames/times that must be inspected visually and via check):
  - Frame 0 non-empty and bold (`t=0`).
  - Seam pairs (±1 frame): 1.9667/2.0000 (1.96 & 2.00), 3.9667/4.0000 (3.96 & 4.00), 5.9667/6.0000 (5.96 & 6.00 — core match!),
    7.9667/8.0000 (7.96 & 8.00 — disc match!), 9.9667/10.0000 (9.96 & 10.00), 11.9667/12.0000 (11.96 & 12.00).
  - Hero peaks: 0.40 (`MAKE`), 1.00 (`IT`), 1.45 (`MOVE`), 2.80 (chrome sculpture), 4.95 (`FLOW` fluid), 7.30 (`ENERGY` particles),
    8.35 (Bauhaus), 9.00 (`RHYTHM` scan band), 9.75 (tunnel), 10.80 (3D letters), 11.40 (letter counter flight), 12.48 (chrome ball landing), 13.00 & 14.80 (poster hold).
  - Phone sheet at 360 px width: hero words and both 46 px sublines legible; no text collisions; contrast passes `check`.
```
