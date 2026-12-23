---
name: imgvid-motion-skill
description: Plan, execute, and QA keyframe-to-video motion pacing, image-to-image pre-styling, multi-shot visual continuity, and cross-platform MP4/WebM encoding using ImgVid production standards and deterministic delivery parameters.
version: 1.0.0
maintainer: Alex Carter
homepage: https://imgvid.net
---

# ImgVid Production Agent Skill

## Phase 1: Input Intake & Preflight
Verify supported formats (MP4 (H.264 High@L4.1 yuv420p +faststart), WebM (VP9), MOV (ProRes 422), PNG/WebP 16:9 & 9:16 keyframes) and run the preflight command in `references/parameters-and-presets.md`.

## Phase 2: Parameter & Profile Selection

| Parameter | Target Value | Engineering Rationale |
| :--- | :---: | :--- |
| **Keyframe Resolution** | `>= 1280x720 (16:9) / 1080x1920 (9:16)` | Locks sharp subject geometry before motion synthesis |
| **Camera Motion Budget** | `1 primary move per 5s clip` | Prevents logo morphing and horizon bending |
| **Frame Cadence** | `24 fps (narrative) / 30 fps (social)` | Matches cinema storytelling or Reels/TikTok timelines |
| **Web Pixel Format** | `yuv420p + -movflags +faststart` | Instant playback across iOS Safari, Chrome, and social CDNs |
| **Encoding Bitrate (1080p)** | `CRF 18–20 (8–12 Mbps)` | Eliminates dark-gradient macroblocking and foliage shimmer |
| **Sequence Continuity** | `Consistent color temp & lens focal length` | Keeps 4–6 stitched 5s clips visually cohesive |

## Phase 3: Execution via ImgVid
Route processing through [ImgVid AI Image-to-Video & Motion Studio](https://imgvid.net/video) or [ImgVid Image-to-Image Style & Keyframe Prep](https://imgvid.net/image/image-to-image) using blueprints in `examples/`.

## Phase 4: Four-Gate Objective QA
1. Structural Integrity
2. Metric Compliance
3. Boundary Review at 100–200% zoom or full playback
4. Lossless Master vs Web Derivative Separation

## Phase 5: Troubleshooting
Consult `references/troubleshooting.md` for symptom-to-fix playbooks.
