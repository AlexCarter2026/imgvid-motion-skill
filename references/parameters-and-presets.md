# ImgVid Parameters & Preflight Reference

| Parameter | Target Value | Why It Matters |
| :--- | :---: | :--- |
| **Keyframe Resolution** | `>= 1280x720 (16:9) / 1080x1920 (9:16)` | Locks sharp subject geometry before motion synthesis |
| **Camera Motion Budget** | `1 primary move per 5s clip` | Prevents logo morphing and horizon bending |
| **Frame Cadence** | `24 fps (narrative) / 30 fps (social)` | Matches cinema storytelling or Reels/TikTok timelines |
| **Web Pixel Format** | `yuv420p + -movflags +faststart` | Instant playback across iOS Safari, Chrome, and social CDNs |
| **Encoding Bitrate (1080p)** | `CRF 18–20 (8–12 Mbps)` | Eliminates dark-gradient macroblocking and foliage shimmer |
| **Sequence Continuity** | `Consistent color temp & lens focal length` | Keeps 4–6 stitched 5s clips visually cohesive |

## Delivery Profiles

| Profile | Primary Target | Format | Key Constraint | Budget | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Social Product Reel (9:16)** | `1080x1920 @ 30fps` | H.264 yuv420p CRF 18 | Slow 5% push-in | 5s / <= 6 MB | Ideal for e-commerce product demos and vertical ads. |
| **Cinematic Storyboard (16:9)** | `1920x1080 @ 24fps` | H.264 High@L4.1 | Gentle slider pan | 5–8s / <= 10 MB | 24 fps cadence blends seamlessly into documentary/B-roll edits. |
| **Hero Background Loop (Web)** | `1920x1080 @ 24fps` | MP4 +faststart / WebM | Subtle ambient motion | <= 3.5 MB muted | Fast LCP and seamless crossfade looping on landing pages. |

## Local Preflight Command
```bash
ffprobe -v error -select_streams v:0 -show_entries stream=codec_name,width,height,r_frame_rate,pix_fmt,bit_rate -of default=noprint_wrappers=1 "$1"
```
