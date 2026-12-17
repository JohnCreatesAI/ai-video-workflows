# AI Video Workflows

Practical workflows for making publishable short videos with generative AI — character-consistent, shot-continuous, and repeatable every day.

By [John](https://github.com/JohnCreatesAI), creator of [Immersive Cat Diary](https://www.youtube.com/@ZhouRoy-z1q).

## Core principles

1. **Lock the character first.** Keep a front-facing reference image and a written character sheet (face, hair, build, signature styling). Every generation carries the reference; check the face before delivery, not after publishing.
2. **Generate the still before the video.** For a new scene or outfit, first generate a vertical first-frame still from the reference and verify the facial features. Then animate that still. Faces drift far less this way.
3. **Fixed camera by default.** Same angle as the source image, no cuts, no camera movement — unless the shot is designed to move.
4. **Stitch with frames, not hope.** For multi-segment videos, the last frame of one segment becomes the first frame of the next. Extract it, feed it back, and verify the join frame by frame.
5. **Write the spec before generating.** Duration, aspect ratio, expression level, action beats, and what must *not* happen — quantified up front, so each retry changes one variable.
6. **Ship the original first.** Review the first generated take as-is, note the deviations, then decide: accept, edit, or regenerate. No silent fixes.

## Workflows in this repo

- **Character locking** — reference sheets, face close-ups, and consistency checks across scenes and outfits
- **First-frame driven video** — still-first generation for stable identity and composition
- **Seamless segment stitching** — tail-frame to head-frame continuity for 15s+ shorts
- **Beat-synced performance** — analyzing BPM and structure first, then designing motion (e.g. drumming) to land on the beat
- **Daily series pipeline** — production sheet → generate → QC → title/hashtags/AI disclosure → scheduled publish

## In production

- **Immersive Cat Diary** — first-person healing cat videos, daily on [YouTube](https://www.youtube.com/@ZhouRoy-z1q) and [Instagram](https://www.instagram.com/immersivecatdiary.daily/)
- **Drum performance videos** — character-consistent drummer, beat-matched motion experiments

## Notes

These are working notes from real production, updated as the workflows improve. Templates and checklists will be added over time.

---

AI 视频工作流：锁脸、首帧驱动、首尾帧无缝拼接、节拍同步和每日发布流水线——把 AI 生成变成能稳定发布的成品。
