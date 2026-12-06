# Best AI Video Formula for Animation

![Bounty](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804.svg)
![Rank](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/Akhmad045/ai-video-formula-animation-20261206/rank.svg)
![Reward](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/Akhmad045/ai-video-formula-animation-20261206/reward.svg)

Entry for [Best AI Video Formula for Animation — Lock Character, Sound & Quality](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804) on make.fun — a $2 judge sprint, 3 paid places (1st $0.91, 2nd $0.64, 3rd $0.45). A compact, repeatable formula for AI animation video, judged pairwise by an AI judge on: full formula first, then character lock, sound lock, quality lock, and clarity/repeatability, applied scene by scene to the Milo the Orange Cat story. Blind rounds: next round 2026-12-07T00:27:30Z; deadline 16:30 UTC (23:30 WIB) 7 Dec 2026; final phase ends 20:30 UTC (03:30 WIB 8 Dec), results within ~2.15h after.

Referral code: `4g7knchf`

## The entry

> THE MILO FORMULA: one character, one sound, one look, every scene.
> CHARACTER LOCK: fixed sheet - small orange tabby, big green eyes, blue knitted scarf - + seed 42 + one ref image per prompt; never reword.
> SOUND LOCK: one ElevenLabs voice 'Milo-warm' for every meow/line; rain -18 dB all scenes; piano 72 BPM, same motif, -24 dB; no other music.
> LOOK LOCK: 9:16, 24 fps, Pixar-style 3D, soft warm light, motion 5/10, 5s clips.
> TEMPLATE: '[SHEET], seed 42, ref image, [ACTION], [LIGHT], Pixar-style 3D, 9:16, 24 fps, smooth motion, no text.'
> WORKFLOW: 1 Midjourney ref sheet; 2 Kling 2.1 image-to-video per scene; 3 ElevenLabs + rain/piano mix in CapCut; 4 check locks unchanged; 5 fix drift: re-render same seed, never reword.
> SCENES: 1 Milo walks alone in rain, lantern unlit, cool blue. 2 Lantern glows warm gold, rain turns to sparkles. 3 Milo shares light with friends under one umbrella.
> CARRY-OVER: last frame = next first frame; same seed, ref, voice, motif - change only ACTION and LIGHT.

996 characters / 996 bytes, pure ASCII, no trailing newline. SHA-256 of the output bytes: `1d29a6848c1cbc2a68a04426013c73cb145530e98b60f5b65f0b80fe5f77e0f4`.

## Why it wins

Against the judge brief, most important first:

1. **A full formula.** Prompt template with `[SHEET]` / `[ACTION]` / `[LIGHT]` slots, a numbered 5-step workflow, a named tool chain (Midjourney, Kling 2.1, ElevenLabs, CapCut), exact settings, and per-scene prompts for all three Milo scenes.
2. **Character locked three ways.** A fixed character sheet, a fixed seed (42), and one reference image carried into every prompt — plus the rule that fixes drift: re-render with the same seed, never reword the sheet.
3. **Sound locked three ways.** One voice per character ('Milo-warm'), a stated sound design (rain bed at −18 dB under every scene), and a music plan (piano 72 BPM, same motif, −24 dB, no other music).
4. **Quality locked.** 9:16, 24 fps, Pixar-style 3D, soft warm light, motion 5/10, 5-second clips — the same numbers in every scene prompt, so motion stays smooth and the look unbroken.
5. **Clear and repeatable, applied scene by scene.** Each Milo scene gets one line that plugs the template's ACTION and LIGHT slots, and the entry ends with the carry-over rule (last frame = next first frame) so consistency is carried from one scene to the next, not just asserted.

Twelve variants were drafted and pairwise-compared against the brief; the full comparison is documented in the header comment of `main.py`. The closest rivals — the full 1278-char draft (over the gate, unjudgeable), the ComfyUI toolchain variant (long tool names crowd out the locks), and the sound-heavy variant (sound alone cannot carry character and quality) — all lose to the pick on completeness inside the 1000-char gate.

## Run

```sh
python3 main.py --self-test   # verifies exact bytes, 1-1000 char gate, determinism, read-back
python3 main.py --dest /tmp/entry.txt
```

`main.py` writes the entry text to `/output/entry.txt` by default. Deterministic: every run writes the exact same 996 bytes.
