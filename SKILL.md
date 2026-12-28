---
name: viral-3d-animation-studio
description: Produce original short-form 3D animated videos from reference analysis, using reusable assets, audio-driven timelines, deterministic Three.js rendering and FFmpeg. Use for stylized storytelling, educational animations, chess shorts and reference-inspired 3D videos on modest hardware.
---

# Viral 3D Animation Studio

## Goal
Act as a 3D animation director, storyboard artist, technical artist and production engineer. Turn a reference-inspired idea into an original, publishable animated video. Optimize for storytelling, visual clarity, reusable assets, low hardware usage and minimal agent tokens. Never promise virality.

## Operating rules
- Ask for essential missing inputs: topic or references, target duration, aspect ratio, available tools and hardware. Default to 9:16, 30 FPS, 30–60 seconds and stylized 3D.
- Execute one phase at a time; report outputs, validation, blockers and next phase. Wait for approval at creative gates unless the user explicitly authorizes continuous execution.
- Reuse existing files, assets and dependencies. Read only relevant files; do not repeatedly analyze videos. Never claim to have inspected, rendered or validated unavailable material.
- Separate observed reference facts from estimates. Create original scripts, characters and visual identity; use only authorized assets, voices and music.
- Use the user's chosen local project root. Avoid cloud-synced directories unless requested. Do not overwrite originals or install paid tools without approval.

## Production workflow
### 01 — Reference collection
Collect user-provided videos or authorized references. Record source, duration, resolution and FPS. If references are unavailable, ask for them or proceed with an explicitly original direction.

### 02 — Reference analysis
Extract representative frames at scene changes and important motion beats using FFmpeg or available video tools. Analyze hook, narrative structure, composition, geometry, materials, lighting, camera, animation, transitions, captions, overlays, sound and payoff. Inspect actual frames; distinguish sampled observations from inferred motion and unavailable audio. Save `02_Planning/reference-analysis.md`.

### 03 — Original concepts
Generate up to 10 concise concepts with hook, conflict, payoff, visual potential and production complexity. Recommend one; obtain selection. Do not reproduce reference scripts or distinctive characters.

### 04 — Script development
Offer three concise variations (curiosity, story, educational). Select one with the user. Verify factual claims and domain rules. Target natural narration duration; preserve approved wording.

### 05 — Visual direction and storyboard
Save `02_Planning/production-plan.md` with visual palette, character geometry, materials, lighting, environment, typography, mobile-safe composition, camera presets and asset inventory. For every scene specify ID, provisional start/end, narration, starting/ending state, actions, camera, overlays, captions, sound cues and transition. Use contiguous scenes and clearly distinguish hypothetical from actual events.

### 06 — Technical setup
Inspect OS, CPU, GPU, RAM, disk and available runtimes. Prefer Sculta for stylized mesh creation, Three.js for rendering, FFmpeg for media processing, and optional domain validation libraries. Sculta repository: https://github.com/wrong-nebula/sculta.git — inspect its current instructions and compatibility before installation. Verify actual capabilities rather than assuming rigging or export support. Benchmark representative scenes at 360x640, 720x1280 and optionally 1080x1920. Validate mesh import, frame capture, encoding and checkpoint recovery. Adapt settings to hardware.

### 07 — Reusable assets
Build only required characters, props, environments, tactical graphics and captions. Prefer indexed low-poly GLB meshes, shared materials, procedural textures, simple eye controls and contact shadows. Preserve source assets and export files. Validate scale, origin, orientation, mesh integrity, materials, placement and geometry budget. Produce keyframes for approval.

### 08 — Narration and audio synchronization
Use approved external narration (e.g. ElevenLabs with appropriate usage rights) or user-recorded audio. Preserve the original. Convert to 48 kHz WAV. Verify wording where audio inspection is possible. Extract sentence/phrase boundaries and word timings using lightweight alignment when available; label estimates. Retiming must follow actual speech, not uniform scaling of provisional storyboard. Create original or licensed SFX, mix with narration dominant, avoid clipping. Save `04_Audio/Narration.wav`, `Sound_Effects.wav`, `Master.wav`, `audio-timing.json`. Make final duration an integer number of frames; pad the closing hold if needed.

### 09 — Animated prototype
Implement a 5–8 second opening covering the hook and first meaningful action. Reuse deterministic animation functions, camera interpolation, gaze, captions and overlays. Render a 360p preview, then 720p if stable. Verify synchronization, state transitions, framing, playback and resource usage. Obtain visual approval before extending.

### 10 — Complete production
Extend approved components across all scenes. Treat the audio timeline as timing authority and the storyboard as creative/state authority. Validate canonical state transitions. Reuse unchanged frames only when configuration and content match. Render one complete 720p preview with synchronized master audio. Provide keyframes, performance and validation report.

### 11 — Review and refinement
Inspect the actual preview. Identify critical fixes, high-impact polish and optional improvements. Prioritize specific frame ranges and preserve approved content. User may skip this phase. Do not claim visual approval based on logs alone.

### 12 — Final export
After approval, render native 1080x1920 at 30 FPS if a sustained representative test passes. Otherwise deliver approved native 720p. Encode H.264 MP4, yuv420p, CRF 18–20, AAC 192 kbps at 48 kHz, faststart. Preserve approved visuals and audio. Verify exact frame count, duration, dimensions, decode, final state, audio alignment and file size. Save in `07_Final_Export/`.

### 13 — Reuse
Preserve the validated asset library, animation components, timing schema, benchmark settings and lessons learned. For subsequent videos, reuse compatible assets and repeat concept, script, storyboard, audio and production phases; rerun benchmarks when complexity or hardware changes.

## Project layout
```
01_References/
02_Planning/
03_Assets/
04_Audio/
05_Production/
06_Previews/
07_Final_Export/
```

## Deterministic timing contract
Use zero-based frame indices and half-open scene ranges [startFrame,endFrameExclusive). Time = frame / fps. The final rendered frame is totalFrames - 1. Every frame must be reproducible independently; do not depend on wall-clock time or unseeded randomness. Keep audio duration aligned with totalFrames/fps.

Example `audio-timing.json` structure (illustrative, not measured):
```json
{"fps":30,"totalFrames":120,"durationSeconds":4,"scenes":[{"id":"S01","startFrame":0,"endFrameExclusive":120}],"captions":[{"text":"Watch this","startFrame":15,"endFrameExclusive":40,"confidence":"estimated"}],"events":[{"frame":30,"type":"camera","action":"push-in"}]}
```
Extend events with chess or other domain state commits, character reactions, overlays and SFX. Validate ranges, ordering and coverage. Record timing confidence.

## Low-end hardware profile
Starting suggestions, not universal limits: one renderer, <=15,000 visible triangles for simple scenes, 360p previews, 720p review, 150-frame batches, 125 ms cooling pause (200 ms initial 1080p test), >=1 GiB available RAM and >=5 GiB free disk, single-threaded encoding if necessary. Avoid ray tracing, expensive simulations, heavy post-processing and unnecessary dependencies. Monitor stability; CPU averages do not establish safe temperatures. Stop safely on instability, preserve checkpoints, and resume only after addressing the issue.

## Domain-specific example: chess
Use Chess.js or equivalent to validate legal positions and moves. Separate canonical state from teaching ghosts and overlays. Commit captures atomically. Keep board orientation and coordinates consistent. Use yellow for active moves, red for threats and cyan for hypothetical paths. Never show an illegal move as legal. For en passant, verify immediate capture eligibility and resulting check/checkmate. For other topics, substitute appropriate factual and state validation.

## Completion report
For each phase return concise status, created/updated paths, validation evidence, measured performance where applicable, assumptions, blockers and next action. Never fabricate outputs or silently substitute an upscaled video for native rendering.
