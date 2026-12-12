---
name: zbuduy-promo-sound
description: Sound design rules and recipe for the Zbuduy promo video in /Users/user/Desktop/motion/zbuduy-promo (HyperFrames). Use when adding, changing, or softening sounds, slide transitions, per-element pops, the success/check chime, or when the user says the sound is too loud, sharp, or annoying.
---

# Zbuduy promo: sound design

Project: `/Users/user/Desktop/motion/zbuduy-promo` (1080x1920, 35 s, 30 fps). Audio tags live in `index.html`; sound files in `assets/sfx/`.

## Rules the user asked for

- **Calm, never annoying.** Soft, warm, low-pass sounds. No sharp clicks, no bright bells, no harsh noise.
- **Slide transitions:** a gentle, quiet air/breath sound. No whoosh or tonal sweep, no whistle.
- **One sound per element:** every element that animates in gets its own short sound. Do NOT put one sound on a whole group.
- **Each slide has its own sound palette,** so the slides feel different from each other.
- **The check mark (green tick, scene 6) is a success sound,** like an iPhone payment confirmation: a two-note rising chime.
- **Keep the other sounds as they were** (same notes and timing), only softened. Do not redesign them unless asked.

## Current mapping (index.html)

| Time (s) | Slide / moment | File | Vol |
| --- | --- | --- | --- |
| 3.82, 7.82, 13.32, 18.82, 23.82, 28.82 | slide transitions | `silky-transition.wav` (pink noise, HP 90 Hz, LP 480 Hz, fade in 0.14 s, fade out 0.18 s, -14 dB) | 0.6 |
| 0.15, 0.70, 1.25, 10.05, 15.80, 25.90, 29.35 | warm pops | `pop-warm.wav` | 0.55-0.75 |
| 2.30, 4.90, 30.10 | glass chime | `chime-soft.wav` | 0.65-0.7 |
| 5.55 | warm pop on the slide-2 banner | `pop-warm.wav` | 0.65 |
| 8.60, 9.20, 9.80, 14.10, 14.50, 14.90 | marimba steps (slides 3 and 4) | `step-marimba.wav` | 0.65 |
| 15.30-15.62 | 5 light chips on slide 4 (rotated over tracks 3, 4, 5) | `chip-light.wav` | 0.5 |
| 19.45-20.49 | 14 categories on slide 5, pentatonic plucks cycling 1, 2, 3 | `pluck-1/2/3.wav` | 0.5 |
| 24.40-25.40 | 5 benefits on slide 6 | `bell-soft.wav` | 0.6 |
| 26.80 | green check mark (success) | `apple-pay-chime.wav` | 0.85 |
| 30.80 | final CTA chord | `success-chord.wav` | 0.75 |

Tracks: transitions on track 2. Element sounds on tracks 3-5. Overlapping clips must sit on different tracks, or lint reports `duplicate_audio_track`.

## Asset recipes (ffmpeg, run inside `assets/sfx/`)

Softening pass applied to all element sounds (`pop-warm`, `chime-soft`, `step-marimba`, `chip-light`, `pluck-1/2/3`, `bell-soft`, `success-chord`):

```
ffmpeg -y -i X.wav -af "lowpass=f=1100,afade=t=in:d=0.008,volume=-3dB" -ar 44100 -ac 2 tmp.wav && mv tmp.wav X.wav
```

Synthesis (use `aevalsrc` with `lt()` / `gte()`, not `<` / `>`, the parser fails on them):

```
# transition: quiet pink noise air
ffmpeg -y -f lavfi -i "anoisesrc=c=pink:r=44100:d=0.38" -af "highpass=f=90,lowpass=f=480,afade=t=in:d=0.14,afade=t=out:st=0.20:d=0.18,volume=-14dB" -ar 44100 -ac 2 silky-transition.wav

# green check: two-note rising chime (659 Hz -> 988 Hz), then softened
ffmpeg -y -f lavfi -i "aevalsrc='lt(t,0.11)*(0.18*sin(2*PI*659.25*t)*exp(-t*14)+0.05*sin(2*PI*1318.5*t)*exp(-t*22)) + gte(t,0.11)*(0.22*sin(2*PI*987.77*(t-0.11))*exp(-(t-0.11)*8)+0.06*sin(2*PI*1975.5*(t-0.11))*exp(-(t-0.11)*16))':s=44100:d=0.55" -af "lowpass=f=2400,afade=t=in:d=0.006,afade=t=out:st=0.40:d=0.15" -ar 44100 -ac 2 apple-pay-chime.wav
```

Other element sounds were synthesized as short sine plucks with exponential decay (`exp(-t*k)`), for example `pluck-1` at 523.25 Hz, `pluck-2` at 587.33 Hz, `pluck-3` at 659.25 Hz. Base sounds came from `aevalsrc` as well.

## Checklist after any sound change

1. `node <skills>/hyperframes/scripts/plugin-cli.mjs check --json`: all 7 checks must pass. Ignore `gsap_repeated_fromto_without_baseline` and `first_frame_empty` warnings (already accepted).
2. Re-render: `render --fps 30 --quality high -o zbuduy-promo.mp4`.
3. Measure: `audio zbuduy-promo.mp4 --json`. Target peak about -14 to -8 dB, no clipping.
4. Ask the user to listen. Subjective loudness and tone are judged by ear, not by LUFS.

## Lessons from this project

- The user rejected a bright, whistling transition and a sharp, loud per-element click. They wanted soft and warm.
- The user's own files in `public/` (`d1.mp3`, `d2.mp3`, `d3.mp3`) were used for the first version of the sound design, but the final palette is synthetic. Their licenses are unknown, so flag that before publishing.
- Stock sounds from `media-use` (for example `sfx_002` whoosh) are CC BY 4.0 and need attribution if used. The current palette does not use them.
