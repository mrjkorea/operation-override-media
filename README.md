# Operation Override media

Story clips for Operation Override (greeting, friend-loop, arrival, key-won, history-film per place),
served by GitHub Pages at https://mrjkorea.github.io/operation-override-media/NN-slug/<clip>.mp4.
The game reads this location from `mediaBaseUrl` in its asset-config.json.
Encoded H.264, no audio, CRF 26 (about 1.1-1.3 Mbps), faststart.

## Rules for every new film and voice line (3 Dec 2026)

1. **Locked Dad and boy.** Every new film that shows Dad and the boy starts from the same locked picture of them
   (`game-try/refs/locked-dad-boy-sheet.png` style: Dad clean-shaven in his coat, the boy with no glasses, both
   fully inside the red-and-cream balloon basket). Never make a new start picture from scratch.
2. **Voice first.** The films are silent. The game plays the voices over them. Every line has a start time
   (`at_ms` in `content/script/en.csv`) that matches its shot. A voice is never cut off: when the next shot
   comes while a voice is still talking, the game holds the picture on that frame until the voice ends, then
   waits a short gap (0.35 s). A voice longer than the film keeps the last frame on screen. Friend-loop films
   repeat while their lines play. The rules live in `oo-game-try/game/shell/src/timeline.ts`.
3. **Check before publishing.** Run the sound check before any film, voice line or `at_ms` goes live:
   `node oo-game-try/game/shell/scripts/sound-check.mjs oo-game-try` (and again for `operation-override`).
   It fails when a voice runs more than 0.5 s past its picture with no hold, a line is cut, a required
   moment has no voice, an mp3 is quieter than -50 dB, or a start time falls past the end of its film.
   Everything must pass. Then `node oo-game-try/game/shell/scripts/timeline-play.mjs opening L01 R01`
   plays the parts in headless Chrome and fails on any cut voice or a voice past its picture.
4. **Voices.** Fish Audio model `s2.1-pro-free` only, with the locked voices: Boy, Father (Dad), HAL 3 (the drone).
   Harper is for keyboard and typing words only and is never mixed with HAL 3. Every new line is checked by
   speech-to-text; a line that fails gets simpler, definitely correct words and is made again.
   New lines from 3 Dec 2026 are in `game-try/voice/v3/` with their words in `game-try/voice/v3/lines.csv`.
5. **Remade films** are pushed next to the old ones as `*-v3.mp4`; `content/clips.json` points at them.
