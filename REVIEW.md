# Review — Genghis Khan 10-Man Rule (9:16 YouTube Short)

## Creative calls
- Styled after `@Thekohistani`'s dark cinematic historical documentary format, recomposed for **9:16 YouTube Shorts (1080×1920, 30 fps, 48.0 s)**.
- Cut all 6 clips into 13 timed beats synced to the Urdu voiceover pauses (`4.35s`, `9.60s`, `15.00s`, `17.40s`, `21.40s`, `25.45s`, `29.80s`, `33.60s`, `38.80s`, `41.40s`, `44.00s`) with slow push-ins (`1.0 → 1.09`) and dramatic punch-ins (`1.12 → 1.23`) so no clip ever sits static for 8 seconds.
- Applied unified dark golden-hour documentary grading via HyperFrames `media-treatment` (`exposure -0.08`, `contrast +0.18`, `highlights -0.12`, `shadows -0.16`, `blacks -0.08`, `temperature +0.07`, `saturation -0.18`, `vibrance +0.06`, `vignette 0.38`, `grain 0.16`) — zero CSS filters on video.
- Paired the broadcast-mastered Urdu voiceover with ducked dark orchestral documentary BGM (dipping to `0.06` on the *"Maut ki Saza"* reveal and swelling to `0.24` on the charging cavalry climax) and transient-aligned SFX (rotated whoosh1/whoosh2 takes, deep booms on chapter shifts, and a tension riser peaking into the `33.60s` cavalry charge).

## Measured vs. visually checked
- **Measured (`hyperframes check --safe-zone shorts --json`):** 0 lint errors, 0 runtime errors, 0 layout/safe-zone issues, 16/16 WCAG AA contrast checks passed, 0 craft warnings, 0 audio errors.
- **Visually checked (`snapshots/qa/contact-sheet.jpg`):** 7 frames at `0.3s, 6.0s, 12.0s, 23.2s, 35.0s, 45.5s, 47.75s` — confirmed unified dark documentary grade, crisp readability, Frame-0 hook presence, and clean end fade.
- **Not heard:** Audio mix levels and SFX timing were measured via `hyperframes audio` / `silencedetect`, not listened to directly.

## Weakest shot & possible next polish
- At `23.2s`, the caption `"Maut Ki Saza DE DI JAATI"` crosses the foreground soldier's lower chin/armor collar (eyes stay clear and text is readable, but nudging it 40 px lower or trimming line length would give the face even more breathing room).

## Warnings kept on purpose
- `timed_element_missing_clip_class` on `#cap-01..#cap-17` in `compositions/captions.html`: caption groups use `.cap-group` with explicit GSAP `tl.set`/`tl.to` visibility control per `captions.md` so GSAP does not conflict with `.clip` ownership rules.
