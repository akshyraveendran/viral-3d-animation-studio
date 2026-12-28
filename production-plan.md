# Production Plan — The Pawn That Breaks the Rules
**Phase 05:** Visual direction and storyboard • Awaiting approval  
**Approved concept:** En passant discovered checkmate; Variation 01 — Curiosity-Driven  
**Target:** 44.0 s (provisional), 9:16, 30 fps, no human character  
**Workflow:** Codex + Sculta (capabilities to verify) + Three.js + FFmpeg

## 1. Approved narration script

> How do you capture a pawn on an empty square?
>
> Watch this.
>
> Black pushes his pawn forward two squares, right past your white pawn.
>
> Normally, you'd think you missed your chance to capture it.
>
> But chess has a special rule called en passant.
>
> You can capture that pawn as if it had moved only one square, but you have to do it immediately.
>
> So your pawn moves diagonally, and his pawn disappears.
>
> But here's the real trap.
>
> Moving your pawn opens a direct path from your rook to his king.
>
> His own pieces block his escape.
>
> Checkmate. And it all started with an empty square.

Preserve this narration verbatim. It describes a conditional example: Black chooses d5 in this particular position, not an inevitable move. Show “Black to move” before the advance and establish the exact position. Audio timing is provisional until the recording is available. Target narration ~145–155 WPM with pauses; final duration 35–45 s.

## 2. Visual direction

**Reference evidence [O]:** The six supplied clips use vertical 3D chess scenes, recognizable pieces with cartoon eyes, warm wooden boards contrasting with a cool checker floor, directional shadows, close tactical framing, rapid emphasis captions, yellow active moves, red threats and occasional cyan alternatives. Reference audio was not accessible.  
**Production recommendations [R]:** All palette, mesh budgets, camera coordinates, timings, SFX and stylization below are new design targets, not measurements of reference geometry or audio.

### 2.1 Original identity and characters

A tactile miniature chess diorama: softly rounded, slightly chunky turned-wood pieces with a satin ceramic finish and distinct expressive eye pairs. Keep silhouettes readable; use a flatter pawn collar, geometric rook crown, compact knight head and clean king finial. Differentiate from the reference models through original profiles, eye proportions, texture treatment and staging. No human, hands, elaborate room or skeleton.

Tile = 1 world unit. Board surface y=0. Piece root at square center, eyes mounted near upper third facing board action. Eye pair: cream sclera, dark teal pupil, small catchlight; diameter 0.10–0.14 units; pupils aim at relevant square, no mouth or deformation. Use root transforms, simple eye pivots, and optional eyelid scale only.

| Piece | Height / base diameter (units) | Suggested geometry (triangles per shared mesh) |
|---|---|---:|
| Pawn | 0.72 / 0.42 | 250–450 |
| Rook | 0.98 / 0.58 | 350–650 |
| Knight | 1.12 / 0.57 | 600–1,000 |
| King | 1.62 / 0.64 | 500–800 |
| Eye pair | Ø0.10–0.14 each | 80–160 total |

Only four piece types needed; create nine instances, not nine unique meshes. Each side shares one body material. Dark pawn and king gaze track the tactical action; White rook/knight remain stationary. Do not animate pieces into illegal intermediate squares during reaction acting.

### 2.2 Palette, materials, board and floor

| Role | HEX | Treatment |
|---|---|---|
| Light tile | #D7B487 | Satin honey wood, faint grain |
| Dark tile | #69432E | Warm walnut, faint grain |
| Board rim | #815239 | Rounded wood rim, subtle bevel |
| White bodies | #E8E4D6 | Warm ivory satin, roughness 0.44–0.55 |
| Black bodies | #2B2525 | Graphite-brown satin, roughness 0.32–0.44 |
| Eyes/pupils | #F4F1E7 / #162529 | Matte sclera, pupil contrast |
| Floor light/dark | #4B617B / #304257 | Desaturated slate checker |
| Active move | #FFD532 | Yellow selection, source/destination |
| Threat/blocked | #FF4245 | Red attack ray, attacked/blocked squares |
| Alternate/ghost | #82D9E9 | Cyan hypothetical path or candidate square |
| Captions | #FFFFFF / #151A21 | White fill, deep charcoal outline |

Board: 8 × 8 cells, rim 0.50 units per side (9 × 9 total), thickness 0.22, corner bevel 0.08. Coordinate labels a–h and 1–8 along the front and left rims (optionally repeat on opposite rims if needed); white orientation stays fixed. Floor: single plane at y=-0.27, 24 × 24 units, muted 2-unit checker tiles. Use shared 512–1024 px procedural or licensed wood grain texture, no displacement or high-resolution maps. Nonmetallic materials.

### 2.3 Lighting, depth and framing

- Key light from approximate world position (-4, 10, 6), aimed at board center; directional, shadow map 1024 (512 preview), soft edge via basic shadow filtering. Ambient/hemisphere fill approximately 0.5–0.75 relative to key intensity 1.0–1.5; tune exposure to preserve dark-piece detail.
- Optional weak non-shadowing fill from right, no more than two lights plus hemisphere. Darker contact shadows under pieces; use inexpensive blob planes if hardware cannot sustain real shadows. No SSAO, ray tracing, DOF blur, physics or full-screen bloom.
- Vertical safe area: x=8–86% width; y=8–82% height (top-left screen origin). Keep active piece heads, destinations and threatened king in this zone, not behind captions. Reserve right 14% and bottom 18% for Shorts UI; check actual export crop.
- Captions: licensed bold sans serif (e.g. Inter ExtraBold or system fallback), white text with dark outline ~4–6 px at 1080 width, size 4.4–5.3% of output height (84–102 px at 1920), scale down for long words. Use 1–3 words per group, 0.22–0.55 s typical hold, position near but not over the active squares. Keep at most two lines. Anchor to projected action then clamp to safe area; stabilize anchor per beat. Timing from recorded words; no invented voiceover transcript.
- Tactical hierarchy: yellow = real move/current selection; red = actual attack or blocked escape; cyan = explicitly hypothetical/illustrative evidence. Use low-cost board-space planes, arrows and crosses at y=0.01–0.02; arrow shaft 0.10–0.14 units, head 0.26 units. Do not mix actual chess positions with ghost demonstrations. Show no attack from rook through e5 until e5 is cleared.

## 3. Chess position and validation

### 3.1 Canonical timeline states

| State | FEN | Legal position / turn |
|---|---|---|
| B0 | `3rkr2/3p1p2/8/2N1P3/8/8/8/4R1K1 b - - 0 1` | Black to move. No current check. |
| B1 | `3rkr2/5p2/8/2NpP3/8/8/8/4R1K1 w - d6 0 2` | After 1... d5; White may capture en passant on d6 now. |
| B2 | `3rkr2/5p2/3P4/2N5/8/8/8/4R1K1 b - - 0 2` | After 2. exd6#; Black to move, checkmate. |

**SAN:** 1... d5 2. exd6#.

| ID | Side/type | B0 square | B1 square | B2 square |
|---|---|---|---|---|
| W-K | White king | g1 | g1 | g1 |
| W-R | White rook | e1 | e1 | e1 |
| W-N | White knight | c5 | c5 | c5 |
| W-P | White pawn | e5 | e5 | d6 |
| B-K | Black king | e8 | e8 | e8 |
| B-RD | Black rook | d8 | d8 | d8 |
| B-RF | Black rook | f8 | f8 | f8 |
| B-PD | Black pawn | d7 | d5 | Captured/absent |
| B-PF | Black pawn | f7 | f7 | f7 |

B0 has 9 pieces; B2 has 8. No other pieces may appear. Do not reconstruct a full opening or add decorative pieces to the board.

**Coordinate convention:** a1=(-3.5,0,+3.5); h8=(+3.5,0,-3.5); x=fileIndex−3.5; z=3.5−rankIndex (zero-based); y=0 at board surface. White home rank toward +z. d7=(-0.5,0,-2.5), d5=(-0.5,0,-0.5), d6=(-0.5,0,-1.5), e5=(0.5,0,-0.5), e1=(0.5,0,3.5), e8=(0.5,0,-3.5).

### 3.2 Legality and tactical graphics

- Earlier concept validation used Python Chess and confirmed this exact sequence and mate. This phase independently checked the FEN transitions and mate geometry manually; the chess library is not installed in the current session and no dependencies were installed.
- d7→d5 is a legal two-square advance from the starting rank because d6 and d5 are empty. It does not check either king. White's adjacent e5 pawn can immediately capture en passant on d6 and remove the actual pawn from d5, not d6. No other move can intervene.
- W-P vacates e5; every square e2–e7 is now empty. W-R on e1 checks B-K on e8 along the e-file. This is a discovered check, not a check from the pawn itself.
- At B2, king escape d8 and f8 are occupied by Black's rooks; f7 by Black's pawn; d7 is controlled by W-N on c5; e7 is controlled by W-R along the e-file and by W-P on d6. The king cannot move offboard. Both rooks and the f7 pawn cannot legally interpose on e2–e7 or capture W-R at e1. There is no legal defense. Illustrate occupied squares separately from attacked squares: red cross + owner piece vs red attack arrow.
- No red threat ray in B0/B1 because the rook's line is blocked by W-P. No false capture or continuous rook motion. A cyan “as if” diagram may illustrate d7→d6 but it is not a chess move or alternate committed state.
- Once capture resolves, show the actual checkmate from B2. Never move the king or the knight to demonstrate escapes; use arrows/crosses (candidate or blocked squares only).

## 4. Complete timestamped storyboard

44.0 s = 1,320 frames at 30 fps, half-open scene intervals [start,end). Timecode is provisional; remap narration markers after voice recording instead of changing the chess order. Times are seconds. All scenes share the board and floor; non-featured pieces remain in their state positions, possibly out of frame. Eye cues only target world coordinates, not piece translation.

### 4.1 Camera dictionary

Right-handed coordinates (x,y,z); all values in world units. Fixed vertical FOV 44°, lookAt target, no lens shifts or roll. Maintain White's side toward foreground; never rotate through 180° during a teaching beat. Positions are starting targets, not measured reference paths; fit safety margins before locking.

| Preset | Camera (x,y,z) | Look-at (x,y,z) | Purpose |
|---|---|---|---|
| H0 | (3.8,11.0,9.5) | (-0.15,0.25,-1.0) | Mid-wide hook, show pawn cluster and empty d6 |
| H1 | (3.3,8.6,6.8) | (-0.15,0.35,-1.0) | Tight hook |
| WIDE | (6.0,16.0,19.0) | (0.0,0.0,0.0) | Whole board, establish exact setup |
| TEACH | (-0.8,10.5,6.0) | (-0.25,0.15,-1.2) | Three-quarter overhead; d7/d6/d5/e5 readable |
| PAWN | (4.5,6.0,4.0) | (-0.1,0.3,-0.9) | Oblique pawn close-up |
| RAY | (-4.5,12.5,12.5) | (0.5,0.25,0.0) | Keep rook e1 and king e8 in same frame |
| KING | (-0.25,8.7,3.8) | (0.0,0.35,-2.0) | King zone plus c5 knight; fit d7/d8/e7/e8/f7/f8 |
| END | (-1.8,11.6,9.7) | (-0.1,0.2,-0.2) | Wider payoff, d6 and e-file readable |

If camera framing clips critical squares, increase radius by 5–15% or adjust lookAt target minimally. Preserve orientation and unobstructed line first, not exact numerical pose. All camera motions use smooth cubic ease-in-out unless marked cut.

### S01 — Empty-square mystery | 0.0–3.8 (3.8s; f0–113)
**Narration:** “How do you capture a pawn on an empty square?”
- State B0→B0. Feature d6 (empty), W-P e5 and B-PD d7. Show a thin cyan outline and small question mark over d6 at 0.15–0.35; no live capture arrow before Black moves. Both pawns glance toward d6 (pupils only, ±12°).
- Camera H0→H1 over 0.65 s starting 0.0; hold. Keep all three squares visible. Caption groups “CAPTURE A PAWN” / “EMPTY SQUARE?”, near upper safe region, timed to words. Subtle tick at outline reveal, no preview of checkmate.
- Transition: quick cut to WIDE at 3.8, then teaching push. The same d6 outline is the recurring visual motif.

### S02 — Black advances | 3.8–10.0 (6.2s; f114–299)
**Narration:** “Watch this. Black pushes his pawn forward two squares, right past your white pawn.”
- State B0→B1. Show whole position, then B-PD d7 and W-P e5. Brief “Black to move” turn label near top; select d7 at ~5.35; pawn slides 2 units +z over 0.40 s (5.60–6.00), commit B1 at f180. Highlight d7→d6→d5 using yellow path, then retain yellow d5 briefly and cyan empty d6 outline. W-P gaze follows sliding pawn; B-PD tiny confident 3° tilt after landing.
- Camera WIDE→TEACH over 0.80 s (3.8–4.6), hold through move and settle. Captions above active pair: “TWO SQUARES” / “RIGHT PAST”; group sync to narration. Suggested selection click + soft wooden slide/landing.
- Transition: TEACH→PAWN at start of S03 after yellow path fades.

### S03 — Apparently missed chance | 10.0–14.2 (4.2s; f300–425)
**Narration:** “Normally, you'd think you missed your chance to capture it.”
- State B1→B1. Feature adjacent pawns d5/e5 and empty d6. Cyan outline d6 stays; no illegal horizontal attack/capture arrow. W-P looks from d5 back to d6; subtle 4° hesitation tilt, roots unchanged. B-PD stays at d5.
- Camera TEACH→PAWN over 0.45 s, hold. Caption “MISSED YOUR CHANCE?” near top/left safe zone, avoid d6 square. Quiet short questioning tick, no extraneous movement.
- Transition: pivot back to higher teaching view for rule diagram.

### S04 — Name the rule | 14.2–18.0 (3.8s; f426–539)
**Narration:** “But chess has a special rule called en passant.”
- State B1→B1. Feature same pair and d6. Introduce clean “EN PASSANT” emphasis caption when spoken (~16–17.6), cyan candidate arrow from e5 to d6 revealed over 0.2 s. This is an explanation, not an executed move (pawn remains e5). Eyes aim at d6.
- Camera PAWN→TEACH over 0.50 s, hold. Rule-title caption upper center, outside pawn silhouettes. Suggested soft reveal ping.
- Transition: keep camera and board continuous for precise rule explanation.

### S05 — As if one square; immediately | 18.0–26.2 (8.2s; f540–785)
**Narration:** “You can capture that pawn as if it had moved only one square, but you have to do it immediately.”
- State B1→B1. Emphasize d7→d6→d5 route as thin dashed cyan trail; at ~20.4 show a 0.45-opacity ghost outline of the *same* black pawn on d6 labeled “AS IF” (non-state overlay), actual black pawn stays visible d5. Fade ghost at ~22.3. Highlight actual capture destination d6 and mark “NEXT MOVE ONLY” at the corresponding phrase (~24.0–26.0); no simulated intervening ply.
- Camera TEACH→TEACH, stationary (0 s travel); all four squares in frame. Use progressive visual steps rather than camera motion. Captions “ONE SQUARE” and “IMMEDIATELY” as spoken; do not overlap ghost label. Suggested quiet two-step clicks, single emphasis tick.
- Transition: fade diagram while preserving cyan d6 border; move to PAWN for actual capture.

### S06 — The impossible capture | 26.2–30.0 (3.8s; f786–899)
**Narration:** “So your pawn moves diagonally, and his pawn disappears.”
- State B1→B2. Select W-P e5 yellow; diagonal slide x−1,z−1 (distance √2 units) f821–f834 (27.367–27.800 s, 13 frame intervals). At f834 exactly, W-P settles on d6, B-PD on d5 is removed from live state and disappears using a brief fading afterimage anchored at d5 (not a ghost piece in board state). Never remove a piece from d6. W-P gaze toward d5 then e8; subtle B-K pupil glance (if visible).
- Camera TEACH→PAWN over 0.55 s at 26.2. Hold through capture, no shake. Cyan arrow converts to yellow move path; highlight d5 capture location briefly, d6 landing. Caption “DIAGONALLY” then “DISAPPEARS”, timed to words. Suggested light slide + a single soft capture pop at f834.
- Transition: remove move path; pause on d6. Do not reveal red e-file yet, though B2 is already legally mate.

### S07 — Second curiosity gap | 30.0–32.2 (2.2s; f900–965)
**Narration:** “But here's the real trap.”
- State B2→B2. W-P on d6, d5 empty, e5 now empty. W-P eyes turn toward rook e1, then king e8. Brief emphasis on vacant e5; do not animate the rook. B-K reaction can wait until next shot.
- Camera PAWN→RAY over 0.65 s (30.0–30.65); reveal e1/e8 in one continuous reframe. Caption “REAL TRAP” upper safe area. Small pause/optional low whoosh, no heavy effect.
- Transition: settle camera with both ends of e-file visible.

### S08 — Hidden rook attack | 32.2–37.1 (4.9s; f966–1112)
**Narration:** “Moving your pawn opens a direct path from your rook to his king.”
- State B2→B2. Feature W-P d6, vacated e5, W-R e1, B-K e8. Show red attack ray from e1 toward e8, draw over 0.24 s timed to “direct path” (~33.6). Red tint under king; B-K eyes widen 1.10× and glance down e-file. W-R stays at e1; no lifting or projectile. Small red highlight for the actual check only.
- Camera RAY→RAY, hold; high enough to see every e-file square including e5. Caption “DIRECT PATH” / “ROOK” / “KING” synced adjacent to lane, not on endpoints. Suggested rising soft cue then restrained threat accent.
- Transition: KING close-up only after the whole attack line is read.

### S09 — No escape | 37.1–39.5 (2.4s; f1113–1184)
**Narration:** “His own pieces block his escape.”
- State B2→B2. Feature e8 king, d8/f8 rooks and f7 pawn. Reveal blocked red crosses on d8, f8, f7 in a 0.12 s stagger. Add d7 attack indicator from c5 knight (keep source visible; increase KING radius if necessary) and e7 red attacked-square tint from rook/pawn. Distinguish occupied vs attacked through small “blocked”/“attacked” labels only if needed; no illegal king movement. No defense by rooks or f7 pawn.
- Camera RAY→KING 0.35 s; fit c5 and d7 together before revealing their actual attack line. Hold. Place caption “NO ESCAPE” upper center. Suggested three quiet staggered ticks and one low check accent; no fake legal moves.
- Transition: finish the blocked/attacked graphic and pull back.

### S10 — Payoff and callback | 39.5–44.0 (4.5s; f1185–1319)
**Narration:** “Checkmate. And it all started with an empty square.”
- State B2→B2. Hold king red tint and e-file, then fade crosses selectively. “CHECKMATE” emphasis (~39.6–40.7), show B-K eyes looking down with small 5° head/root tilt around grounded base if unobstructed; W-P stays d6 and looks toward king. Pull back to show d6 now occupied; reintroduce identical cyan outline of S01 around d6 (not a legal-move suggestion; callback), optionally fade out red ray only after mate is clear. Caption “EMPTY SQUARE” synced to final words; no fake board reset.
- Camera KING→END over 0.65 s (~40.7); hold last 0.8–1.0 s for recognition. Suggested short original checkmate accent, then silence/room tail. Cut cleanly; no outro.
- Final chess board = B2; do not reverse the capture to produce a loop. If a replay is desired after approval, label it separately.

## 5. Reusable motion and camera presets

All durations in seconds; distances in tile units; deterministic frame time t=frame/30. Smoothstep = 3t²−2t³ for normalized t in [0,1]. Cubic ease-in-out for travel; ease-out for overlay reveals. These are proposed original values.

| Preset | Numerical settings / constraint |
|---|---|
| Select | Yellow square opacity 0→0.65 in 0.14s; outline 0→1 in 0.12s; tiny scale 0.98→1.00 on *overlay*, not piece |
| Pawn advance | +z 2.0 units, 0.40s; smoothstep xz; y stays 0; no bounce or collision |
| En passant capture | x−1,z−1, 1.414 units, 13 frame intervals (0.433s); smoothstep xz. Commit move and remove d5 target simultaneously; optional captured-piece afterimage opacity 0.65→0 in 0.10–0.15s after commit |
| Gaze | Pupil target rotates ±12° yaw, ±8° pitch over 0.18–0.30s; ease-out; blink optional in 0.12s, no blinking during reveal |
| Reaction | 3–5° root tilt around base, 0.20 in + 0.28 return; pupils widen up to 1.10×; never obscure square labels or move to another square |
| Camera push/pull | Interpolate pose and lookAt 0.45–0.80s; radial change 15–40% as appropriate; fixed 44° FOV. Rapid wide-to-close can use restrained clean cut rather than extreme travel |
| Camera orbit | 15–35° azimuth, 0.45–0.70s; constant target, no roll or orientation flip. Keep pawn path readable; use only when target relationship is clearer |
| Arrow reveal | Extend shaft/head from start to target 0→100% over 0.18–0.24s; width 0.10–0.14, head 0.26; opacity 0.8; no arrow through occupied squares unless illustrating an explicitly blocked candidate |
| Threat indicator | Red tile opacity 0→0.60 over 0.15s; X scale 0.8→1 in 0.12s; stagger 0.10–0.12s; red attack ray follows legal line of sight |
| Mate / hold | King tint 0→0.50 in 0.20s; “CHECKMATE” title holds ~1.0s; final callback hold 0.8–1.0s, no motion overload |
| Caption | 1–3 words at recording word boundaries; 0.08s scale 0.96→1 (or opacity only), no repeated bounce |

Capture is a chess-state transaction, not a physics event. Start animation from committed state; update legal state at exact landing frame. Overlay and reaction tracks are separate; use the legal result, not mesh coordinates, to decide threat logic.

## 6. Essential asset inventory

Only proposed assets; no production assets have been created. Sculta route is conditional: first inspect actual installed skill docs/tool schemas, then use only confirmed mesh/export operations. If unavailable or insufficient, use simple original procedural Three.js geometry. No unverified rigging, GLB export or texture-baking capability assumed.

### Chess pieces and character components

| ID | Asset / purpose | Geometry | Material | Reusable | Proposed method |
|---|---|---|---|---|---|
| CH-01 | Pawn — advance/capture/defense; 3 instances | 250–450 tris, lathe base/collar/head | Shared ivory/dark | Yes | Sculta if verified; lathe fallback |
| CH-02 | Rook — checking piece, blockers; 3 instances | 350–650 tris, beveled crown/lathe | Shared ivory/dark | Yes | Sculta if verified; primitives fallback |
| CH-03 | Knight — guards d7; 1 | 600–1,000 tris, distinct low-poly horse silhouette | Ivory | Yes | Sculta if verified; procedural mesh fallback |
| CH-04 | King — target & white king; 2 | 500–800 tris, simple finial | Shared ivory/dark | Yes | Sculta if verified; lathe/primitives fallback |
| CH-05 | Eye pair — all pieces | 80–160 tris per pair; separate pupil pivots | Sclera + pupil materials | Yes | Procedural Three.js spheres/planes; gaze transform |

### Chessboard and environment

| ID | Asset / purpose | Geometry | Material | Reusable | Proposed method |
|---|---|---|---|---|---|
| EN-01 | Board grid and rim | 64 tile instances or single surface mesh; rim 0.22 thickness | Two woods + rim | Yes | Procedural Three.js; optional verified Sculta rim |
| EN-02 | Wood grain atlas | 512–1024 px shared image; no geometry | Color + roughness | Yes | Procedural texture or authorized texture; no PBR baking requirement |
| EN-03 | Coordinate labels | Small text planes around edge | Off-white unlit | Yes | Procedural canvas/text atlas |
| EN-04 | Floor | One plane | Slate checks | Yes | Procedural checker material |
| EN-05 | Light/shadow rig | No unique mesh; optional blob | Soft dark alpha | Yes | Three.js scene lights and shared shadow plane |

### Tactical graphics and visual effects

| ID | Asset / purpose | Geometry | Material | Reusable | Proposed method |
|---|---|---|---|---|---|
| FX-01 | Active/target/empty square | Plane + outline | Yellow/red/cyan translucent | Yes | Three.js |
| FX-02 | Directional arrow, dashed path, e-file attack | Simple planar shaft/head or line strips | Unlit colored | Yes | Three.js |
| FX-03 | Blocked cross / attacked marker | 2 quads or icon sprite | Red | Yes | Three.js |
| FX-04 | Hypothetical pawn and capture afterimage | Instance of CH-01; non-state visual only | Cyan ghost or fading original | Yes | Three.js reuse |
| FX-05 | Question mark | Small billboard/typography | Cyan/white | Yes | Procedural text |

### Typography and captions

| ID | Asset / purpose | Geometry | Material | Reusable | Proposed method |
|---|---|---|---|---|---|
| TX-01 | Bold caption font and stroke | Screen-space text, no 3D extrude | White/charcoal | Yes | Licensed font + canvas/overlay |
| TX-02 | Word timings / caption text | Timecoded data, no geometry | TX-01 | Template | Derive from approved recorded narration |
| TX-03 | Essential turn, rule and mate labels | Same style; no custom mesh | TX-01 | Yes | Reuse caption system |

### Audio and sound effects

| ID | Asset / purpose | Geometry / material | Reusable | Proposed method |
|---|---|---|---|---|
| AU-01 | Approved narration recording | N/A (audio) | Video-specific | Record or approved voice workflow later |
| AU-02 | Select / tick / slide / landing sounds | N/A | Yes | Original or authorized short SFX, reuse one small set |
| AU-03 | Capture pop, threat and checkmate accents | N/A | Yes | Original/authorized short SFX, derived from AU-02 if suitable |

Music is optional and not required; narration and restrained SFX carry the story. No audio selected or generated in this phase. No queen, bishop, human model, room, rig, particle systems or other unnecessary assets.

## 7. Technical production specification

- Delivery: 1080×1920, 9:16, 30 fps constant; fallback 720×1280. 44.0 s provisional = 1,320 frames; final 35–45 s after voice alignment. Preview 360×640 or 540×960. Draft 5–8 s clip only until approved.
- Mesh budget: ≤15k visible tris target for nine pieces, eyes, board, floor and markers; preferably below 10k. Instancing/reuse of identical geometry; share 2 body materials, 3 woods, 2 eye materials and simple colored overlays. One 512–1024 px atlas; low-cost shadow filtering. No GI, high-res reflection maps, particles, skeletal animation, costly postprocessing or physics.
- Three.js handles the deterministic animation timeline, camera, materials, simple overlays and captions. Codex later validates initial FEN and both SAN moves with a chess rules library when available. Pure chess state separate from animation state: committed B0/B1/B2, stable piece IDs, render transforms, ghost overlays and per-word cue events. Do not infer game state from rendered transforms.
- Frame-exact planned commits: f180 (6.00s), f834 (27.80s). Frame boundary mapping is provisional. Render state by time, not wall-clock dt; ensure one committed legal move per event.
- Use offline deterministic frame rendering; FFmpeg later assembles frames at 30 fps, combines authorized narration/SFX and exports compatible H.264 video with AAC audio. Prefer 720p if 1080p render is unstable. No actual commands, dependencies or code in this phase.
- Record narration first before finalizing word-level captions; mark syllable pronunciation of en passant, pauses before second reveal and checkmate. Test speech intelligibility, SFX balance and timing. Caption, SFX and chess commit events are independently adjustable against audio.
- QA: compare all three FENs and visible piece count; verify d6 empty initially, d5 capture at commit, no early red ray, correct attack/escape colors; board orientation/coordinates never flip; check safe margins and readable captions on mobile; compare final frame to B2; verify no dropped/duplicate frames and video duration matches narration.

## 8. Opening prototype requirements (5–8 seconds; recommend 7.5s)

**Purpose:** Prove the visual identity, readable hook and one exact legal move before producing the complete Short. This is a future approval-gated test, not an instruction to build yet.

1. Start B0, all nine pieces positioned correctly, stylized eyes, board/rim labels and minimal checker floor; use same palette and geometry budgets as final.
2. 0–3.8: d6 outline/question hook with H0→H1 push; d6 empty and d7/e5 visibly identifiable. No live candidate capture arrow before d5. Preview captions synchronized to temporary timing or actual narration, clearly marked temporary if unavailable.
3. 3.8–7.5: cut WIDE→TEACH, show Black to move, select d7 and animate d7→d5 at the planned f180 commit. Highlight the two-square path, retain d6 cyan outline, White pawn follows with gaze. End exactly B1; do not execute en passant yet.
4. Use 360×640 preview at 30 fps (225 frames), then 720×1280 only if stable. Assess visibility at actual phone size; confirm all squares d5/d6/d7/e5 remain legible, no text overlaps piece heads, no flicker/z-fighting, one lightweight shadow path, smooth/grounded piece motion.
5. Log actual render seconds/frame and peak resources if accessible; do not assume hardware capability. Fail prototype if chess state is wrong, action unclear, or rendering unstable. Choose simplest shadow approach and check 720p fallback before final.

**Approval gate:** Visual direction and storyboard complete. Await user approval before installing dependencies, inspecting/using Sculta for asset creation, building code, recording narration, generating assets, rendering or starting prototype production.
