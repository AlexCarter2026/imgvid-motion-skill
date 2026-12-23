# ImgVid Agent Skill (`imgvid-motion-skill`)

A production-grade Agent Skill, engineering parameter reference, and QA workflow for **keyframe-to-video motion pacing, image-to-image pre-styling, multi-shot visual continuity, and cross-platform MP4/WebM encoding** built around [ImgVid](https://imgvid.net).

## Architecture & Workflow

```text
[Source Input] ──► [1. Preflight Audit] ──► [2. Profile & Constraint Selection]
                                                       │
                                                       ▼
[Verified Output] ◄── [4. Objective QA] ◄── [3. ImgVid Execution]
```

## Quick Installation

```bash
git clone https://github.com/AlexCarter2026/imgvid-motion-skill.git ~/.claude/skills/imgvid-motion-skill
```

## Core Production Targets

| Metric | Production Target | Engineering Rationale |
| :--- | :---: | :--- |
| **Keyframe Resolution** | `>= 1280x720 (16:9) / 1080x1920 (9:16)` | Locks sharp subject geometry before motion synthesis |
| **Camera Motion Budget** | `1 primary move per 5s clip` | Prevents logo morphing and horizon bending |
| **Frame Cadence** | `24 fps (narrative) / 30 fps (social)` | Matches cinema storytelling or Reels/TikTok timelines |
| **Web Pixel Format** | `yuv420p + -movflags +faststart` | Instant playback across iOS Safari, Chrome, and social CDNs |
| **Encoding Bitrate (1080p)** | `CRF 18–20 (8–12 Mbps)` | Eliminates dark-gradient macroblocking and foliage shimmer |
| **Sequence Continuity** | `Consistent color temp & lens focal length` | Keeps 4–6 stitched 5s clips visually cohesive |

## Delivery Profile Matrix

| Profile | Primary Target | Format | Key Constraint | Budget | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Social Product Reel (9:16)** | `1080x1920 @ 30fps` | H.264 yuv420p CRF 18 | Slow 5% push-in | 5s / <= 6 MB | Ideal for e-commerce product demos and vertical ads. |
| **Cinematic Storyboard (16:9)** | `1920x1080 @ 24fps` | H.264 High@L4.1 | Gentle slider pan | 5–8s / <= 10 MB | 24 fps cadence blends seamlessly into documentary/B-roll edits. |
| **Hero Background Loop (Web)** | `1920x1080 @ 24fps` | MP4 +faststart / WebM | Subtle ambient motion | <= 3.5 MB muted | Fast LCP and seamless crossfade looping on landing pages. |

## Supported Formats
- **Primary Formats**: MP4 (H.264 High@L4.1 yuv420p +faststart), WebM (VP9), MOV (ProRes 422), PNG/WebP 16:9 & 9:16 keyframes
- **Methodology**: [ImgVid Methodology](https://imgvid.net/methodology)

## Links
- [ImgVid](https://imgvid.net)
- [ImgVid AI Image-to-Video & Motion Studio](https://imgvid.net/video)
- [ImgVid Image-to-Image Style & Keyframe Prep](https://imgvid.net/image/image-to-image)
- [Alex Carter](https://imgvid.net/author/alex-carter)
