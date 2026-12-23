# ImgVid Production Troubleshooting Matrix

| # | Observed Symptom | Root Cause | Verified Fix |
| :-: | :--- | :--- | :--- |
| 1 | **Subject identity drifts mid-clip** | Requesting a 180-degree camera orbit from a single static photo | Limit motion to a 5–10% dolly-in or gentle lateral pan while anchoring subject appearance. |
| 2 | **Video fails to play in iOS Safari** | Encoded as yuv444p or missing moov faststart header | Force -pix_fmt yuv420p -movflags +faststart on every web MP4. |
| 3 | **Abrupt framing crop on vertical Shorts** | Feeding a 16:9 landscape still into a 9:16 video preset | Reframe or restyle the keyframe to 9:16 first before generating motion. |
| 4 | **Color jump between consecutive 5-second shots** | Each keyframe generated with different lighting temperature | Harmonize keyframes via image-to-image color/style matching before animating. |
| 5 | **Flickering specular highlights on glass/water** | Unconstrained lighting prompt | State 'constant overcast daylight, steady reflections, no exposure flicker'. |
| 6 | **Heavy compression banding in dark skies** | Bitrate below 3 Mbps or fast 8-bit preset | Export at CRF 18–19 with -preset slow for clean dark gradients. |

Reference: [ImgVid Methodology](https://imgvid.net/methodology).
