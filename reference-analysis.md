# Reference Analysis — 3D Chess Shorts
**Scope:** Six user-supplied Instagram reference clips • Analysis phase only  
**Output:** Original, reusable production principles for GPT, Codex, Sculta, Three.js and FFmpeg  
**Companion:** `reference-keyframes.png` (24 timestamped reference stills, four per video)

## 0. Evidence and scope

**Evidence labels:** **[O]** directly observed in supplied frames or media metadata; **[E]** estimated from sparse frames; **[R]** recommended starting values for an original implementation, not measured reference properties; **[U]** unavailable or unverified.

- [O] All six clips: 720 × 1280, 9:16, 30 fps, audio track present. Mean container duration ≈47.1 s; range 35.58–53.03 s (video stream ends approximately 0.15 s earlier than the container).
- [O] Reviewed representative frames across every clip, sampled at approximately 3.6–5.3 s intervals, plus near-end frames and a 0–3 s window at 0.5 s intervals in V01. The companion sheet extracts four representative timestamps per clip from the supplied files, rather than processing every frame.
- [U] An audio inspection was attempted, but this session could not receive the audio content. No verified speech transcript, music identification, narration WPM, SFX inventory or spoken-word synchronization measurements. On-screen caption fragments below are visual evidence, not complete sentences.
- [E] Scene/beat ranges indicate where sampled visual states occur, not frame-accurate cut boundaries. Camera paths, lens, lighting setup and easing curves cannot be recovered exactly from flattened video.
- [U] Sculta's actual installed skill version, supported operations, export formats and rigging capabilities have not been inspected. The supplied clips do not establish which software produced them.
- No audience analytics are supplied. Retention mechanisms are hypotheses about editorial design, not verified performance claims. No new stories, scripts, models, audio or animation were produced.

### Source index

| ID | Filename subject (abridged) | Duration (container) | Direction / human model |
|---|---|---:|---|
| V01 | Copying your opponent works until it doesn't | 35.58 s | White pieces foreground initially; no human visible in sampled views |
| V02 | Castled king / free knight exposes h-file | 51.58 s | Dark pieces foreground in action shots; human behind white |
| V03 | e5 pawn bait / queen trap | 53.03 s | Dark pieces foreground in action shots; human behind white |
| V04 | Bishop g5 / knight f6 / apparent free d5 pawn | 50.94 s | Dark pieces foreground in action shots; no human visible in sampled views |
| V05 | Six moves / solid defence | 47.02 s | White pieces foreground; human behind dark |
| V06 | Pawn then queen sacrifice / Tennison G… | 44.22 s | White pieces foreground; human behind dark |

Filename subjects are supplied metadata, not verified opening names, move lists or narration. Always validate chess positions separately before a new production.

---

## 1. Visual Style System

### 1.1 Shared visual language

| Component | Observed [O] | Original production specification [R] |
|---|---|---|
| Format | Vertical chessboard viewed from a shifting oblique perspective; generous floor in the opening, cropped board in tactical close-ups | 1080 × 1920 master if performance permits; 720 × 1280 preview/final on low-end hardware |
| Art direction | Stylized 3D explanatory visualization with familiar Staunton-like silhouettes, exaggerated eyes, recognizable chess notation and semi-realistic wood | Develop distinct piece profiles, eye shapes, wood finish and environment palette; keep the clear silhouette system |
| Chessboard | 8 × 8 cream/dark warm-wood cells; enlarged rounded wooden rim; rank/file labels | Build 64 indexed tiles, separate border geometry, subtle bevel; use one reusable wood atlas |
| Floor | Large cool blue-grey alternating grid extending beyond board; uncluttered background | Use a procedural checker material or tiny repeating texture on one plane; no extra environment clutter |
| Materials | Glossier dark pieces, bright ivory pieces, variable wood grain; strongest values are bright eyes and colored tactical overlays | Physically based materials; use diffuse/base-color, roughness and restrained specular. Avoid expensive reflection probes if unnecessary |
| Lighting | Defined directional shadows from pieces and board, visibly brighter wood/piece surfaces, cool surrounding floor; no obvious elaborate background lighting | Single main shadow light plus ambient/hemisphere fill; baked or inexpensive contact shadows if performance requires |
| Graphics | Yellow active-square glow and selected piece outline/tint; red attack squares, arrows/lines and threatened-piece tint; occasional cyan directional arrows, red crosses and end reaction emoji | Implement overlays as independent board-space geometry plus simple billboard icons; reserve color for tactical meaning |
| Typography | Centered near relevant action, bold white sans-serif with thick black outline; mostly single-word captions, not a static subtitle paragraph | Use a licensed bold typeface; make placement adaptive and avoid covering active piece heads or tactical endpoints |
| Framing | No decorative UI or persistent scoreboard visible in representative frames; chessboard and move explanation dominate | Keep scene simple and prioritize the active move over branding or extra labels |

### 1.2 Palette and surface system

Approximate design equivalents [E/R], not sampled pixel values or exact reference colors:

| Token | Suggested hex | Use |
|---|---|---|
| Board light | #D8B98C | Light wood |
| Board dark | #713B22 | Dark wood |
| Board rim | #884523 | Rounded frame |
| White piece | #E7E5E1 | Neutral ivory |
| Dark piece | #30201A | Near-black brown |
| Floor light | #4D6991 | Cool grid |
| Floor dark | #304D77 | Cool grid |
| Active | #FFE000 | Move / origin / destination |
| Threat | #FF2525 | Attack and danger |
| Alternative | #86DBEE | Candidate or escape path |
| Caption | #FFFFFF / #101010 | High-contrast fill / outline |

[O] Warm wood and ivory contrast with cool floor; saturated signals are rare and therefore stand out. [R] Keep one or two saturated tactical overlays visible per beat except when showing simultaneous threats. A subtle contrast hierarchy is more useful than gratuitous bloom.

Suggested initial roughness [R]: ivory 0.38–0.55; dark pieces 0.26–0.45; wood 0.42–0.65. Metallic 0.0. These are tuning ranges, not material measurements.

### 1.3 Composition and depth

- [O] Opening shots present the entire board diagonally; tactical shots cut or move closer so board edges can leave the vertical frame.
- [O] A human figure appears in four clips: blue shirt, dark trousers/jeans, seated or positioned behind the far side, with hands near the board. The eyes and chess pieces, not the human, carry most of the visual explanation. The human is absent in sampled V01 and V04 views.
- [O] Piece heights and perspective establish foreground/midground/background, with the chess king/queen tall relative to pawns. The visible floor pattern and strong shadows make spatial motion readable.
- [R] The composition should keep critical source and destination squares visible at the same time, then favor the payoff piece. Set vertical UI-safe margins to roughly 8% top, 16% bottom, 8% left and 12% right as a starting point, reviewed in the actual publishing crop.

## 2. Character & Environment System

### 2.1 Modular reusable assets

[O] The clips share recognizable chess role silhouettes: pawn sphere/head and collar, rook crenellation, knight horse head, bishop pointed/cleft head, taller queen/king profiles. Cartoon eyes humanize the pieces while preserving role recognition. Dark eyes contrast against light sclera. Some pieces are viewed from behind, so eyes are not always visible.

The following are original design targets [R], scaled against a 1-unit square. They are not reverse-engineered mesh measurements:

| Asset | Count in standard position | Height (tile units) | Base diameter | Proposed low-poly triangle budget per mesh |
|---|---:|---:|---:|---:|
| Pawn | 16 | 0.70 | 0.42 | 250–450 |
| Knight | 4 | 1.15 | 0.57 | 600–1,000 |
| Bishop | 4 | 1.25 | 0.53 | 350–650 |
| Rook | 4 | 0.95 | 0.58 | 350–650 |
| Queen | 2 | 1.45 | 0.64 | 500–800 |
| King | 2 | 1.65 | 0.66 | 500–800 |
| Eye pair | up to 32 sets | ball diameter ≈0.09–0.13 | — | 80–160 total |
| Board & rim | 1 | 0.20–0.30 thickness | 8 × 8 cells, rim 0.45–0.65 per side | 250–700 |
| Optional opponent character | 1 | proportional to board, tuned in frame | — | 3,000–6,000 if needed |

Create six unique piece meshes reused across both sides and material variants; separate eye pivots permit simple gaze control. Board index and piece identity must be stable across shots.

**Environment:** Single large floor plane, board, 32 chess pieces, optional opponent figure, camera/light rig, tactical overlays and captions. Avoid modeling a detailed room: its absence is part of the observed clean instructional framing.

**Rig strategy [R]:** Chess pieces primarily use rigid object transforms, not full skeletal rigs. Optional pivot controls for gaze, brief tilt and bounce. The human can have a restrained idle loop or be omitted, as in two references. Human facial rigging, cloth simulation or realistic hands are not necessary for the core effect.

### 2.2 Board coordinate convention [R]

Define a1 = (-3.5, 0, +3.5), h8 = (+3.5, 0, -3.5), with x=file index−3.5, z=3.5−rank index, y=0 at board surface; rank index is zero-based (rank 1 = 0). Light/dark side orientation is a camera choice, not a change to chess state. Piece roots sit on the board surface. Coordinates are implementation recommendations, not extracted world-space transforms.

Use a chess rules engine or independent validated move-state table so that capture, check, castling and promotion are legal; do not infer the full games from this sparse visual analysis.

---

## 3. Motion & Camera System

### 3.1 Timestamped representative observations

The sheet uses four extracted frames per video. Additional timestamps here come from the sparse frame inspection. Caption fragments are quoted only where visually legible.

| ID | Establish / opening | Development / escalation | Reveal / close |
|---|---|---|---|
| V01 | 0.00: full board, “If”; 0.50–1.00: close view and pawn to e4; 1.50–2.00: matching dark pawn movement | 3.57: highlighted white knight; 7.14–17.86: alternating knight positions, yellow selection, angle changes; 21.43: tighter near-front view | 25.00: red tactical line and yellow knight; 28.57–32.14: red arrow and highlighted pieces around threatened king; 35.38: close final group of pieces, overlay/caption absent |
| V02 | 0.00: wide board and figure; 5.17: red threat arrow and yellow knight; 10.33: red target, selected dark knight, “attack” | 15.50: yellow pawn; 20.63: glowing file/path; 25.80: red lateral path near white back rank; 30.97: red arrow onto highlighted white knight | 41.27: paired red arrows and red cross, “square”; 46.43: dark queen highlighted; 51.38: pink threatened king and crying emoji in white reaction panel |
| V03 | 0.00: full board and figure, “If”; 5.33: highlighted white pawn; 10.63: highlighted dark queen, “behind” | 21.23: white piece on yellow path; 26.53: highlighted dark queen and extended yellow path, “grabs”; 31.83: red arrow targeting dark queen | 37.13: red aligned attack route targeting several pieces, “his”; 42.43: dark bishop and yellow path, “takes”; 52.82: threatened white king and crying emoji |
| V04 | 0.00: full board, no human visible; 10.20: red attack line from white bishop across dark knight/queen area, “to” | 20.40: red arrow between knight and pawn, “knight”; 30.57: selected dark knight, “his”; 35.67: widened angle and long yellow diagonal path, “jumps” | 40.77: highlighted bishop in the white side, “takes”; 45.87–50.75: stable wider final board, no reaction panel in endpoint sample |
| V05 | 0.00: full board with figure; 9.40: yellow active knight, cyan arrow, “your” | 18.81: selected white queen; 28.21: elevated dark knight with detached shadow; 32.91: elevated white knight, “jumps” | 37.61: long red attack lines, threatened dark king; 42.32: red crosses over pieces and threat to king; 46.82: crying emoji panel |
| V06 | 0.00: full board and figure, “Instead”; 8.84: selected dark pawn, “grab” | 17.69: red arrow from dark pawn toward white knight; 26.53: long red attack line and pink king; 30.96: selected white queen, “queen” | 35.38: stable board, “thinking”; 39.80: two cyan arrows from knight with threatened king; 44.02: close final attack geometry and crying emoji |

**Scene boundary interpretation [E]:** Each video behaves as one persistent chess scene with successive shot/attention states. The 0–0.5 s opening change is confirmed for V01 only; other exact cuts are unresolved. Keyframe intervals cannot identify every pan, hard cut, motion begin/end or capture. Use the rows above as approximate editorial beat spans, not an edit decision list.

### 3.2 Measured / estimated motion in the detailed opening window (V01)

| Time | Observed state [O] | Inference [E] |
|---:|---|---|
| 0.00 | Full diagonal board, “If” | Establishing shot |
| 0.50 | Board fills/crops frame; white pawn selected on starting square, “start” | Rapid camera reframe occurred in ≤0.5 s; cannot distinguish a continuous dolly from a cut |
| 1.00 | White pawn appears on e4 and yellow trail covers its file, “e4” | Two-square displacement (2 tile units); action resolved over sampled interval ≤0.5 s if endpoint states are settled; nominal sampled interval speed ≈4 tiles/s |
| 1.50 | Black pawn selected opposite, “and” | Second action anticipates mirror move |
| 2.00 | Opposing pawn appears on e5, yellow path, “e5,” | Two-square displacement in sampled ≤0.5 s; nominal sampled interval speed ≈4 tiles/s |
| 2.50 | New angle; white knight indicated on starting square | Camera reorients attention |
| 3.00 | White knight visibly airborne/intermediate, separated shadow, “out” | Knight hop, not only flat sliding; height and exact duration unresolved |
| 3.57 | White knight highlighted in changed position | Action reached a new board state by this sample |

[O] At 0.00–0.50, the square's apparent screen size increases substantially (the board fills/crops the view). [E] Roughly 1.5–2× scale increase in central tile width, but perspective changes make a single zoom factor unreliable. No physically accurate camera translation or FOV was measured.

[O] Across clips raised knights and bishops sometimes show detached shadows. No exact lift height or easing can be measured from these isolated samples. Captures are indicated by board state changes and colored markers; whether a piece fades, physically travels off-board or disappears immediately remains unverified.

### 3.3 Reusable animation presets — implementation values [R]

Use deterministic simulation driven by time/frame rather than frame-dependent physics. Coordinates below use tiles.

| Preset | Translation / direction | Duration | Rotation / easing | Purpose |
|---|---|---:|---|---|
| Select | No translation; yellow square + outline ramp | 0.10–0.18 s | Ease-out | Establish upcoming move |
| Pawn slide | 1–2 tiles along file; 1 tile diagonal for capture | 0.20–0.42 s | Cubic ease-in-out; 0–3° optional tilt | Fast legible setup |
| Rook/Bishop/Queen slide | Legal straight/diagonal path; distance = tile displacement | 0.25–0.60 s | Ease-in-out; keep orientation stable | Longer threat lines |
| Knight hop | (±2, ±1) or (±1, ±2); horizontal distance √5 tiles | 0.35–0.55 s | Height 0.30–0.55 tiles, +/−8° tilt max; ease-out landing | Visible leap |
| Capture | Mover reaches occupied destination at legal endpoint; target hides at impact | 0.30–0.55 s | Optional target scale 1→0 over 0.10–0.18 s; no lingering collision | Clearly resolve board state |
| Threat reveal | Draw arrow from legal attacker to target along intended tactical direction | 0.12–0.24 s | Linear or ease-out reveal, target tint ramp | Explain danger |
| Alternative/escape | Cyan arrow(s) to candidate squares | 0.15–0.25 s | Ease-out | Explain options |
| Blocked square | Red X or blocked target marker | 0.12–0.20 s | Small scale pop 0.85→1 | Explain why escape is invalid |
| Payoff | Hold threatened piece and attack graph; optional original reaction sticker | 0.7–1.3 s | No gratuitous camera spin | Allow consequence to register |

For a noncapturing move, set xz(t)=mix(start,end,smoothstep(t)); for hops add y(t)=baseY+4*h*t*(1-t), t in [0,1]. Use easing on xz, choose vertical curve independently, and set the end transform exactly. Nominal move speed = distance/duration (e.g. 2 tiles/0.4 s = 5 tiles/s; not claimed reference speed).

Overlay values [R]: board-plane offset 0.006–0.015 units to avoid z-fighting; arrow shaft width 0.10–0.15 units, head width 0.24–0.32 units, square overlay opacity 0.55–0.85; target tint 0.35–0.65. Simulate glow with soft additive overlay textures before using full-screen bloom. Yellow active selection, red attack/invalid, cyan alternatives; avoid presenting a speculative line as a legal move.

### 3.4 Camera language

[O] Clear changes between full diagonal board; mid-close overhead/oblique; close front-facing back-rank shots. Reframing follows the active tactical area. Floor perspective and board edge orientation change, suggesting camera angle/position changes. Exact orbital angular displacement and continuous motion paths remain unknown.

Reusable camera rigs [R]; elevation means angle above board plane, FOV is vertical perspective FOV:

| Rig | Elevation | Azimuth (relative to player's view) | FOV | Target / framing | Timing |
|---|---:|---:|---:|---|---|
| Establish | 55–70° | 30–50° | 40–50° | Board center; whole board visible | 0.2–0.5 s to action |
| Teaching | 42–58° | 0–25° | 38–48° | Between current source/destination | 0.25–0.50 s reframe |
| Diagonal tactic | 40–55° | ±25–45° | 35–45° | Active attack corridor | 0.3–0.6 s orbit/reframe |
| Payoff | 25–40° | 0–15° | 35–45° | Threatened king/queen; preserve relevant pieces | 0.35–0.65 s push |
| Reset / summary | 50–65° | ±20–40° | 40–50° | Full or expanded board | 0.4–0.7 s |

Prefer varying the camera target and radial distance while maintaining a readable lens. Compute framing by projecting move endpoints and threatened pieces into the viewport; increase radius until points are within safe margins. Animate camera target and position with cubic ease-in-out. Test camera clipping, neighboring piece occlusion and horizontal mirroring. Never assume all shots are actual continuous camera orbits.

---

## 4. Editing & Audio System

### 4.1 Editing and captions

- [O] The six videos start with a visually similar whole-board frame and a single word in sampled openings: five “If”, one “Instead”. V01 advances to action by 0.50 s. Each clip uses successive board states and cue highlights rather than diversifying into unrelated locations.
- [O] Sampled V01 captions: 0.00 “If”; 0.50 “start”; 1.00 “e4”; 1.50 “and”; 2.00 “e5,”; 3.00 “out”. These are sampled fragments, not a full caption transcript. The caption at 2.50 is not readable/present in the selected sample.
- [O] Typical captions are 1 word (occasionally short text, punctuation, or notation), positioned near the current tactical subject. At 360 × 640 review scale, large captions appear roughly 20–27 px high including outline [E]. Text sits above board geometry rather than in a persistent bottom band.
- [O] Four clips end on a pink/red threat plus crying emoji reaction sticker (V02/V03/V05/V06); V01 and V04 do not show one at the sampled endpoints. A reaction panel provides a compact emotional punctuation without a lengthy outro.
- [E] Rapid word replacement and repeated highlighted-move changes create an impression of dense rhythm. The opening sample shows visible word changes on a 0.5 s grid, but cannot prove an exact cadence or WPM across all clips.
- [R] For an original production, schedule editing in a timecoded event list instead of ad hoc scene lengths: visual cue → move → settle → spoken explanation → reveal. Avoid unnecessary cuts that disrupt board orientation.

**Caption and cue defaults [R]:**
- Word group: 1–3 words; typical hold 0.22–0.50 s, determined by actual narration timestamps. Rule exceptions for longer chess notation or unfamiliar terms.
- Font size: 4.5–6% of output height for short emphasis captions; adapt text width/placement, thick contrasting outline. Prefer readable 2-line layouts to unreadably large words.
- Caption positioned near projected active piece, clamped within safe area. Animate only opacity or a subtle 0.96→1 scale over 0.08–0.12 s; avoid constant bouncing.
- First move visible within roughly 0.5–1.5 s; setup action beats typically 0.6–1.5 s; decisive reveals hold ~0.7–1.3 s. These are production starting points, not measurements of all reference cuts.

### 4.2 Audio status and proposed synchronization architecture

[U] Audio tracks are present, but contents are inaccessible. It is not possible to reliably determine narration style, speed, language, music genre/tempo, SFX, or exact audiovisual synchronization. Do not invent transcript text or attribute SFX to the references.

For a later approved production [R], use actual recorded narration as master timing; obtain word-level timestamps via an available alignment method, manually check notation pronunciation, then map board actions to relevant word markers. Reserve optional SFX event slots for selection, movement, landing, capture, threat reveal and payoff. These are new design recommendations, not observed sounds. Use original or authorized audio. FFmpeg can mux the finished picture with authorized audio, normalize/mix after measurement and verify 9:16 delivery.

---

## 5. Narrative & Hook System

### 5.1 Cross-reference pattern

Filename metadata indicates a conditional chess scenario, opponent makes an apparently reasonable move, trap develops, opponent suffers unexpected consequence. Visually, the high-level grammar is repeatedly demonstrated by selective highlights, changed piece positions, tactical attack lines, and final threat/piece grouping. The exact voiceover structure is not accessible.

| Video | Metadata-derived premise [O: filename only] | Distinctive visual device [O] | Likely editorial purpose [E] |
|---|---|---|---|
| V01 | Mirroring the other player's moves fails | Alternating similar active pawn/knight states; late threat graphics; no end reaction panel visible | Pattern recognition → break expectation |
| V02 | Free knight opens route toward castled king | Long file glow, capture/threat arrows, red crosses | Make an apparently safe move look progressively dangerous |
| V03 | Early pawn bait and later queen consequence | Queen pursuit/attacks, aligned multiple red targets; final emoji | Curiosity about how a seemingly small advantage turns |
| V04 | Pinned knight and apparently free pawn | Long diagonal attack corridor; wider final board instead of reaction sticker | Show geometric tactical relationship clearly |
| V05 | Six-move outcome against solid defence | Early cyan alternative, visibly raised knight, red file, blocked escapes | Compress the explanation into a fast bounded challenge |
| V06 | Pawn then queen sacrifice | Repeated bait, long red ray, two cyan options around knight, payoff emoji | Escalate apparent material loss into a tactical reversal |

### 5.2 Reusable narrative structure [E/R]

These proportions are recommended starting budgets, not measured script lengths; adapt to actual legal move count and recording:

| Stage | Share of running time | Function |
|---|---:|---|
| Hook | 0–8% | Present a specific board situation and implied tactical surprise |
| Setup | 8–28% | Establish the necessary moves using minimal visual clutter |
| Escalation | 28–65% | Alternate action/reaction; make consequences legible |
| Reveal | 65–92% | Explain the decisive tactic and why normal responses fail |
| Payoff | 92–100% | Hold final board and optional brief emotional beat; end cleanly |

Potential retention mechanisms [E]:
1. Curiosity gap: viewer wants to discover why the obvious move is a mistake.
2. Clear mental model: consistent board and camera orientation, move color, threat lines and large chess silhouettes reduce decoding effort.
3. Micro-payoffs: each moved/highlighted piece resolves a question and creates the next.
4. Increasing stakes: pawn/position advantage develops toward a decisive attack or trap.
5. Emotional anthropomorphism: expressive eyes and occasional reaction graphic turn an abstract board into a character conflict.
6. Concrete ending: final state makes the reversal visible instead of explaining only through words.

These mechanisms are plausible design explanations, not measured retention data. The goal is to develop an original storytelling and visual identity, not reproduce the reference creators' scripts, exact character likenesses or shot sequences.

---

## 6. Production Recommendations

### 6.1 Feasibility on low-end hardware

| Technique | Practical route | Relative cost | Limitation / lightweight alternative |
|---|---|---|---|
| Chessboard, six role shapes, repeated pieces | Model via verified Sculta operations or simple lathe/beveled primitive geometry; Three.js scene instances | Low | Not dependent on a human rig or custom sculpt |
| Wood, checker floor, basic highlights | Shared small textures/procedural materials; simple world-space overlays | Low | Avoid 4K textures and costly environment reflections |
| Piece movement, hop, gaze | Three.js transform interpolation and separate eyes; no skeletal rig needed | Low | Validate all move endpoints and captures with chess state |
| Camera reframing | Timecoded target, pose and framing functions | Low | Avoid costly physics; use deterministic interpolation |
| Red/cyan arrows and X marks | Flat mesh geometry or transparent sprites | Low | Simple depth-tested overlays, no expensive volumetrics |
| Photoreal human opponent | Only if verified assets/rig available | High | Omit as in V01/V04, use an original simplified low-poly character, restrained idle only |
| Shadows and glow | Single directional or spot shadow, low-resolution shadow map, soft glow sprites | Medium | Use blob/contact-shadow planes and emissive overlays in preview; avoid ray tracing/full-resolution bloom |
| Text, reaction graphics, export | Frame-synced overlay layer and FFmpeg output | Low–medium | Use original graphic treatment and licensed fonts; test consistent 30 fps |
| Complex facial/hand animation | Requires verified model and rig controls | High | Eliminate lip sync/hand interaction; use chess-piece gaze and posture instead |

### 6.2 Sculta verification gate

[U] Do not assume Sculta supports mesh modifiers, topology generation, material baking, rigging, animation, GLB export, Blender integration, or any particular command. Before production, inspect only the actual installed skill documentation and tool schemas, confirm model/export operations with a tiny proof of capability, and choose the fallback if needed:

- Mesh creation and export supported → generate reusable original board/piece assets and export to a verified Three.js-compatible format.
- Geometry only → handle materials, transforms, animation and camera in Three.js.
- No usable mesh export → create simple original procedural Three.js geometry or use another user-approved modeling workflow.
- Human model is optional and should not block delivery.

### 6.3 Suggested division of responsibilities

- **GPT:** Analyze reference patterns; later develop an original concept, validate outline and coordinate production (after approval).
- **Codex:** Implement one reusable chess scene, validated move event system, caption and overlay layer, deterministic camera, render controls and export pipeline.
- **Sculta:** Only verified modeling operations; separate mesh models and materials from timing system.
- **Three.js:** Scene presentation, instancing, world-space overlays, lighting and camera; object-transform animation.
- **FFmpeg:** Assemble frames, encode vertical video, combine separately provided/authorized audio and inspect export parameters.

[R] Prioritize a repeatable scene toolkit over individually coding every shot. Record a timecoded event model: `timeStart, timeEnd, boardStateBefore, move, cameraPreset, highlights, caption, audioCueId`. Keep chess state separate from scene state. Generate frame N from N/30 to avoid capture drift. Render only selected frames for QA, then the final sequence.

### 6.4 Initial quality and compute budgets [R]

| Parameter | Draft / low-end | Final (if tested stable) |
|---|---|---|
| Resolution | 360 × 640 or 540 × 960 | 720 × 1280; optionally 1080 × 1920 |
| Timeline FPS | 30, fixed | 30, fixed |
| Geometry | Chess set/board/eyes ≲30k visible tris; omit human initially | Similar; optional low-poly human after profiling |
| Textures | 512–1024 px shared atlas | 1024 px where close-up wood requires |
| Shadows | 512–1024 px or blob/contact shadows | 1024–2048 if needed and stable |
| Postprocessing | None; sprite glow | Restrained glow only if stable |
| Rendering | Offline frame batches; 1 scene in memory | Deterministic frame sequence, encode with FFmpeg |

Performance numbers are budget targets, not benchmark results. Verify local available RAM/VRAM, frame-render time and export throughput before increasing quality. Rendering 45 s at 30 fps requires 1,350 final frames, so render short test windows first and avoid repeated whole-video renders.

### 6.5 Quality priorities (highest leverage)

1. Correct chess state and clear cause-effect visual explanation.
2. Strong role silhouettes, readable eyes, coherent board color and proportion.
3. Tactical cue consistency: correct arrows, active/target square, meaningful color.
4. Accurate frame-synced movement, captions and narration, once accessible.
5. Deliberate camera framing that reveals rather than obscures the move.
6. Consistent directional shadows and tactile materials.
7. Optional human actor, detailed reactions and extra polish only after core sequence works.

### 6.6 Approval checkpoint

Reference analysis complete. Next phase requires the user's approval and verification of the installed Sculta skill. No original script, new assets or video production should begin before that checkpoint.

